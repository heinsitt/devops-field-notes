# DevOps in a bank: the mindset

Everything in the other notes still applies here. What changes is the environment: the
system moves money, an auditor reads the logs afterwards, and a regulator can ask why.
This note is about the mindset that survives that, written from inside a bank rather than
from a conference stage.

> Specifics vary by jurisdiction and by institution. Treat the rules below as the shape of
> the problem, and confirm the numbers, reporting timelines and retention periods with
> your compliance and risk teams before you build a policy around them.

## Contents

1. Why banking is genuinely different
2. The real tension is speed against evidence
3. Change management that helps
4. Segregation of duties inside a pipeline
5. Audit by default
6. Environment and data discipline
7. The release calendar is a control
8. Reliability targets with a regulator in the room
9. Blameless inside, accountable outside
10. What to automate first
11. Anti-patterns
12. First 90 days

## 1. Why banking is genuinely different

Four things are true here that are not true of a side project:

- **The failure mode is financial and irreversible.** A dropped payment, a double posting
  or a leaked card number cannot be fixed with a redeploy.
- **Someone audits the process, not just the outcome.** "It worked" is not evidence. Who
  approved it, what changed, and how you would know are all part of the record.
- **Access is a control, not a convenience.** Segregation of duties exists so that one
  person cannot both write and release a change into production unobserved.
- **The change calendar belongs to the business.** Month-end, payroll, regulatory reporting
  and festival periods are not suggestions, and a core banking upgrade can freeze the
  estate for a week.

## 2. The real tension is speed against evidence

DevOps language is about flow: small batches, frequent deploys, fast feedback. Banking
language is about control: approval, traceability, reversibility.

The mature answer is not to pick a side. It is to make the evidence a by-product of the
pipeline instead of a document someone writes afterwards. A change that carries its own
ticket reference, its own test results, its own approval and its own rollback plan is
faster to release than one that needs a meeting to reconstruct all four.

That is the mindset shift: **compliance is a feature of the pipeline, not a gate in front
of it.**

## 3. Change management that helps

Most banks run a change advisory process. The failure mode is a weekly meeting where
forty changes are approved in twenty minutes, which produces signatures without scrutiny.

What works instead:

| Change type | Example | Control |
| :-- | :-- | :-- |
| **Standard** | Redeploying the same image tag with no config change | Pre-approved, no CAB, still logged |
| **Normal** | New service, schema change, config change | Reviewed plan, named approver, scheduled window |
| **Emergency** | Fixing a live payment failure | Named approver on call, retrospective documentation |

The leverage is in the first row: the more work you can move into pre-approved standard
changes, the more the CAB can spend its attention on the changes that deserve it. That is
a DevOps argument that a risk team can accept, because it reduces risk rather than
bypassing control.

## 4. Segregation of duties inside a pipeline

Four-eyes is not a meeting, it is a property of the tooling:

- The engineer who opens the change request cannot be the only approver of it.
- The approval is recorded against the commit or the plan, not against a chat message.
- Production credentials are not held by the person who wrote the code; the pipeline
  assumes a role, and the role is audited.
- Break-glass access exists, is time-bound, raises an alert, and is reviewed afterwards.

In practice this means your pipeline needs an approval step that is a real gate, and an
audit trail that shows who clicked it. A pull request approval is only a control if branch
protection makes it one.

## 5. Audit by default

The traceability chain an auditor will ask for:

```text
change ticket -> commit -> pipeline run -> test evidence -> approval -> deployment -> verification
```

Design for that chain once and every release produces the evidence automatically:

- Commit messages carry the ticket reference, so the link is not reconstructed later.
- Pipeline runs are retained as long as your retention policy requires, not as long as
  the UI keeps them.
- Artifacts are immutable and identified by digest, not by a mutable tag.
- A software bill of materials is produced at build time, so "what is in production" is a
  fact rather than an inventory exercise.
- Logs are shipped somewhere append-only, with access that is itself logged.

The trap: a perfect audit trail that nobody reads. Evidence exists so that a question can
be answered in minutes, so rehearse the answer: pick a production change from last month
and reconstruct it from the record alone.

## 6. Environment and data discipline

- **Nobody deploys from a laptop.** Production access is through the pipeline, with an
  identity the audit log can name.
- **Break-glass is a procedure, not an account.** Time-bound, alerted, and reviewed the
  next working day. If it is never reviewed, it is just standing access with a nicer name.
- **Production data does not go to development.** Mask, subset or synthesise. A copy of the
  customer table on a test server is the incident, not the rehearsal for one.
- **Telemetry can be a data transfer.** Check whether logs, traces and metrics are allowed
  to leave the country before you point an agent at a SaaS endpoint.
- **Access is reviewed on a schedule.** Quarterly recertification is tedious, and it is
  also the only thing that catches the account someone kept after moving teams.

## 7. The release calendar is a control

Banking has predictable no-go periods, and they are known months ahead:

- month-end and quarter-end close, when finance and reporting run
- payroll dates, when transaction volume spikes
- regulatory reporting deadlines
- year-end, and the first working days of the new year
- major public holidays and festivals, when nobody is available to fix a failure
- vendor change windows for the core banking platform

Put the calendar in the repository, next to the pipeline, and let it be a scheduled gate
rather than tribal knowledge. Then plan the quarter around it: the work that must land
before a freeze is planned backwards from the freeze, not discovered two days before.

The mindset point: a freeze is not an obstacle to delivery, it is a deadline. Teams that
treat it as a deadline ship more in the open window than teams that fight it.

## 8. Reliability targets with a regulator in the room

SLOs still work here, with one adjustment: services are tiered by business impact, not by
technical convenience.

| Tier | Example | What it earns |
| :-- | :-- | :-- |
| **1** | Payments, transfers, card authorisation | Tightest SLO, 24/7 on-call, change review, tested rollback, DR drill evidence |
| **2** | Internet and mobile banking browse, statements | Standard SLO, business-hours escalation |
| **3** | Internal tools, reporting | Best effort, no pager |

Two rules that keep this honest:

- An error budget is for **prioritising engineering work**. It is not permission to breach
  a regulatory or contractual minimum. The stricter of the two always wins.
- RTO and RPO come from a business impact analysis, not from what the backup tool happens
  to achieve. A disaster recovery plan that has never been executed is a document, not a
  capability, and an auditor will ask for the date of the last drill.

## 9. Blameless inside, accountable outside

The internal culture and the external record are different audiences, and both are
compatible:

- **Inside**, the postmortem is still blameless. The person closest to the change knows
  most about why it looked safe, and fear removes that information.
- **Outside**, the report states impact, root cause, remediation and the date it was fixed.
  No names, no blame, but a real commitment and evidence that it was met.
- **Near misses get reported.** In a bank, the incident that almost happened is the cheapest
  lesson available, and it only exists if reporting one is not career-limiting.

## 10. What to automate first

In a regulated environment, automate in this order. Each step reduces risk, which is what
gets the next one approved.

1. **The evidence chain.** Ticket to commit to pipeline run to approval to deployment,
   generated automatically.
2. **Approvals as code.** Branch protection, required reviewers, environment protection
   rules: the four-eyes principle enforced by the tool instead of remembered by people.
3. **Drift detection.** A scheduled plan or diff that reports what changed outside the
   pipeline, because undocumented change is the finding auditors write up.
4. **Rollback.** A tested path back, with the same approval rigour as the way forward.
5. **Environment provisioning.** Namespaces, databases and secrets without a ticket.
6. **Access requests.** Time-bound, approved, logged, and expiring by default.

## 11. Anti-patterns

- **CAB theatre.** Forty changes approved in twenty minutes. The control exists on paper
  and nowhere else.
- **Shadow automation.** A cron job on a jump host that everyone depends on and nobody
  owns. It bypasses every control and is invisible to the audit trail.
- **A "DevOps team" that owns production but not the code.** That is an ops team with a new
  badge, and the handover it was supposed to remove is still there.
- **Manual production change with a ticket written afterwards.** The ticket becomes fiction.
- **Prod data in test, "temporarily", since last year.**
- **Freezing everything to be safe.** A bank that cannot change cannot fix, and the risk
  moves from change failure to unpatched systems.

## 12. First 90 days

If you are the person trying to bring this mindset into a bank, in this order:

1. **Map the real change path** for one service: who approves, what evidence exists, where
   it breaks. Write it down; half the constraints are undocumented habit.
2. **Pick one Tier 1 or Tier 2 service** and build the traceability chain end to end. One
   working example beats a policy deck.
3. **Convert one normal change into a pre-approved standard change**, with the risk team in
   the room, and measure how much time it saves.
4. **Rehearse the reconstruction**: pick last month's release and rebuild its evidence from
   the pipeline alone. Whatever is missing is your next automation.
5. **Write the runbook** for the top three failure modes, and test it with someone who did
   not write it.
6. **Keep the regulator and risk team close.** The teams that ship safely in banks are the
   ones that brought compliance into the design review, not the ones that surprised them.

Related: [DevOps concepts](devops-concepts.md), [SRE concepts](sre-concepts.md).
