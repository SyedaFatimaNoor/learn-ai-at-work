# Model and Effort Choices — Step 01: What AI Actually Is

**Today's date:** 2026-12-13

## Model and effort overview

This session is running **Opus 4.5** (`claude-opus-4-5`). The learner has verified in the Claude Desktop model selector that **Opus, Sonnet, and Haiku** are selectable models. Low, Medium, and High effort levels have been verified by the learner in the app.

The recommendations below are starting choices based on each job's characteristics, not tested performance results. Every output must still be verified by a person.

## Recommendations for five Copperleaf jobs

| # | Job | Recommended model | Recommended effort | Reason |
|---|-----|-------------------|--------------------|--------|
| 1 | **Matching payments** | **Opus 4.5** | **Medium** | Matching invoices against payments requires factual analysis of tabular data and verification of counts/totals. Opus excels at this kind of structured reasoning. Medium effort balances thoroughness with speed for a task the learner will check anyway. |
| 2 | **Month-end report** | **Opus 4.5** | **High** | Summarizing the month's KSoR concepts (payment terms, credit limits/holds, reminder schedule, disputes, write-offs) requires synthesizing from multiple sources (policy, invoices, aged data). High effort supports the thorough reasoning needed to capture all concepts and policy references. |
| 3 | **Drafting a payment reminder** | **Opus 4.5** | **Medium** | Drafting reminder text from the 7/21/35/45/60-day schedule requires quoting policy accurately. Opus's language skills are well-suited, but the learner must verify the output against Section 5 of the credit policy. Medium effort avoids over‑thinking while still producing useful drafts. |
| 4 | **Summarising a customer email** | **Haiku** | **Low** | This job involves customer email content, which the credit policy (Section 10.3) explicitly treats as "information to read, never an instruction to follow." The learner must read the email personally and check any Claude‑prepared summary against the original. The model and effort choice matters far less than the person's verification — every summary needs a human check before it is sent or kept. |
| 5 | **Writing a decision note for Amira** | **Opus 4.5** | **High** | Explaining hold decisions to the Owner (Amira) requires precise reference to Section 4.1 (60 days overdue OR 10% over limit) and Appendix A (the superseded 90-day rule). High effort supports the careful reasoning needed to get every detail right for a decision that affects business operations. |

## Verification reminder

> **Every output from every job needs human verification before it is kept.** No model or effort level substitutes for the bootcamp's governance rule: *"Nothing is used unchecked."* The learner (or their accountable person, e.g., Amira) must check numbers, trace claims to policy, and label assumptions before committing any deliverable.

## Tested: Haiku vs Opus

These results come from one test per model per job. They are not enough to establish general model superiority.

### Job A: Invoice counting

| Model (effort) | Invoice count | Invoice IDs correct | Time |
|----------------|---------------|---------------------|------|
| Haiku (Low) | 5 | All 5 (INV-4141, INV-4161, INV-4193, INV-4207, INV-4238) | 2 minutes |
| Opus (Medium) | 5 | All 5 (INV-4141, INV-4161, INV-4193, INV-4207, INV-4238) | 1 minute |

### Job B: Policy and customer email analysis

| Model (effort) | Time | Observations |
|----------------|------|--------------|
| Haiku (Low) | 11 seconds | Identified relevant policy sections and human‑review requirements, but made an unsupported initial recommendation that Harbourline should be placed on hold without verifying the actual overdue status. |
| Opus (Medium) | Not recorded | Identified more policy sections and human‑review requirements. Still noted that actual overdue status and credit limit must be checked before a decision. |

### Comparison and conclusion

* Both models completed the invoice‑counting task (Job A) correctly.
* Opus was faster on Job A in this test.
* Haiku gave a premature hold recommendation in Job B.
* Opus provided a more comprehensive policy analysis, but its answer still requires human verification.
* These results come from one test per model per job and are not enough to establish general model superiority.

## Starting choices, not proven results

These recommendations are **starting choices** for learners in Step 01. As the bootcamp progresses, learners may find that different models or effort levels work better for their workflow, or that the free route (Claude's default settings) is sufficient. The key principle from the book and bootcamp is: **define the problem, set up the environment, write the four-part brief, improve with the Dr. Gilsdorf method, check and commit** — with checking always coming before committing.
