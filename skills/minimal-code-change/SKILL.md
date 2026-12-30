---
name: minimal-code-change
description: Fix a bug or make a scoped behavior change while preserving existing callers and verifying the affected path.
---

# minimal code change

Identify the expected behavior and a concrete failing case. Read the relevant repository instructions, trace the normal entry point to the owning logic, and inspect callers that rely on its contract. Reproduce the issue or identify a focused existing test before editing when practical.

Change the smallest coherent unit that fixes the cause. Preserve public interfaces, existing data and unrelated working-tree edits. Reuse an existing helper only if its behavior fits. If the operation is retried or partial failure matters, verify the resulting state. Avoid opportunistic dependency updates and formatting churn.

Run the focused check through the affected entry point, including an ordinary success case and the triggering edge case. Add a regression test when existing coverage misses the distinction. Inspect the final diff for unrelated edits. Report the behavior changed, checks actually run and any remaining uncertainty.
