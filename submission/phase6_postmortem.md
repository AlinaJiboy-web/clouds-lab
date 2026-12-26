# Phase 6 — Capstone Post-mortem

Copy this file to `submission/phase6_postmortem.md`, fill in every answer slot, and commit it:

```bash
cp phase-6-capstone/postmortem_template.md submission/phase6_postmortem.md
```

**How to fill it in.** Each answer sits between a pair of `<!--answer:...-->` markers. Replace
the `TODO` line with your answer — **leave the markers themselves untouched**, they are how the
grader finds your answers. Anything you write outside the markers is ignored, so add extra
prose, tables or screenshots freely.

Numbers in section 1 must **match `submission/phase6_report.json`** — copy them across, do not
retype from memory; they are checked against it.

---

## 1. Facts from your runs

Numbers only.

| | Value |
|---|---|
| Resources Terraform created (`terraform.resource_count`) | <!--answer:tf_resource_count-->23<!--/answer--> |
| Load test: requests sent (`loadtest.requests`) | <!--answer:load_requests-->709<!--/answer--> |
| Load test: p50 latency, ms (`loadtest.latency_ms.p50`) | <!--answer:load_p50_ms-->190.7<!--/answer--> |
| Load test: p99 latency, ms (`loadtest.latency_ms.p99`) | <!--answer:load_p99_ms-->65705.6<!--/answer--> |
| Peak Cloud Run instances during the test (`loadtest.max_instances`) | <!--answer:load_max_instances-->3<!--/answer--> |
| Resources left in state after destroy (`destroyed.resources_remaining`) | <!--answer:tf_remaining-->TODO<!--/answer--> |

---

## 2. Infrastructure as code

**From zero, and back.** What did `terraform apply` create that you had built by hand across
Phases 4 and 5, and what did it *not* create (and why not)? After `terraform destroy`, what
still exists in your project, and why is that the right split? (~80 words)

<!--answer:iac_scope-->
terraform apply recreated everything I had built by hand in Phases 4 and 5: the Cloud Run v2 service (chat-tf), the BigQuery dataset (eurecomgpt_tf) and its data-load job, the custom IAM role and service account, the log sink, the log-based metric, and the alerting policy and email channel. It did NOT create the Artifact Registry repository, the Firestore database, the GCS state bucket, or the container image - those were created in earlier phases and are shared across phases. That split is right because those resources are durable, shared infrastructure with their own lifecycle; Terraform should own only what belongs to this service and can be cleanly destroyed with it.
<!--/answer-->

**Something broke.** Every capstone hits at least one apply or destroy error — a missing API, a
permission the sink needed, a name already taken, an ordering problem. Describe one you hit,
what the error said, how you diagnosed it, and what the fix was. (~70 words)

<!--answer:what_broke-->
During terraform apply, agent-operator got a 403 on storage.buckets.get when Terraform tried to read the GCS state bucket. The error read: "Error acquiring the state lock ... googleapi: Error 403: ... storage.buckets.get". I diagnosed it by checking the agent-operator IAM bindings and seeing it lacked any Storage role. The fix was to grant roles/storage.legacyBucketReader to agent-operator on the specific bucket. After that, a second 403 hit on project IAM bindings (Terraform needed to set project-level IAM); I temporarily granted roles/resourcemanager.projectIamAdmin, ran apply, then revoked it.
<!--/answer-->

---

## 3. Elasticity, measured

**Explain the scale-out.** Using your numbers from section 1: why did Cloud Run reach the peak
instance count it did — which setting in `main.tf` decided that, and what would have happened
with Cloud Run's default concurrency of 80? Where does the p99 latency come from? (~90 words)

<!--answer:elasticity_explanation-->
Cloud Run scaled to 3 instances - exactly the max_instance_count = 3 cap set in main.tf - because the 20 concurrent clients sent requests faster than a single instance could handle them at max_instance_request_concurrency = 5. With 20 clients and concurrency 5, 4 instances would be needed to absorb full load, but the cap stopped it at 3, causing the 429 rate-limit responses (77% error rate). With Cloud Run's default concurrency of 80, a single instance would absorb all 20 clients (20 < 80), so the service would never have scaled beyond 1 instance and there would be no 429s. The p99 of 65,705 ms comes from requests that queued behind the concurrency cap and waited up to two minutes - the full load test duration - before timing out.
<!--/answer-->

**The log sink.** Paste the query you wrote yourself against the request-log table in BigQuery
— not the worked example from Task 6 — and one line of its result. (verbatim)

<!--answer:log_sink_query-->
Query:
SELECT httpRequest.status AS status, COUNT(*) AS count
FROM `project-50465ec8-48f4-4544-a11.eurecomgpt_logs.*`
GROUP BY status
ORDER BY count DESC

One sample result row: | 429 | 547 |
<!--/answer-->

---

## 4. At 1,000× scale

**What breaks first.** If a thousand times more users arrived tomorrow, which component of the
stack you built — the Cloud Run service, Firestore, the BigQuery retrieval query, the model
download at startup, the single region — fails first, how would you know (which metric or alert),
and what is the first change you would make? (~100 words)

<!--answer:scale_1000x-->
The Cloud Run service would fail first. At 1000x the current load (20 clients -> 20,000 clients), max_instance_count = 3 would immediately become the bottleneck: with concurrency 5, we can handle 15 simultaneous requests; 20,000 concurrent clients would be almost entirely rejected with 429s before the model or Firestore were even reached. I would know from the chat_5xx alerting policy firing and from the Cloud Run instance utilization metric hitting 100% across all 3 instances. The first change: raise max_instance_count to at least 1000 and increase max_instance_request_concurrency. After that, Firestore write contention on session counters would become the next bottleneck.
<!--/answer-->
