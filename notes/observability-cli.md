# Observability CLI for DevOps

The commands behind "is it up, how fast, how often does it fail, and what changed".
Prometheus, Alertmanager, Grafana, Loki, Zabbix and Datadog, in the order I reach for
them. `observability.md` has the query patterns; this is the command surface.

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
