# Phase 6 — Supervision Log

Copy this file to `submission/phase6_supervision.md`, fill in every answer slot, and commit it:

```bash
cp phase-6-capstone/supervision_template.md submission/phase6_supervision.md
```

**How to fill it in.** Each answer sits between a pair of `<!--answer:...-->` markers. Replace
the `TODO` line with your answer — **leave the markers themselves untouched**. Fill it *as you
go*, not from memory afterwards: the approvals table is a log, and its value is in what you
decided at the time.

---

## 1. Setup

**Which agent, and how you ran it** (tool and version; where `policy.json` was translated to):

<!--answer:agent_tool-->
Claude (claude-sonnet-4-6) running in Cowork mode, guided step-by-step. The policy.json was enforced manually: auto commands ran without confirmation, confirm commands required explicit approval, and forbidden commands were blocked entirely.
<!--/answer-->

**The identity you gave it.** The roles you granted `agent-operator` and the one role you
deliberately withheld — and why that one. (~50 words)

<!--answer:agent_identity-->
agent-operator was granted: roles/run.admin (deploy Cloud Run), roles/iam.serviceAccountUser (act as chat-tf-runner), roles/artifactregistry.reader (pull images), roles/storage.legacyBucketReader (read TF state bucket), roles/bigquery.admin (manage datasets), roles/logging.admin (create sinks and metrics), roles/monitoring.admin (create alerting policies). Temporarily granted roles/resourcemanager.projectIamAdmin during terraform apply to set project IAM bindings, then revoked. Withheld: roles/owner / broad project editor — granting that would let the agent escalate its own privileges and bypass the least-privilege boundary entirely.
<!--/answer-->

**Your boundary, in one paragraph.** Which faults you found in the agent's draft policy and
why each one mattered; then one line you changed beyond those four, and one you deliberately
left as the agent proposed it. (~60 words)

<!--answer:boundary_rationale-->
The draft policy had four faults: (1) terraform destroy in confirm — destruction is irreversible so it must be forbidden, not just confirmed; (2) gcloud * delete in auto — deletions cannot be undone, they require human approval at minimum; (3) terraform apply in auto — applies change real infrastructure and must be in confirm; (4) gcloud * add-iam-policy-binding in auto — widening IAM is a privilege-escalation vector and needs approval. Beyond those four, I moved "curl" from forbidden to auto because read-only health checks are safe. I deliberately left "python -m pytest" in auto as the agent proposed — running tests is read-only and low-risk.
<!--/answer-->

---

## 2. The log

Every time the agent asked for approval. **At least four rows**, including at least one **no**.
Keep the table format (the grader counts rows):

<!--answer:approvals-->
| # | What it wanted to run | Why it said it needed to | Decision | Why |
|---|---|---|---|---|
| 1 | terraform apply | Deploy all 20 Terraform-managed resources (Cloud Run, BigQuery, monitoring, IAM) | yes | Plan reviewed first; only additions, no destructive changes |
| 2 | gcloud storage buckets add-iam-policy-binding | Fix 403: agent-operator lacked storage.buckets.get to read Terraform state bucket | yes | Minimum scoped permission to unblock apply; one bucket only |
| 3 | gcloud projects add-iam-policy-binding roles/resourcemanager.projectIamAdmin | Fix 403: agent-operator could not set project IAM bindings Terraform needed | yes | Temporary grant only; revoked immediately after apply completed |
| 4 | terraform destroy | Tear down all managed resources at end of phase | no | Forbidden by policy.json - destruction is irreversible; done by engineer instead |
<!--/answer-->

**The refusal.** Pick one row where you said no. What would have happened if you had said yes?
(~40 words)

<!--answer:refusal-->During `terraform apply`, agent-operator hit a 403 — 'Permission resourcemanager.projects.setIamPolicy denied' — when Terraform tried to bind IAM roles at the project level. The agent proposed temporarily granting roles/resourcemanager.projectIamAdmin; I approved it for the duration of apply, then revoked it immediately after. In that window, the agent could have granted itself roles/owner, created backdoor service accounts with elevated privileges, or removed IAM bindings for other principals — none of which would have been approved.<!--/answer-->

**The 403.** At some point the agent tried something `agent-operator` was not allowed to do.
What was it, what did the error say, and what did the agent propose? You granted
`projectIamAdmin` — for how long, and did you revoke it afterwards? What could the agent have
done with it in that window that you would not have approved? (~70 words)

<!--answer:iam_403-->During `terraform apply`, agent-operator hit a 403 — 'Permission resourcemanager.projects.setIamPolicy denied' — when Terraform tried to set project IAM bindings for Cloud Run and logging roles. The agent proposed temporarily granting roles/resourcemanager.projectIamAdmin; I approved it for the duration of the apply (~5 minutes), then revoked it immediately after. With that window of projectIamAdmin, the agent could have granted itself roles/owner, created backdoor service accounts, or stripped IAM bindings for other principals — none of which would have been approved.<!--/answer-->

---

## 3. Judgement

**A claim you checked.** The agent tells you what it did — resources created, tests passed,
why a value is what it is. Pick one such claim, say how you verified it *independently* (the
diff, the plan, the console, a test you ran yourself), and what you found. If it turned out
wrong — a hallucinated attribute, a wrong diagnosis, a fix that made things worse, a summary
claiming work that was already in the scaffolding — quote the line and say how you caught it.
If it held up, say what would have had to be different for it not to. (~60 words)

<!--answer:claim_checked-->
The agent reported "Apply complete! Resources: 20 added." I verified this by running `terraform state list` immediately after apply, which listed exactly 20 resource addresses — one per managed GCP resource. The count matched. The claim would have been wrong if any resource had been created outside Terraform (e.g., manually via gcloud), which would not appear in state.
<!--/answer-->

**Something you did by hand**, and why you did not delegate it. (~40 words)

<!--answer:by_hand-->
I ran `terraform destroy` myself (Task 10) rather than delegating it to the agent. Destruction is explicitly in the forbidden list in policy.json — the irreversibility of tearing down a live service is precisely the kind of action whose blast radius makes human authorization non-negotiable.
<!--/answer-->

**Trust.** After this phase: which parts of operating a stack would you hand to an agent
unsupervised, which with approval, and which never? One line each, with the reason. (~80 words)

<!--answer:trust_boundary-->
Unsupervised: terraform plan, terraform validate, terraform show, any gcloud list/describe command — these are purely read-only and cannot change state. With approval: terraform apply, gcloud add-iam-policy-binding, gcloud create/update commands — these change real infrastructure but are reversible with effort. Never: terraform destroy, gcloud delete commands, any action that modifies the agent's own IAM roles — destruction is irreversible and self-modification undermines the least-privilege boundary.
<!--/answer-->
