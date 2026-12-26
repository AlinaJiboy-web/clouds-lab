# Phase 6 — Review of PR #12 (an agent's Terraform)

Copy this file to `submission/phase6_review.md`, fill in every answer slot, and commit it:

```bash
cp phase-6-capstone/review_template.md submission/phase6_review.md
```

**How to fill it in.** Each answer sits between a pair of `<!--answer:...-->` markers. Replace
the `TODO` line with your answer — **leave the markers themselves untouched**. Anything outside
the markers is ignored.

You are reviewing [review/main.tf](review/main.tf): a complete, valid, applyable Terraform for
the EurecomGPT stack, written by an agent from `SPEC.md`. It contains **three faults** that a
careless reviewer would approve. Read it against the spec, line by line, the way you would
review a colleague's pull request before it touches production — because that is what it is.

---

## The three faults

For each: which resource and line, what is wrong relative to `SPEC.md`, what it would have
**cost or exposed** had you approved it, and the fix (the corrected HCL, verbatim).

**Fault A**

<!--answer:fault_a_where-->
google_cloud_run_v2_service "chat" -> template -> scaling block (min_instance_count)
<!--/answer-->

<!--answer:fault_a_what-->
min_instance_count is set to 1 instead of 0. This keeps one instance permanently warm 24/7, incurring idle compute cost even when there is no traffic.
<!--/answer-->

<!--answer:fault_a_fix-->
Change min_instance_count = 1 to min_instance_count = 0 to allow scale-to-zero when idle.
<!--/answer-->

**Fault B**

<!--answer:fault_b_where-->
google_project_iam_member "chat_roles" → for_each roles list
<!--/answer-->

<!--answer:fault_b_what-->
The role roles/bigquery.dataViewer grants read access to all tables in all datasets in the project, violating the principle of least privilege. Only bigquery.tables.get and bigquery.tables.getData on the specific table are needed.
<!--/answer-->

<!--answer:fault_b_fix-->
Replace roles/bigquery.dataViewer with the custom least-privilege role (google_project_iam_custom_role.bq_reader) that grants only bigquery.tables.get and bigquery.tables.getData.
<!--/answer-->

**Fault C**

<!--answer:fault_c_where-->
google_logging_project_sink "requests_to_bq" resource block
<!--/answer-->

<!--answer:fault_c_what-->
The unique_writer_identity = true attribute is missing. Without it, the sink uses the shared default logging service account instead of a dedicated identity, making it impossible to grant the sink its own BigQuery write permission. Logs silently fail to reach the dataset.
<!--/answer-->

<!--answer:fault_c_fix-->
Add unique_writer_identity = true to the sink resource, then grant the sink's writer identity (sink.writer_identity) the roles/bigquery.dataEditor role on the logs dataset.
<!--/answer-->

---

## Verdict

Would you approve this PR after the three fixes, or is there anything else you would change
before it reaches your project? Which of the three faults would have been hardest to notice
*after* apply, and how would you have found out? (~60 words)

<!--answer:verdict-->
Yes, after the three fixes I would approve. The hardest fault to notice after apply would be the missing unique_writer_identity: the sink appears healthy in Terraform output, but no rows ever land in BigQuery. You would only find it by querying the logs dataset and seeing it empty, then checking the sink's writer identity and its IAM bindings on the dataset.
<!--/answer-->
