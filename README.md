# No Mistakes Checker

A pre-delivery quality checker that reviews a job or deliverable before it is sent, attack-tests it for weak spots, scores it, and returns a clear pass/fail.

> No secrets are stored in this repository. Keep API keys, passwords, and tokens in a secure secret manager or environment variables, never in source files.

## What It Checks

1. **Title** - The title is clear, specific, and matches what was actually asked for.
2. **Description** - The description is complete, unambiguous, and consistent with the title.
3. **Deliverable** - The deliverable matches the promised output: right format, right scope, nothing missing, nothing extra.
4. **Budget** - The price or budget is stated, consistent everywhere it appears, and matches the agreed amount.
5. **Deadline** - The deadline is stated, realistic, and consistent with the delivery date promised.
6. **Script** - Any script, message, or proposal text is checked for errors, wrong names, wrong numbers, broken logic, and unclear wording.

## Attack Test

After the field checks, the checker deliberately attacks the work like a difficult client or reviewer would:

- Looks for contradictions between title, description, deliverable, budget, and deadline.
- Probes missing details, vague promises, and unverified claims.
- Tests edge cases in the script or workflow that could break in real use.
- Flags anything that would cause a revision request, dispute, or refund.

## Score and Verdict

- Each check contributes to an overall score.
- **Pass** - No blocking mistakes found; the work is safe to send or deliver.
- **Fail** - One or more blocking mistakes found; each failure is listed with what to fix before sending.

## Output Format

```text
Title: OK / Issue - <detail>
Description: OK / Issue - <detail>
Deliverable: OK / Issue - <detail>
Budget: OK / Issue - <detail>
Deadline: OK / Issue - <detail>
Script: OK / Issue - <detail>
Attack test: <weak spots found, or none>
Score: <score>
Verdict: Pass / Fail
Fixes required: <list, if any>
```

## Tests

5 tests cover the checker scenarios: clean work that passes, and work with mistakes in the checked fields that must be caught and failed before delivery.
