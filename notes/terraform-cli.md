# Terraform CLI for DevOps

The commands around a normal change: initialise, plan, read the plan properly, apply,
and clean up state when reality and the file disagree. Terraform only, no wrappers.

## Contents

1. Init, providers and the lock file
2. Format, validate, plan
3. Apply and destroy
4. State
5. Import and drift
6. Workspaces and environments
7. Outputs, console, graph
8. Modules
9. Pipeline habits

## 1. Init, providers and the lock file

```bash
terraform init
terraform init -upgrade
terraform init -backend-config=env/prod.hcl
```

`init` downloads providers and configures the backend. `-upgrade` is the only thing
that moves providers to newer versions inside the constraint you wrote; a plain
`init` is happy to sit on the lock file forever.

```bash
terraform version
terraform providers
terraform providers lock -platform=linux_amd64 -platform=darwin_arm64
```

Commit `.terraform.lock.hcl`. It pins provider versions and checksums, which is the
difference between "works on my laptop" and a reproducible pipeline. `providers lock`
with several platforms is what stops a macOS engineer and a Linux runner from
rewriting each other's lock file.

## 2. Format, validate, plan

```bash
terraform fmt -recursive -diff
terraform fmt -check -recursive     # exits non-zero when a file is unformatted
terraform validate
```

`fmt -check` is the CI version: it fails instead of rewriting. `validate` only checks
syntax and types inside the configuration; it never talks to the provider, so a clean
`validate` says nothing about whether the plan will work.

```bash
terraform plan -out=tfplan
terraform plan -var-file=env/prod.tfvars -out=tfplan
terraform show -no-color tfplan | head -60
```

`-out` writes the plan to disk, and applying that file applies exactly what you
reviewed. Without it, `apply` plans again and can pick up a change that happened in
the meantime.

```bash
terraform plan -detailed-exitcode; echo "exit=$?"
```

Exit codes are the contract for automation: `0` no changes, `2` changes present, `1`
error. That is how a pipeline decides whether to open a pull request comment or fail
a drift check.

```bash
terraform plan -target=aws_instance.web      # narrow, for an incident only
terraform plan -refresh-only                 # what changed outside Terraform
```

`-target` is a debugging tool. Used habitually it hides dependencies and leaves state
that no longer matches the configuration. `-refresh-only` answers "what drifted"
without proposing fixes.

## 3. Apply and destroy

```bash
terraform apply tfplan
terraform apply -auto-approve                # pipelines only
terraform apply -replace=aws_instance.web
```

Applying a saved plan is the safe path: no second prompt, no second plan. `-auto-approve`
is for a pipeline that already showed the plan to a human or a policy check.
`-replace` is the modern way to force recreation of one resource instead of tainting it.

```bash
terraform plan -destroy
terraform destroy
```

Read the destroy plan before confirming: `0 to add, 0 to change, 12 to destroy` is a
sentence worth pausing on. If the count looks wrong, the problem is usually a moved
resource or a missing `prevent_destroy` lifecycle rule, not the CLI.

## 4. State

```bash
terraform state list
terraform state show aws_instance.web
terraform state mv aws_instance.web module.app.aws_instance.web
terraform state rm aws_instance.web
```

`state mv` is how you rename or move a resource into a module without destroying it.
`state rm` removes the record only: the real infrastructure keeps running and
Terraform stops tracking it, which is a deliberate orphan, not a cleanup.

```bash
terraform state pull > backup.tfstate
terraform force-unlock 3f9a1c2d-...
```

`state pull` before anything surgical is a cheap backup. `force-unlock` is for a lock
left behind by a killed run: confirm no other apply is running first, because the lock
exists to stop exactly the thing you are about to do.

Remote backends with locking (S3 plus DynamoDB, or Terraform Cloud) are the default for
a team. Local state on a laptop is how two engineers overwrite each other's work.

## 5. Import and drift

```bash
terraform import aws_s3_bucket.logs logs-bucket-name
terraform plan -generate-config-out=generated.tf
```

`import` writes the object into state, not into configuration. On Terraform 1.5 and
later the better path is an import block plus `-generate-config-out`, which writes the
matching HCL for you to review:

```hcl
import {
  to = aws_s3_bucket.logs
  id = "logs-bucket-name"
}
```

Never import straight into a plan you are about to apply without reading it: a
half-written resource block usually shows up as a long list of changes to attributes
you never set.

```bash
terraform plan -refresh-only
terraform plan -detailed-exitcode > /dev/null; echo "drift exit=$?"
```

A scheduled drift check is just `plan -detailed-exitcode` with exit code `2` treated as
"someone changed this outside Terraform". That is the cheapest guardrail there is.

## 6. Workspaces and environments

```bash
terraform workspace list
terraform workspace new staging
terraform workspace select prod
terraform workspace show
```

Workspaces share the same configuration and backend and differ only in state, which
makes `select` a one-word way to point at production. For prod I prefer separate
directories or a separate backend key per environment: the blast radius is visible in
the path instead of hidden in the current workspace.

## 7. Outputs, console, graph

```bash
terraform output
terraform output -json | jq -r '.db_endpoint.value'
terraform console
```

```text
> aws_instance.web[0].private_ip
> cidrsubnet("10.0.0.0/16", 8, 3)
```

Outputs are the interface between modules and pipelines; `-json` is the form a script
should read. `console` evaluates expressions against current state, which settles
"what does this function return" without a plan.

```bash
terraform graph | dot -Tsvg > graph.svg
```

Needs graphviz. Worth it once, when a plan keeps recreating something and you want to
see the dependency edge that causes it.

## 8. Modules

```bash
terraform get -update
terraform init -upgrade
```

```hcl
module "vpc" {
  source = "git::https://github.com/org/tf-modules.git//vpc?ref=v1.4.0"
}
```

Pin modules to a tag or a commit. `?ref=main` means every plan silently picks up
whatever landed in the module repository that morning, and the diff lands in your
infrastructure instead of the module's pull request.

## 9. Pipeline habits

```bash
export TF_IN_AUTOMATION=1
export TF_LOG=DEBUG
export TF_LOG_PATH=terraform.log
terraform plan -input=false -no-color -lock-timeout=5m
```

`-input=false` fails instead of waiting for a prompt, which is the difference between a
failed pipeline and a job that hangs for an hour. `-no-color` keeps logs readable.
`-lock-timeout` waits for a state lock instead of dying on the first collision.
`TF_LOG` is for a single debugging run: leave it off, it is verbose and can leak
provider request detail into logs.

What I actually run on a change:

1. `terraform fmt -check -recursive` and `terraform validate`
2. `terraform plan -out=tfplan -var-file=env/prod.tfvars`
3. Read `Plan: X to add, Y to change, Z to destroy`, and read the destroy list by name
4. `terraform apply tfplan`, from the same commit that produced it
5. Smoke test the result, then check the cloud console for anything Terraform missed
6. If the plan is surprising, `plan -refresh-only` first: drift and a bad diff look alike

The two habits that prevent most Terraform incidents: a saved plan that is applied
exactly once, and a lock file that is committed.
