# Observability CLI for DevOps

The commands behind "is it up, how fast, how often does it fail, and what changed".
Prometheus, Alertmanager, Grafana, Loki, Zabbix and Datadog, in the order I reach for
them. `observability.md` has the query patterns; this is the command surface.

## Contents

1. Read a metrics endpoint directly
2. PromQL without opening a browser
3. Prometheus itself
4. Alertmanager
5. Grafana
6. Logs: journald and Loki
7. Zabbix
8. Datadog
9. The triage order that actually works

## 1. Read a metrics endpoint directly

```bash
curl -s localhost:9100/metrics | head -20
curl -s localhost:9100/metrics | grep -c '^node_'
curl -s localhost:8080/actuator/prometheus | awk '$1 !~ /^#/ {print $1}'
```

Before blaming the dashboard, confirm the exporter is actually producing numbers. A
200 with an empty body is the classic "scrape target up, but the app never registered
metrics".

```bash
curl -s localhost:9100/metrics | promtool check metrics
curl -s 'localhost:9115/probe?target=https://api.internal/health&module=http_2xx'
```

`promtool check metrics` validates the exposition format, which catches duplicate
metric names and bad label escaping. The blackbox probe returns `probe_success` for
one target, which is the fastest way to test an endpoint from inside the network.

## 2. PromQL without opening a browser

```bash
promtool query instant http://localhost:9090 'up == 0'
promtool query range --start=2026-11-29T00:00:00Z --end=2026-11-29T06:00:00Z \
  --step=5m http://localhost:9090 'rate(http_requests_total[5m])'
```

`promtool` talks to the same API the UI uses, so a query that works here works there.
`--step` is what makes a range query cheap or expensive: a 5m step over a week is a
different animal from 15s.

```bash
curl -s 'http://localhost:9090/api/v1/query?query=up' \
  | jq -r '.data.result[] | "\(.metric.instance)\t\(.value[1])"'
```

Every API response is `{status, data:{resultType, result}}`, so `jq -r` on
`.data.result[]` is the shape you want. When a query returns nothing, check
`.status` first: an error looks like an empty result if you only print the array.

```bash
curl -s 'http://localhost:9090/api/v1/query' \
  --data-urlencode 'query=sum by (job) (rate(http_requests_total{status=~"5.."}[5m]))'
```

`--data-urlencode` matters: an unescaped `{` or `~` in a shell URL is how you get
silently different results. This form also keeps long queries readable.

## 3. Prometheus itself

```bash
promtool check config /etc/prometheus/prometheus.yml
promtool check rules /etc/prometheus/rules/*.yml
promtool test rules tests/rules_test.yml
```

Run these before a reload, not after. `check rules` catches the YAML that parses but
has an invalid expression, and `test rules` runs unit tests against synthetic series,
which is the only way to know an alert fires when it should.

```bash
curl -X POST http://localhost:9090/-/reload     # needs --web.enable-lifecycle
kill -HUP $(pgrep -x prometheus)                # the fallback that always works
```

```bash
curl -s http://localhost:9090/api/v1/targets \
  | jq -r '.data.activeTargets[] | select(.health != "up") | "\(.labels.job)\t\(.lastError)"'
curl -s http://localhost:9090/api/v1/rules \
  | jq -r '.data.groups[].rules[] | select(.state == "firing") | .name'
```

The first command is the "why is a dashboard blank" answer: a target that is down or
erroring never produces series. The second is what is paging right now, straight from
the server rather than from memory.

## 4. Alertmanager

```bash
amtool check-config alertmanager.yml
amtool alert query --alertmanager.url=http://localhost:9093
amtool alert add alertname=TestAlert severity=warning --alertmanager.url=http://localhost:9093
```

`amtool alert add` sends a synthetic alert through the real routing tree, which tests
inhibition, grouping and receivers without breaking anything. It is the only honest
way to check a silence or a new receiver.

```bash
amtool silence add --alertmanager.url=http://localhost:9093 \
  --duration=2h --comment="node maintenance" 'instance=~"worker-1.*"'
amtool silence query --alertmanager.url=http://localhost:9093
amtool silence expire <silence-id> --alertmanager.url=http://localhost:9093
```

Silences are matched by label, so a typo in the matcher silences nothing and looks
like a broken alert. `silence query` right after adding is the check that costs two
seconds.

## 5. Grafana

```bash
curl -s -H "Authorization: Bearer $GRAFANA_TOKEN" http://localhost:3000/api/health
curl -s -H "Authorization: Bearer $GRAFANA_TOKEN" \
  'http://localhost:3000/api/search?type=dash-db&query=api' | jq -r '.[].title'
curl -s -H "Authorization: Bearer $GRAFANA_TOKEN" \
  http://localhost:3000/api/dashboards/uid/api-overview | jq '.dashboard.title'
```

`/api/health` is unauthenticated and answers "is Grafana alive" without touching the
database. `search` is how you find a dashboard by name when you cannot remember which
folder someone buried it in.

```bash
curl -s -X POST -H "Authorization: Bearer $GRAFANA_TOKEN" -H 'Content-Type: application/json' \
  http://localhost:3000/api/annotations \
  -d '{"text":"deploy api 1.4.0","tags":["deploy","api"],"time":'"$(date +%s000)"'}'
```

Annotating deploys turns a latency graph into a story: the spike lines up with a
marker instead of a guess. Wire the same call into the pipeline and nobody has to
remember to add it.

```bash
grafana-cli admin reset-admin-password
docker exec -it grafana grafana-cli plugins ls
```

`grafana-cli` must run as the Grafana user, which in a container means `docker exec`.
Running it as root on a host install leaves files Grafana cannot read on restart.

## 6. Logs: journald and Loki

```bash
journalctl -u api --since "15 min ago" -p warning -o short-iso
journalctl --since "1 hour ago" --grep "OOM|panic" --no-pager
```

`-o short-iso` keeps timestamps sortable and comparable with Grafana's. `--grep`
searches the message body, which is not the same as `-u` filtering by unit: use both
when you know the service and the word.

```bash
export LOKI_ADDR=http://localhost:3100
logcli query '{app="api"} |= "error"' --since=1h --limit=50
logcli query '{namespace="payments"} |~ "(?i)timeout|refused"' --since=30m
logcli labels app
logcli series '{app="api"}' --since=6h
```

Label selectors are indexed and cheap; the filter after the pipe scans the matching
streams. `|=` is a substring match, `|~` is a regex, and `!=` excludes. Put the
narrowest label first: `{app="api", namespace="payments"}` beats a regex over
everything.

## 7. Zabbix

```bash
zabbix_get -s 10.0.0.5 -k agent.ping
zabbix_get -s 10.0.0.5 -k system.cpu.load[all,avg1]
zabbix_get -s 10.0.0.5 -k vfs.fs.size[/,pfree]
zabbix_sender -z 10.0.0.5 -s web-01 -k trap.custom -o 1
```

`zabbix_get` asks the agent the same question the server asks, from the server side.
If it works here but the item is unsupported in the UI, the problem is the template or
the item key, not the network. `zabbix_sender` is how a script pushes a trap without
an agent item.

```bash
curl -s -H "Content-Type: application/json-rpc" -H "Authorization: Bearer $ZBX_TOKEN" \
  -d '{"jsonrpc":"2.0","method":"problem.get","params":{"recent":true,"sortfield":["eventid"],"sortorder":"DESC"},"id":1}' \
  http://zabbix.internal/api_jsonrpc.php | jq -r '.result[] | "\(.name)\t\(.severity)"'
```

Every Zabbix API call is JSON-RPC 2.0 with an `id`. A token from `user.login` goes in
the `Authorization` header on modern versions; older ones want `auth` in the body,
which is the usual reason a working curl example fails on an old server.

## 8. Datadog

```bash
dog metrics query 'avg:system.cpu.user{service:api}' --start 1h
dog event post "deploy api 1.4.0" --tags deploy,service:api
sudo datadog-agent status | head -40
```

`datadog-agent status` is the one people skip: it shows forwarder errors, which is
why metrics can be missing while the app looks healthy. `dog` is the legacy CLI but
still the quickest way to query a metric from a terminal.

```bash
curl -s -G 'https://api.datadoghq.com/api/v1/query' \
  --data-urlencode 'from='$(date -d '-1 hour' +%s) \
  --data-urlencode 'to='$(date +%s) \
  --data-urlencode 'query=avg:system.cpu.user{service:api} by {host}' \
  -H "DD-API-KEY: $DD_API_KEY" -H "DD-APPLICATION-KEY: $DD_APP_KEY" \
  | jq -r '.series[] | "\(.scope)\t\(.pointlist[-1][1])"'
```

Two keys, two jobs: `DD-API-KEY` writes, `DD-APPLICATION-KEY` reads. A read that
returns 403 is almost always the application key missing or scoped to the wrong org.

## 9. The triage order that actually works

1. **Endpoint** — `curl` the metrics or health URL. No numbers, no dashboard.
2. **Targets** — is the scrape `up`? A blank graph is often a dead exporter.
3. **Errors** — error ratio against the same hour yesterday, not against zero.
4. **Latency** — p95 and p99, because the average hides the users who are suffering.
5. **Change** — deploys, config edits, annotations. Most incidents have a timestamp.
6. **Saturation** — CPU, memory, disk, connections, queue depth.

Write the timeline as you go: "14:02 deploy, 14:05 error ratio 0.3 to 4 percent,
14:07 rollback". The timeline is the incident report, and it is much easier to write
while the evidence is on screen.

Dashboards are for humans, alerts are for machines, and every alert should carry a
link to the runbook that says what to do at 3am.

Related: [Observability](observability.md).
