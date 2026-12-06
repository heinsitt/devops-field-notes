# DevOps vs SRE: what is actually different

The short answer: **DevOps is a way of working, SRE is a job with specific mechanisms.**
They are not competing methodologies and not two names for the same thing. One describes
how a team organises change; the other is a discipline that makes reliability a measured,
budgeted engineering problem.

## 1. Side by side

| | **DevOps** | **SRE** |
| :-- | :-- | :-- |
| **Origin** | 2009, practitioner movement (Debois, Shafer) | Early 2000s at Google, formalised in the SRE book |
| **What it is** | A culture and a set of practices | An engineering discipline with a job title |
| **Main question** | How fast can we change this system safely? | How reliable is it, and how much unreliability can we afford? |
| **Unit of work** | The change: commit, pipeline, deploy | The service: SLIs, SLOs, capacity, incidents |
| **Signature metrics** | Deployment frequency, lead time, change failure rate, recovery time | SLI vs SLO, error budget burn, toil percentage |
| **Signature mechanism** | Small batches, CI/CD, shared ownership, automation | SLOs, error budgets, toil cap, incident command, postmortems |
| **Scope** | Everything from idea to production | Production reliability and the engineering that protects it |
| **Who does it** | Everyone who builds or runs the product | A dedicated team, or engineers embedded in product teams |
| **Failure mode** | Automating a broken process: faster at breaking things | Reliability theatre: dashboards and SLOs nobody acts on |

## 2. Where they overlap

The overlap is why the words get mixed up, and it is real:

- Both reject the dev-versus-ops handover, and both put the builder on call for what they
  built.
- Both automate instead of adding headcount, and both treat infrastructure as code.
- Both measure instead of arguing: DORA metrics on one side, SLIs and error budgets on the
  other.
- Both want blameless learning after an incident.

If you are doing these four things, you are doing DevOps, and you are doing most of what
an SRE team would ask for anyway.

## 3. Where they actually differ

**Philosophy versus discipline.** DevOps says "teams should own their systems end to end"
and leaves the how to the team. SRE says "here is the mechanism: pick an SLI, set an SLO,
agree the error budget policy, cap toil at 50 percent". DevOps has no prescribed
mechanism; SRE is almost all mechanism.

**Flow versus risk.** DevOps is optimised for the speed and safety of change, so its
natural home is the pipeline. SRE is optimised for the reliability of the running system,
so its natural home is production: what breaks, how often, how bad, and what it costs to
prevent.

**Culture versus role.** DevOps is not a job title; anyone shipping software participates.
SRE is a role with its own ladder, and in most companies a specific team. You cannot hire
"a DevOps", but you can hire an SRE.

**Mechanism-free versus prescriptive.** A DevOps team can be excellent with no SLOs at
all, if the systems are simple and the blast radius is small. An SRE team without SLOs is
not an SRE team; it is an ops team with better tooling.

## 4. The third one: platform engineering

Worth naming because it is often the answer to "should we do DevOps or SRE?".

| | DevOps | SRE | Platform engineering |
| :-- | :-- | :-- | :-- |
| **Focus** | How teams work | Reliability of running systems | The internal platform teams build on |
| **Deliverable** | Practices and pipelines | SLOs, reliability work, incident response | Self-service platform, golden paths |
| **Success looks like** | Fast, safe change | Error budget respected, incidents short | Product teams ship without asking a platform team |

Platform engineering is DevOps economics applied as a product: instead of every team
solving Kubernetes and pipelines again, one team offers a paved road. It reduces
cognitive load, which is the same goal as SRE's toil cap, approached from a different
angle.

The full treatment of the platform role, and a three-way comparison with the
business case for each, lives in [`platform-engineering.md`](platform-engineering.md)
and [`devops-sre-platform-compared.md`](devops-sre-platform-compared.md).

## 5. How they combine in one team

The pattern that works at most companies:

1. **DevOps practices for delivery** — trunk-based development, one pipeline, small
   batches, deploy decoupled from release.
2. **SRE mechanisms for reliability** — one SLI and SLO per user-facing service, an error
   budget policy, severity levels, a named incident commander, blameless postmortems.
3. **Platform engineering to make both cheap** — the pipeline and the observability come
   from a platform, not from each team's memory.

The order matters: SLOs without delivery discipline produce a team that knows exactly how
unreliable it is and cannot ship the fix. Delivery discipline without SLOs produces a team
that ships confidently into an outage.

## 6. Arguments that are already settled

- **"SRE is just ops with a new name."** No: the toil cap and the error budget change what
  the team is allowed to spend time on. An ops team that never automates is not SRE.
- **"DevOps replaced SRE."** No. DevOps is broader and older as a label; SRE is one
  concrete way to implement the reliability half of it.
- **"We need a DevOps team."** You need a platform or reliability team, and product teams
  that own their services. A team named DevOps that takes tickets is the old model with a
  new badge.
- **"SLOs only work at Google scale."** A single SLO on one user journey is useful at any
  size, and it costs an afternoon.

## 7. For a small team

If you are three engineers running a bank's internal platform, you do not have to choose:

- Adopt the DevOps minimum: one pipeline, small changes, versioned infrastructure, shared
  on-call.
- Add the SRE minimum: one SLO for the most important user journey, an error budget policy
  of two sentences, severity definitions, and a postmortem after every major incident.
- Skip the parts that need a department: a dedicated SRE org, a 50 percent toil cap, and
  formal incident command training can wait until there are enough people to rotate.

That combination is what most small teams actually need, and it is what the other notes in
this repository are written for.
