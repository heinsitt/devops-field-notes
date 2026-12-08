# DevOps Field Notes

Short notes from daily DevOps work. One idea per note: a command you can run, the reason
it is the right one, and the thing that usually goes wrong.

Written for the person I was two years ago, someone who can read a man page but wants to
know which flag matters at 2am. Everything here has been used on a real system; where it
has not, the note says so.

## Start here

| If you are | Read |
| :-- | :-- |
| New to the field | [DevOps concepts](notes/devops-concepts.md), then [SRE concepts](notes/sre-concepts.md) |
| Deciding what to learn next | [DevOps vs SRE vs platform](notes/devops-sre-platform-compared.md) |
| At a terminal today | [Linux CLI](notes/linux-cli.md), [Git](notes/git-cli.md) |
| Shipping a service | [Docker CLI](notes/docker-cli.md), [Kubernetes CLI](notes/kubernetes-cli.md) |
| On call this week | [Observability CLI](notes/observability-cli.md), [Kubernetes](notes/kubernetes.md) |
| Building a platform | [Platform engineering](notes/platform-engineering.md) |

## Concepts

The thinking before the commands.

| Note | What is inside |
| :-- | :-- |
| [DevOps concepts](notes/devops-concepts.md) | What DevOps actually is: CALMS, CI vs delivery vs deployment, the four keys, flow, and what it is not |
| [DevOps in banking](notes/devops-in-banking.md) | The same practices under regulation: change classes, segregation of duties, the audit trail, release freezes, tiered SLOs, blameless inside and accountable outside, what to automate first, first 90 days |
| [SRE concepts](notes/sre-concepts.md) | SLI, SLO and SLA, error budgets with the real numbers, toil, incidents, postmortems, capacity, RED and USE |
| [DevOps vs SRE](notes/devops-vs-sre.md) | The side-by-side difference, where they overlap, and how to combine them in a small team |
| [Platform engineering](notes/platform-engineering.md) | What an internal developer platform is, why cognitive load created the role, golden paths, what to build first, how to measure it, anti-patterns |
| [DevOps vs SRE vs platform](notes/devops-sre-platform-compared.md) | The three roles side by side, why a company needs each, how they fit in one org, and choosing by symptom |

## Tools

The commands, grouped by the layer they act on.

### Linux and the shell

| Note | What is inside |
| :-- | :-- |
| [Linux](notes/linux.md) | Processes, disks, services and logs on a fresh host |
| [Linux CLI](notes/linux-cli.md) | The command line itself: files, text pipelines, processes, network, transfers and log triage |
| [Git](notes/git-cli.md) | The daily loop, backing out safely, rebase, conflicts, bisect, worktrees, remotes and the rules that prevent data loss |

### Containers and Kubernetes

| Note | What is inside |
| :-- | :-- |
| [Docker](notes/docker.md) | Build, run, inspect and clean up without guessing |
| [Docker CLI](notes/docker-cli.md) | Images and builds, running and reading containers, Compose, networks, volumes, registry and disk housekeeping |
| [Kubernetes](notes/kubernetes.md) | The ten commands that cover most of a shift |
| [Kubernetes CLI](notes/kubernetes-cli.md) | Contexts, reading the cluster, logs and debug, apply and rollback, jobs and secrets, nodes and capacity, RBAC, output shaping |

### Delivery and configuration

| Note | What is inside |
| :-- | :-- |
| [Terraform CLI](notes/terraform-cli.md) | Init and the lock file, plan and exit codes, apply and destroy, state surgery, import and drift, workspaces, modules, pipeline habits |
| [Ansible CLI](notes/ansible-cli.md) | Inventory and config, ad-hoc modules, playbook runs with check and diff, vault, galaxy and collections, debugging, lint and idempotency, rollout safety |
| [Jenkins CLI](notes/jenkins-cli.md) | The bundled CLI, tokens, jobs and builds, the REST API with CSRF crumbs, jobs as code, maintenance windows, the Groovy console, recipes |

### Observability

| Note | What is inside |
| :-- | :-- |
| [Observability](notes/observability.md) | PromQL worth memorising, and alert rules that do not page at 3am for nothing |
| [Observability CLI](notes/observability-cli.md) | Metrics endpoints and promtool, the Prometheus and Alertmanager APIs, Grafana, Loki, Zabbix, Datadog, and a triage order |

## What is missing

Kept honest on purpose. These are the gaps I know about:

- **Helm and Argo CD.** The two tools my own projects lean on most, and the two notes that
  do not exist yet.
- **GitHub Actions.** Jenkins is covered; Actions is what most new pipelines use.
- **AWS CLI.** In the stack, not in the notes.
- **Bash patterns.** `set -euo pipefail`, `trap`, `getopts`, the glue between the tools.
- **Networking and TLS.** `openssl s_client`, DNS, load balancer health checks.
- **Templates.** A runbook and a postmortem template that can be copied, not just described.

## How these are written

- Command first, then one line of reasoning, then the trap.
- Concept notes use the same idea in prose: definition, why it matters, then the
  mistake teams actually make.
- Distro or version specific behaviour is marked, not assumed.
- Anything destructive is labelled before it appears, not after.
- No filler. If a note does not have something I would actually use, it does not go in.

Notes grow as I hit the same problem a second time. If something here is wrong for your
setup, it is probably a version difference: check `--help` before trusting a flag.

## Licence

MIT, see [LICENCE](LICENCE). Copy the notes, correct them, send a pull request.
