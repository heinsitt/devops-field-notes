# DevOps, SRE and platform engineering compared

Three names that get used as if they were three ways to do the same job. They are not.
Each one answers a different question, and a company usually needs all three answers,
even when one team provides them.

## 1. One line each

- **DevOps** — a way of working: the people who change a system also run it, in small
  batches, through an automated pipeline.
- **SRE** — an engineering discipline for reliability: measure it with SLIs and SLOs,
  spend it with an error budget, and engineer away the toil.
- **Platform engineering** — a product discipline: build the internal platform that lets
  every product team do infrastructure work themselves, without tickets.

## 2. Side by side

| | **DevOps** | **SRE** | **Platform engineering** |
| :-- | :-- | :-- | :-- |
| **Primary customer** | The product team and its users | The users of a running service | The company's software engineers |
| **Primary output** | Practices: pipeline, small batches, shared ownership | SLOs, reliability work, incident practice | An internal developer platform and golden paths |
| **Main question** | How fast can we change this safely? | How reliable is it, and what may we spend? | How little friction does a team meet on the way to production? |
| **Signature metric** | Lead time, deployment frequency, change failure rate | SLI vs SLO, error budget burn, MTTR | Adoption, time to first deploy, ticket volume |
| **Signature mechanism** | CI/CD, trunk-based development, feature flags | Error budgets, toil cap, incident command, postmortems | Service templates, self-service environments, policy as code |
| **Failure mode** | Faster at breaking things | Reliability theatre nobody acts on | A platform nobody uses |
| **Is it a job title?** | Usually a role name for automation work | Yes, a defined role | Yes, a defined role |

## 3. Where all three overlap

Enough to confuse any job description:

- All three automate instead of adding people.
- All three treat infrastructure as code, in Git, with review.
- All three touch CI/CD and observability, because both are needed everywhere.
- All three believe the team that builds a service should be able to run it.

The overlap is why one person can do all three jobs in a small company. The difference is
which question that person is answering on a given day.

## 4. Why a company needs each

The honest business case, without the slogans:

| Pain | What it costs | What fixes it | Evidence it worked |
| :-- | :-- | :-- | :-- |
| Releases are rare events with a war room | Cost of delay, high change failure rate, fear of Friday | DevOps practices: small batches, one pipeline, rollback you have practised | Lead time down, deploy frequency up, failure rate flat or lower |
| Outages are surprises and recovery is improvised | Revenue, trust, and engineers who leave | SRE: SLOs, error budget policy, severity levels, incident command, blameless postmortems | Error budget respected, MTTR down, repeat incidents down |
| Every team rebuilds the same stack, onboarding takes weeks | Duplicated effort and permanent cognitive load | Platform engineering: templates, self-service, golden paths, defaults for observability and secrets | Time to first deploy down, adoption up, infrastructure tickets down |

Notice what each one actually sells: **DevOps sells speed without chaos, SRE sells
reliability you can budget, platform engineering sells leverage.** A company that buys only
one of them gets a lopsided system: fast and fragile, reliable and slow, or consistent and
disconnected from its users.

## 5. How they fit in one organisation

| Pattern | Shape | Good for | Watch out for |
| :-- | :-- | :-- | :-- |
| **Embedded** | DevOps or SRE sits inside the product team | Context, fast feedback, real ownership | Inconsistency across teams, duplicated tooling |
| **Central platform (X-as-a-Service)** | One team ships the platform, product teams consume it | Leverage, consistency, small company with many services | Platform drifts from what teams need |
| **Central SRE, embedded on-call** | SRE team owns practice, product teams carry the pager | Reliability standards without a separate ops silo | Needs real authority to freeze releases |
| **Enabling team** | A small group teaches, then leaves | Spreading practice fast | Becomes permanent support if it never leaves |

The pattern matters less than two rules: the platform must have real users, and whoever
carries the pager must be able to stop a release.

## 6. Choosing by symptom

| If this is the pain | Start with |
| :-- | :-- |
| "A deploy takes a week and needs a meeting" | DevOps practices, not a new tool |
| "We cannot tell whether we are reliable" | One SLI, one SLO, one dashboard |
| "A new service takes three weeks of tickets" | The thinnest platform slice: template plus self-service |
| "Every team's stack looks different" | Golden paths and defaults, offered before mandated |
| "We are afraid to ship" | An error budget policy and a practised rollback |
| "We cannot hire anyone who knows our stack" | Better golden paths; that is a platform problem, not a hiring one |

## 7. Titles, and the small-team reality

Job titles in this space are unreliable: the same work appears as "DevOps Engineer", "SRE",
"Platform Engineer", "Cloud Engineer" and "Infrastructure Engineer". Read the
responsibilities, not the title.

In a team of three, one person usually holds all three hats:

- **DevOps hat** on Monday: make the pipeline fast, make the change small.
- **SRE hat** when something breaks: define the SLO, run the incident, write the postmortem.
- **Platform hat** on Friday: turn the thing you did by hand twice into a template.

That is not a compromise. It is the same three questions, asked by the same person, in the
order the week demands. The other notes in this repository are the commands for each hat.
