---
name: context-budget
description: Select relevant files, excerpts and prior decisions for context-heavy tasks. Use when working across a large repository, long document set or session handoff, or when the user asks to reduce token usage.
---

# Context budget

Identify the deliverable, the constraints that affect it and the evidence already supplied. If these are sufficient, do the work immediately. Keep context selection internal unless the user asks for an audit.

## Read to resolve a question

1. Start at the most specific pointer: an error message, symbol, heading, screenshot or named file. Inspect applicable project instructions. Search names or headings before opening large sources.
2. Read a complete unit of meaning around each match: a function and its contract, a paragraph with its qualifications, or a figure with its legend. Capture the path and symbol or section so the evidence is easy to find again.
3. Expand when a concrete dependency, contradiction or missing condition could change the result. For a changed return type, inspect its callers. For a metric, find its denominator and evaluation conditions. For a full audit, track coverage across the entire requested scope.
4. Reuse an observation while its source is current. Recheck mutable evidence after edits, branch switches or conflicting reports. Stop gathering once the next read would have no bearing on the deliverable or its verification.

For large command results, narrow the query or show the relevant failure and its surrounding lines. Preserve the exit status and indicate when output is partial. Prefer a deterministic calculation for counts or aggregates. Report exact token use or cost only when measured for the relevant run.

## Resume across sessions

When a handoff is needed, record the goal, binding decisions, verified state, source pointers, and the next unresolved action. Include the command and outcome of a decisive check. Keep rejected approaches only when repeating them would waste significant effort. Place the handoff in the response unless the user requests a file.

Example: “CSV import fails on a blank final row. The parser accepts it; the validator rejects it. Next inspect the empty-row rule in validate_rows and rerun the failing import case.” In an actual handoff, include the real path and test command.

Honor an explicit budget and surface any material coverage gap it creates. Keep the final answer as detailed as the task needs.
