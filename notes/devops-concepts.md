# DevOps: the concepts

The ideas behind the tools. Every command in the other notes exists to serve one of
these, and most failed "DevOps transformations" skipped the ideas and bought the tools.

## 1. What DevOps is

DevOps is a set of practices and a culture that remove the wall between the people who
change a system and the people who run it, so change becomes small, frequent and safe.

The term appeared around 2009 (Patrick Debois, Andrew Clay Shafer) as a reaction to a
real failure mode: development measured on shipping features, operations measured on
stability, each optimising against the other. Deployments became events, events became
incidents, and both sides learned to be afraid of Friday.

The goal is flow: a change should move from an idea to production quickly, with feedback
at every step and without a handover that loses context.

## 2. CALMS

The five-part summary most teams use to audit themselves.

| Letter | Meaning | What it looks like when it is real |
| :-- | :-- | :-- |
| **C**ulture | Shared ownership of production | The team that writes the service also carries the pager for it |
| **A**utomation | Remove manual steps, not people | Builds, tests and deploys run from a pipeline, not from a laptop |
| **L**ean | Small batches, limit work in progress | Small pull requests, one change per deploy, no release trains |
| **M**easurement | Decisions from data | Lead time, change failure rate and latency, not opinions |
| **S**haring | Knowledge is not a moat | Runbooks in the repo, postmortems that everyone can read |

If a team scores high on automation and low on culture, they get faster at breaking
things. That is why the letters are not a menu.

## 3. CI, continuous delivery, continuous deployment

Three terms that get used as synonyms and are not.

| Practice | What it guarantees | What it does not |
| :-- | :-- | :-- |
| **Continuous integration** | Every merge builds and tests against the main branch | That the result is deployable |
| **Continuous delivery** | Main is always in a releasable state; the release is a decision | That every commit goes live |
| **Continuous deployment** | Every commit that passes the pipeline goes to production | That anyone reviewed the change |

Continuous deployment is only safe when the test suite, the rollback path and the
observability are already trustworthy. Skipping to it is how a team learns the
difference the hard way.

## 4. The four keys

DORA's four metrics, and the reason they are used instead of "number of deploys":

| Metric | The question it answers |
| :-- | :-- |
| **Deployment frequency** | How often can we ship a change? |
| **Lead time for changes** | How long from commit to running in production? |
| **Change failure rate** | What share of changes cause a degradation? |
| **Failed deployment recovery time** | How fast do we get back to normal? |

Speed and stability move together, not against each other: teams that deploy small
changes often also have the lowest failure rates, because a small change is easy to
reason about and easy to reverse. Elite bands are roughly multiple deploys a day, lead
time under an hour, change failure rate around five percent, recovery under an hour.

## 5. Flow: decouple deploy from release

The practice that makes frequent delivery safe:

- **Small batches.** One logical change per pull request, reviewable in minutes.
- **Trunk-based development.** Short-lived branches, merged daily, behind a flag if needed.
- **Feature flags.** Ship the code dark, turn it on separately. A deploy stops being a
  release, so a rollback is a flag change instead of a redeploy.
- **Reversible by default.** Database migrations that work with both the old and the new
  code, so a rollback does not need a data restore.

The trap: flags accumulate. A flag with no owner and no removal date becomes a permanent
branch in production.

## 6. Feedback, not blame

Fast feedback is the other half of flow: telemetry that answers "did my change break
something" in minutes, alerts that page a human only when a user is affected, and a
postmortem culture where the person who triggered the incident is the best source of
information rather than the target of it. The SRE note covers the mechanics.

## 7. What DevOps is not

- **Not a team.** A "DevOps team" that receives tickets is a rebranded ops team with
  extra steps. DevOps describes how teams work together, not a department.
- **Not a job title you can hire your way out of.** A "DevOps engineer" is usually a
  platform, automation or reliability engineer. The title is fine; the expectation that
  one person absorbs the culture is not.
- **Not a toolchain.** Kubernetes, Terraform and a pipeline do not create shared
  ownership. They make a good culture faster and a bad one louder.
- **Not "no ops".** Somebody still runs production. The question is whether they were in
  the design review.

## 8. In a small team

The order that works when there are three of you and no platform department:

1. Version everything, including infrastructure and pipeline definitions.
2. One pipeline that builds, tests and deploys from main. No manual steps that only one
   person knows.
3. Make the change small enough to roll back in minutes, and practise the rollback once.
4. Measure lead time and change failure rate before optimising anything else.
5. Agree who is on call, and give them the authority to stop a release.

Related: [SRE concepts](sre-concepts.md), [DevOps vs SRE](devops-vs-sre.md).

Related: [DevOps in banking](devops-in-banking.md) for the same ideas under regulatory constraints.
