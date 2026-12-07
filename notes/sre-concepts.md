# SRE: the concepts

Site Reliability Engineering is what happens when software engineers are asked to run a
production system: instead of hoping it stays up, they treat reliability as a feature
with an engineering budget. These are the ideas that make that work.

## 1. What SRE is

SRE started at Google in the early 2000s as an operations team staffed by software
engineers. The definition that stuck: reliability is a product, so it gets requirements
(SLOs), a budget (error budget) and engineering work, not just vigilance.

The difference from traditional ops is not the tooling. It is the refusal to accept
"it is up because we watch it" as the design: if a task is repetitive, it is automated;
if a system is fragile, the fragility is a bug with a fix, not a personality trait.

## 2. SLI, SLO, SLA

Three terms that get mixed up constantly. They are a measurement, a target, and a
contract, in that order.

| Term | What it is | Example |
| :-- | :-- | :-- |
| **SLI** (indicator) | A measured number, from real traffic | 99.94% of requests returned 2xx in the last 28 days |
| **SLO** (objective) | The internal target for that SLI | 99.9% over 28 days |
| **SLA** (agreement) | A contract with a customer, with consequences | 99.5% monthly, or service credits |

An SLA should be looser than your SLO. The SLO is the line you defend internally; the
SLA is the line where money changes hands. Setting them equal means every incident is
also a commercial one.

Good SLIs are user-centric and measurable at the edge: request success rate, latency at
the 95th or 99th percentile, freshness of data, correctness of a job. CPU usage is not an
SLI, because no user has ever complained about it directly.

## 3. Error budgets

The error budget is `100% - SLO`. It is the amount of unreliability you are allowed to
spend, and it turns arguments about risk into arithmetic.

| SLO | Monthly budget (30 days) | Weekly | Daily |
| :-- | :-- | :-- | :-- |
| 99.5% | 3 h 36 m | 50 m | 7.2 m |
| 99.9% | 43.2 m | 10.1 m | 1.4 m |
| 99.95% | 21.6 m | 5 m | 43 s |
| 99.99% | 4.3 m | 1 m | 8.6 s |

That table is the whole argument for picking 99.9 and not 99.99: each nine costs roughly
ten times the engineering, and the difference between 43 minutes and 4 minutes a month is
usually invisible to users and very visible to the team.

What the budget buys:

- **Budget left** → ship. Take the risky deploy, run the experiment, move fast.
- **Budget spent** → freeze feature releases and spend the time on reliability work
  until the budget recovers. This is a policy agreed in advance, not a negotiation during
  an incident.

Without a written policy, the error budget is a dashboard nobody uses.

## 4. Toil and the 50% cap

Toil is work that is manual, repetitive, automatable, tactical, has no enduring value and
grows with the system. Restarting a stuck service by hand is toil; writing the health
check that restarts it is not.

Google's guidance is to keep toil under half of an SRE's time. The other half is
engineering: automation, capacity, reliability features. A team at 90% toil is not an SRE
team, it is an operations team with a different name, and it will never dig itself out.

Practical check: write down last week's work. Anything you did more than twice, by hand,
with the same steps, is a candidate.

## 5. Incidents: severity and roles

An incident is an unplanned degradation that needs coordination, not just a fix.

| Severity | Meaning | Response |
| :-- | :-- | :-- |
| **SEV1** | Users cannot use the product, or data is at risk | All hands, page immediately, status page |
| **SEV2** | Major feature broken, workaround exists | Page the on-call, update hourly |
| **SEV3** | Minor or internal impact | Ticket, fix in business hours |

For anything above SEV3, separate the roles:

- **Incident commander** — decides, does not debug. The single reason this role exists is
  that a debugging engineer cannot also run communications.
- **Communications lead** — status page, stakeholders, support.
- **Operations lead** — hands on the system.
- **Scribe** — timestamped timeline, which becomes the postmortem.

The trap: everyone debugs, nobody communicates, and the first external update arrives
after a customer has already escalated.

## 6. Postmortems

Blameless means the goal is the mechanism, not the person: what made this action look
correct at the time, and what would make it look wrong next time.

A useful postmortem has: impact in user terms, a timeline with timestamps, contributing
factors (plural, because there is rarely one cause), what went well, and action items
with an owner and a date. The action items are the only part that matters after a week.

"Be more careful" is not an action item. "Add a check that fails the pipeline when the
replica count drops below two" is.

## 7. Capacity and graceful degradation

Reliability is also arithmetic: how much load before it falls over, and what happens when
it does.

- Plan for **N+1**: one instance can be lost without user impact. N+2 for anything with a
  maintenance window.
- Prefer **load shedding** and timeouts over queues that grow until memory does.
- Test the degradation path: what does the site do when the database is slow, not down?
- Capacity planning uses the traffic trend, not the peak from last year.

## 8. Observability: three methods, not three tools

| Method | Best for | Signals |
| :-- | :-- | :-- |
| **Golden signals** (Google SRE) | A service, from the user's side | latency, traffic, errors, saturation |
| **RED** (Tom Wilkie) | Request-driven services | rate, errors, duration |
| **USE** (Brendan Gregg) | Resources: CPU, disk, network | utilisation, saturation, errors |

They are lenses, not products. Metrics, logs and traces are the data; these methods are
how you decide which question to ask first. A dashboard with forty panels and no method
is decoration.

## 9. In a small team

You do not need a 20-person SRE org to use this. Start with:

1. One user journey, one SLI, one SLO. Write it down, put it on a dashboard.
2. An error budget policy of two sentences: what happens when it is spent.
3. Severity definitions, and a named incident commander for SEV1.
4. A blameless postmortem within a week of every SEV1, with three action items that have
   owners.
5. A weekly hour for toil: pick the most repeated manual task and automate it.

Related: [DevOps concepts](devops-concepts.md), [DevOps vs SRE](devops-vs-sre.md).
