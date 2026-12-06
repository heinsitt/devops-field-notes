# DevOps Field Notes

Short notes from daily DevOps work. Every entry is a command or a setting I have
actually used, followed by why it is the right one and what usually goes wrong.

The point is not to repeat the manual. It is to keep the handful of things I look
up twice, and the reason I chose them the first time.

## Index

| Note | What is inside |
| :-- | :-- |
| [DevOps concepts](notes/devops-concepts.md) | What DevOps actually is: CALMS, CI vs delivery vs deployment, the four keys, flow, and what it is not |
| [SRE concepts](notes/sre-concepts.md) | SLI, SLO and SLA, error budgets with the real numbers, toil, incidents, postmortems, capacity, RED and USE |
| [DevOps vs SRE](notes/devops-vs-sre.md) | The side-by-side difference, where they overlap, platform engineering, and how to combine them in a small team |
| [Platform engineering](notes/platform-engineering.md) | What an internal developer platform is, why cognitive load created the role, golden paths, what to build first, how to measure it, anti-patterns |
| [DevOps vs SRE vs platform](notes/devops-sre-platform-compared.md) | The three roles side by side, why a company needs each, how they fit in one org, and choosing by symptom |
| [Linux](notes/linux.md) | Processes, disks, services and logs on a fresh host |
| [Linux CLI](notes/linux-cli.md) | The command line itself: files, text pipelines, processes, network, transfers and log triage |
| [Docker](notes/docker.md) | Build, run, inspect and clean up without guessing |
| [Docker CLI](notes/docker-cli.md) | Images and builds, running and reading containers, Compose, networks, volumes, registry and disk housekeeping |
| [Kubernetes](notes/kubernetes.md) | The ten commands that cover most of a shift |
| [Kubernetes CLI](notes/kubernetes-cli.md) | Contexts, reading the cluster, logs and debug, apply and rollback, jobs and secrets, nodes and capacity, RBAC, output shaping |
| [Observability](notes/observability.md) | PromQL worth memorising, and alert rules that do not page at 3am for nothing |
| [Observability CLI](notes/observability-cli.md) | Metrics endpoints and promtool, the Prometheus and Alertmanager APIs, Grafana, Loki, Zabbix, Datadog, and a triage order |
| [Terraform CLI](notes/terraform-cli.md) | Init and the lock file, plan and exit codes, apply and destroy, state surgery, import and drift, workspaces, modules, pipeline habits |
| [Jenkins CLI](notes/jenkins-cli.md) | The bundled CLI, tokens, jobs and builds, the REST API with CSRF crumbs, jobs as code, maintenance windows, the Groovy console, recipes |
| [Ansible CLI](notes/ansible-cli.md) | Inventory and config, ad-hoc modules, playbook runs with check and diff, vault, galaxy and collections, debugging, lint and idempotency, rollout safety |

## How these are written

- Command first, then one line of reasoning, then the trap.
- Concept notes use the same idea in prose: definition, why it matters, then the
  mistake teams actually make.
- Distro or version specific behaviour is marked, not assumed.
- Anything destructive is labelled before it appears, not after.

Notes grow as I hit the same problem a second time. If something here is wrong for
your setup, it is probably a version difference: check `--help` before trusting a
flag.
