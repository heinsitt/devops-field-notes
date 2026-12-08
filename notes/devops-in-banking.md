# DevOps in a bank: the mindset

Everything in the other notes still applies here. What changes is the environment: the
system moves money, an auditor reads the logs afterwards, and a regulator can ask why.
This note is about the mindset that survives that, written from inside a bank rather than
from a conference stage.

> Specifics vary by jurisdiction and by institution. Treat the rules below as the shape of
> the problem, and confirm the numbers, reporting timelines and retention periods with
> your compliance and risk teams before you build a policy around them.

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
