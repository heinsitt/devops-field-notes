# Terraform CLI for DevOps

The commands around a normal change: initialise, plan, read the plan properly, apply,
and clean up state when reality and the file disagree. Terraform only, no wrappers.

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
