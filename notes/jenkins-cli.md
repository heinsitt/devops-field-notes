# Jenkins CLI for DevOps

Two tools, one job: the bundled `jenkins-cli.jar` for job and build operations, and the
HTTP API for everything the CLI does not cover. I reach for the CLI when I want one
command, and for `curl` when I want something a script can parse.

## Contents

1. Getting the CLI and authenticating
2. Reading jobs and builds
3. Triggering and following a build
4. Build results from the API
5. The REST API, with the CSRF crumb
6. Jobs as code
7. Maintenance windows and agents
8. The Groovy script console
9. Recipes and safety

## 1. Getting the CLI and authenticating

```bash
export JENKINS_URL=https://jenkins.internal
curl -s -O $JENKINS_URL/jnlpJars/jenkins-cli.jar
java -jar jenkins-cli.jar -s $JENKINS_URL -auth "$JENKINS_USER:$JENKINS_TOKEN" version
```

The jar is served by Jenkins itself, so there is nothing to install and no version
mismatch to debug. `-auth user:token` takes an API token, never the account password:
tokens are revocable, and a password in a shell history is a permanent gift.

```bash
java -jar jenkins-cli.jar -s $JENKINS_URL -auth "$JENKINS_USER:$JENKINS_TOKEN" who-am-i
java -jar jenkins-cli.jar -s $JENKINS_URL -auth "$JENKINS_USER:$JENKINS_TOKEN" help
```

`who-am-i` prints the user and the permissions that user actually holds. Run it first
when a command fails with 403: the token is usually valid, the permission is not.
`help` lists what this instance exposes, which differs once plugins add commands.

## 2. Reading jobs and builds

```bash
java -jar jenkins-cli.jar -s $JENKINS_URL -auth "$JENKINS_USER:$JENKINS_TOKEN" list-jobs
java -jar jenkins-cli.jar -s $JENKINS_URL -auth "$JENKINS_USER:$JENKINS_TOKEN" \
  get-job deploy-api > jobs/deploy-api.xml
```

`get-job` writes the job's config XML to stdout, which is how you diff a job against
what is in Git before changing it. A job edited in the UI and a job in a JCasC file are
two different jobs that happen to share a name.

```bash
curl -s -u "$JENKINS_USER:$JENKINS_TOKEN" \
  "$JENKINS_URL/api/json?tree=jobs[name,color]" | jq -r '.jobs[] | "\(.color)\t\(.name)"'
```

`color` is the build status in one word: `blue` success, `red` failed, `anime` running,
`disabled` off. The `tree` parameter is not optional in practice: without it, Jenkins
returns every job with every field and a large instance answers in megabytes.

## 3. Triggering and following a build

```bash
java -jar jenkins-cli.jar -s $JENKINS_URL -auth "$JENKINS_USER:$JENKINS_TOKEN" \
  build deploy-api -f -v
java -jar jenkins-cli.jar -s $JENKINS_URL -auth "$JENKINS_USER:$JENKINS_TOKEN" \
  build deploy-api -p ENV=prod -f
```

`-f` follows the build and exits with its result, which is what a wrapper script wants.
`-v` streams the console while it runs, which is what a human wants. `-p` sets
parameters; a parameterised job with no `-p` fails with a message that rarely says
which one was missing.

```bash
java -jar jenkins-cli.jar -s $JENKINS_URL -auth "$JENKINS_USER:$JENKINS_TOKEN" \
  console deploy-api 128 | tail -40
```

`console` prints the log of one specific build, which beats scrolling the UI when you
already know the number.

## 4. Build results from the API

```bash
curl -s -u "$JENKINS_USER:$JENKINS_TOKEN" \
  "$JENKINS_URL/job/deploy-api/lastBuild/api/json?tree=number,result,duration,timestamp" \
  | jq -r '"#\(.number) \(.result // "RUNNING") \(.duration/1000|floor)s"'
```

`result` is `null` while a build is running, which is the only reliable "still going"
signal. Polling this field is how a pipeline waits for a job that was triggered
outside it.

```bash
curl -s -u "$JENKINS_USER:$JENKINS_TOKEN" "$JENKINS_URL/job/deploy-api/128/consoleText" \
  | grep -iE "error|failed" | head -20
```

`consoleText` is plain text with no HTML, so it is the endpoint to grep. The UI URL
(`/console`) returns markup, which is why grepping it gives nonsense.

## 5. The REST API, with the CSRF crumb

```bash
CRUMB=$(curl -s -u "$JENKINS_USER:$JENKINS_TOKEN" "$JENKINS_URL/crumbIssuer/api/json" | jq -r '.crumb')
curl -s -u "$JENKINS_USER:$JENKINS_TOKEN" -H "Jenkins-Crumb: $CRUMB" \
  -X POST "$JENKINS_URL/job/deploy-api/build"
```

Any POST needs the crumb on a default install: without it you get a 403 that looks
exactly like a permissions problem. The crumb is tied to the session, so fetch it in
the same script that uses it.

```bash
curl -s -u "$JENKINS_USER:$JENKINS_TOKEN" -H "Jenkins-Crumb: $CRUMB" -X POST \
  "$JENKINS_URL/job/deploy-api/buildWithParameters?ENV=prod&TAG=1.4.0"
curl -s -u "$JENKINS_USER:$JENKINS_TOKEN" -H "Jenkins-Crumb: $CRUMB" -X POST \
  "$JENKINS_URL/job/deploy-api/128/stop"
```

`buildWithParameters` is the endpoint for parameterised jobs; `build` silently ignores
the query string. `/stop` marks the build aborted, which is not the same as killing a
container the build started.

## 6. Jobs as code

```bash
java -jar jenkins-cli.jar -s $JENKINS_URL -auth "$JENKINS_USER:$JENKINS_TOKEN" \
  get-job deploy-api > jobs/deploy-api.xml
java -jar jenkins-cli.jar -s $JENKINS_URL -auth "$JENKINS_USER:$JENKINS_TOKEN" \
  update-job deploy-api < jobs/deploy-api.xml
java -jar jenkins-cli.jar -s $JENKINS_URL -auth "$JENKINS_USER:$JENKINS_TOKEN" \
  create-job deploy-api < jobs/deploy-api.xml
```

`get-job` and `update-job` turn a job into a file you can review in a pull request.
`create-job` fails if the name already exists, which makes it safe in a bootstrap
script; use `update-job` for the second run and later.

```bash
diff <(java -jar jenkins-cli.jar -s $JENKINS_URL -auth "$JENKINS_USER:$JENKINS_TOKEN" \
  get-job deploy-api) jobs/deploy-api.xml
```

That diff is the honest answer to "did someone change this job in the UI". If the
instance runs configuration-as-code, remember the reload will overwrite the UI edit:
the file is the source of truth, the UI is a preview.

## 7. Maintenance windows and agents

```bash
java -jar jenkins-cli.jar -s $JENKINS_URL -auth "$JENKINS_USER:$JENKINS_TOKEN" quiet-down
java -jar jenkins-cli.jar -s $JENKINS_URL -auth "$JENKINS_USER:$JENKINS_TOKEN" safe-restart
java -jar jenkins-cli.jar -s $JENKINS_URL -auth "$JENKINS_USER:$JENKINS_TOKEN" cancel-quiet-down
```

`quiet-down` stops new builds and lets running ones finish, so the window starts
predictably. `safe-restart` waits for the queue to drain before restarting, which is
what a plugin upgrade needs; plain `restart` cuts builds in half. If the restart is
cancelled, `cancel-quiet-down` is the undo, otherwise the controller keeps refusing
work forever.

```bash
curl -s -u "$JENKINS_USER:$JENKINS_TOKEN" \
  "$JENKINS_URL/computer/api/json?tree=computer[displayName,offline,numExecutors]" \
  | jq -r '.computer[] | "\(.displayName)\t\(.offline)\t\(.numExecutors)"'
curl -s -u "$JENKINS_USER:$JENKINS_TOKEN" -H "Jenkins-Crumb: $CRUMB" -X POST \
  "$JENKINS_URL/computer/build-01/toggleOffline?offlineMessage=maintenance"
```

Taking an agent offline before touching its host is the difference between a
maintenance window and an outage. `offline: true` with executors still listed is
normal: the agent is parked, not removed.

## 8. The Groovy script console

```bash
echo 'println Jenkins.instance.getItemByFullName("deploy-api").getLastBuild().result' \
  | java -jar jenkins-cli.jar -s $JENKINS_URL -auth "$JENKINS_USER:$JENKINS_TOKEN" groovy =
```

`groovy =` reads the script from stdin. It runs with the full rights of the account
behind the token, so treat it as root on the controller: never leave it reachable by
accounts that should not have admin.

```groovy
Jenkins.instance.getAllItems(Job.class)
  .findAll { it.fullName.startsWith("legacy/") }
  .each { it.setDisabled(true); println "disabled ${it.fullName}" }
```

Bulk changes are what the console is for: disabling a folder of retired jobs, fixing a
label across fifty jobs, listing every job that still points at a dead agent. Anything
you do twice by hand belongs here once, then in configuration as code.

## 9. Recipes and safety

```bash
while [ "$(curl -s -u "$JENKINS_USER:$JENKINS_TOKEN" \
  "$JENKINS_URL/job/deploy-api/lastBuild/api/json?tree=result" | jq -r .result)" = "null" ]; do
  sleep 10
done
```

That is the wait loop for a build triggered by something else. `result` stays `null`
until the build finishes, so it is a better signal than `building`, which is missing
on older builds.

```bash
java -jar jenkins-cli.jar -s $JENKINS_URL -auth "$JENKINS_USER:$JENKINS_TOKEN" \
  build deploy-api -f || { echo "deploy-api failed"; exit 1; }
```

`build -f` exits non-zero when the build fails, which is what makes it usable inside
another pipeline or a cron wrapper.

Safety rules I keep:

- Token in an environment variable, not on the command line: arguments show up in `ps`.
- HTTPS only. `-noCertificateCheck` is for a lab box, and it stays there.
- Do not disable CSRF to make a script work: fetch the crumb instead.
- One token per automation, so revoking it breaks one thing instead of everything.
- The CLI operates a server; it does not define it. Job definitions belong in
  pipelines, JCasC or Job DSL, in Git, with a review.
