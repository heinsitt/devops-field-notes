# Jenkins CLI for DevOps

Two tools, one job: the bundled `jenkins-cli.jar` for job and build operations, and the
HTTP API for everything the CLI does not cover. I reach for the CLI when I want one
command, and for `curl` when I want something a script can parse.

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
