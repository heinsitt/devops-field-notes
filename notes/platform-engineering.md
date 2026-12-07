# Platform engineering: the concepts

Platform engineering is what happens when a company stops asking every product team to
solve the same infrastructure problem and builds the solution once, as a product those
teams want to use.

## 1. What it is

The working definition: designing and building the toolchains and workflows that let
software teams do infrastructure work themselves, safely, without a ticket.

The output is an **internal developer platform** (IDP): the set of capabilities a team
needs to go from an empty repository to a running, observable service. It is a product,
not a project, and it has users, a roadmap and a support model.

## 2. Why it appeared

DevOps said every team owns its systems end to end. That was right, and it created a new
problem: every team now needs to be expert in Kubernetes, pipelines, Terraform, secrets,
observability, ingress, backups and security policy. Multiply that by twenty teams and the
result is twenty slightly different half-broken stacks, plus a permanent backlog of
infrastructure tickets.

Platform engineering is the answer to **cognitive load**: a stream-aligned team should
spend its attention on the product, not on the CNI plugin. The platform absorbs the
repetition so the product teams keep the judgement.

Team Topologies names the shape: stream-aligned teams, platform teams, enabling teams and
complicated-subsystem teams, interacting through X-as-a-Service rather than tickets.

## 3. Platform as a product

The difference between a platform team and an ops team with a new name:

| Question | Platform team | Ticket-driven ops |
| :-- | :-- | :-- |
| Who is the customer? | The product engineers | Whoever filed the ticket |
| How is work chosen? | By adoption and user research | By queue order |
| What is shipped? | Capabilities, docs, golden paths | Individual environments |
| How is success measured? | Adoption, onboarding time, delivery metrics | Tickets closed |
| What happens when it is bad? | Users route around it, and you hear why | Nobody complains, they just wait |

A platform with no product manager and no user research drifts into building what the
platform team finds interesting.

## 4. Golden paths, not a prison

A golden path (paved road) is the supported way to do a common thing: create a service,
add a database, ship to production, add an alert.

- **Opinionated by default.** One blessed way, documented, maintained, with upgrades.
- **Escape hatches allowed.** A team with a real reason can leave the path; the platform
  then either supports the case or learns why the path does not fit.
- **Not a mandate.** If the path is good, adoption is voluntary and high. If it is
  mandatory, every weakness becomes an outage.

## 5. What is usually inside

| Capability | What it replaces |
| :-- | :-- |
| Service scaffolding | Copy-pasting an old repository and deleting half of it |
| CI/CD templates | Each team writing its own pipeline YAML |
| Environment provisioning | A ticket to infrastructure for a namespace or database |
| Observability defaults | Every service inventing its own dashboards and alerts |
| Secrets handling | Credentials in a wiki page |
| Service catalog | A spreadsheet of who owns what |
| Policy as code | A security review at the end of the quarter |

Start with the two that hurt most. A platform that ships everything at once ships nothing
on time.

## 6. Measuring a platform

- **Adoption**: share of services created through the platform, not beside it.
- **Time to first deploy**: a new service from empty repo to production.
- **Self-service ratio**: capabilities delivered without a ticket.
- **Delivery metrics of the teams using it**: the DORA four keys, measured on the
  consumers, not on the platform team.
- **Support load**: questions per week, and how many repeat.

If adoption is low, the problem is usually the product, not the marketing.

## 7. Anti-patterns

- **The platform nobody asked for.** Built from a conference talk, launched with a wiki
  page, used by no one.
- **The rebranded ops team.** Same ticket queue, new name, no self-service.
- **The monolith platform.** One giant repository and one giant pipeline that every team
  must change together.
- **Mandate first.** Forcing adoption before the path is better than what teams already do.
- **No ownership.** A platform with no on-call and no SLO becomes the least reliable thing
  in the company.

## 8. In a small team

Three engineers cannot build a platform company-wide, but they can build the thinnest
slice that pays for itself:

1. One repository template with a working pipeline, Dockerfile and health endpoint.
2. One way to get a namespace, a database and a secret, without a human.
3. One default dashboard and alert set that appears automatically for a new service.
4. Write the golden path down, in the repo, next to the template.

That is enough to stop the third team from solving the same problem the second time.

Related: [DevOps vs SRE vs platform](devops-sre-platform-compared.md).
