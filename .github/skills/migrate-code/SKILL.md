---
name: migrate-code
description: "Use when: migrating or translating code between languages, frameworks, namespaces, or architectures while preserving behavior. Performs a required interactive decision phase before edits, renews names and comments, and delays tests until review and approval."
argument-hint: "Describe the source code and target language or framework"
user-invocable: true
---

# Migrate Code

Migrate code without guessing. Separate proposal, approval, implementation, review, testing, and follow-up suggestions so the user remains in control of every consequential decision.

## Non-Negotiable Rules

1. Do not edit or generate migrated code before the decision phase is complete and the user has approved the migration plan.
2. Do not infer consequential choices such as namespace shape, class versus struct, task or concurrency model, public API design, error handling, or ownership semantics. Propose choices and ask for a decision.
3. Preserve behavior unless the user explicitly approves a behavioral change. Record approved behavioral changes in the plan.
4. Use a ping-pong process: ask one focused group of questions, wait for the answer, update the plan, and continue. Never ask the user to approve an underspecified plan.
5. Ask about every missing or ambiguous requirement before implementation. A useful answer is required; do not silently fill a hole with a default.
6. At the final summary, suggest fixes and better approaches only. Do not implement them unless the user separately requests the work.

## Required Workflow

### 1. Inspect and Capture Intent

Read the relevant source code, build files, tests, and project conventions. Do not edit anything yet.

Extract and retain, outside the migrated source, a compact migration map containing:

- Source language, target language, framework, and relevant versions.
- Existing behavior, dependencies, entry points, public contracts, and side effects.
- Useful meaning carried by every existing comment before any comment is removed.
- Proposed namespace mapping and type mapping.
- Proposed modern method, argument, and field names.
- Decisions that could alter class, struct, task, concurrency, ownership, lifetime, or error-handling behavior.
- Known ambiguities, risks, and missing acceptance criteria.

### 2. Complete the Ping-Pong Decisions

Before implementation, present the findings and ask focused questions in rounds. Each round should cover only closely related decisions and must wait for the user's answer.

Always resolve at least these topics:

1. **Namespace:** Offer concrete, brand-new namespace alternatives. Ask which one to use before creating migrated files or types.
2. **Behavioral and type choices:** For each consequential choice, suggest the applicable `class`, `struct`, `task`, async, threading, ownership, or error-handling alternatives. Explain the tradeoff briefly and ask which to approve. Do not make these changes during proposal mode.
3. **Method names:** Propose brand-new, idiomatic names for every migrated method. Do not merely transliterate old method names. Ask the user to approve or revise the names.
4. **Arguments:** Propose clear target-language argument names that match their approved methods and semantic role. Ask for approval rather than retaining weak or generic source names without discussion.
5. **Fields:** Use the common `_lowerCamelCase` format for migrated instance fields, such as `_itemCount`. If this conflicts with a target-language convention or public contract, propose the exception and ask for approval.
6. **Comments:** Confirm that all old comment text will be removed and that replacement comments will be newly written from the captured meaning and current code. Do not preserve old wording or formatting as final comments.
7. **Scope and compatibility:** Ask whether exact source compatibility, binary compatibility, serialized shapes, public API compatibility, and observable side effects must be preserved.
8. **Holes:** Explicitly list any unanswered questions or gaps and ask for them before proceeding. Continue ping-pong until no consequential hole remains.

Do not begin migration until the final plan is approved in response to an explicit confirmation request.

### 3. Migrate Only After Approval

Implement only the approved migration plan.

- Keep externally observable behavior unchanged unless an approved change says otherwise.
- Apply the approved namespaces.
- Apply the approved brand-new method names and matching argument names.
- Apply `_lowerCamelCase` to migrated instance fields except for approved exceptions.
- Respect approved class, struct, task, async, ownership, lifetime, and error-model decisions.
- Do not introduce unrelated refactors, new features, formatting churn, dependency changes, or speculative improvements.
- If implementation exposes a new ambiguity, stop, explain it, and start another ping-pong round before editing further.

### 4. Renew Every Comment

Treat source comments as design input, not as text to carry forward.

During migration:

1. Read and capture the useful meaning, warnings, constraints, examples, and rationale from the old comments.
2. Remove all old comments and their wording from the migrated source.
3. Write brand-new target-language comments that reflect the actual migrated code and the captured intent.
4. Ensure meaningful code units, helpers, non-obvious logic, constraints, and API boundaries are fully explained with fresh comments.
5. Remove obsolete, redundant, misleading, and implementation-copy comments rather than reintroducing them verbatim.
6. Do not copy old comment text merely to achieve coverage; zero old comment wording should survive unless the user explicitly records an exception in the approved plan.
7. Verify the result is fully commented, concise, accurate, and composed for the migrated implementation.

Comments used to understand helpers are also replaced with new comments. No migrated file should be a mechanical uncommented translation.

### 5. Review Before Tests

After implementation, inspect the migrated result for:

- Behavioral equivalence and approved differences.
- Namespace and approved type-model decisions.
- Consistency of method, argument, and `_lowerCamelCase` field names.
- All old comments being gone and replacement comments being accurate and complete.
- Dependency, API, concurrency, lifetime, resource, and error-handling regressions.
- Unapproved changes or unrelated churn.

Present the review findings first. Do not add or run tests yet.

### 6. Ask Before Adding Tests

After the review, ask the user whether to add or update tests and what the test scope should be. Offer focused choices such as unit tests, behavior/regression tests, integration tests, migration compatibility tests, or a specified subset.

Wait for approval. Once approved:

- Add tests at the end of the migration workflow.
- Prefer tests that protect externally observable behavior and the approved migration decisions.
- Run the smallest relevant suite first, then widen only if results require it.
- Fix failures caused by the migration, preserving the approved plan. Escalate any new design decision through ping-pong instead of guessing.

Never add tests silently before this explicit review-and-approval stage.

### 7. Summarize and Suggest Only

At completion, provide:

- A concise summary of migrated behavior and files changed.
- The approved naming and structural decisions.
- The comment-renewal result.
- Review outcome and test results, when tests were approved.
- Remaining risks, assumptions, and verification limits.

After the summary, list possible fixes and better approaches as suggestions only. Do not implement them automatically. Ask which suggestion, if any, the user wants to pursue.

## Response Template

Use this sequence when performing a migration:

1. **Inspection summary** — what was found, with no edits.
2. **Open decisions and holes** — concrete options and focused questions.
3. **Approved plan** — repeat the confirmed decisions and ask for final approval.
4. **Implementation report** — after implementation only.
5. **Review findings** — before tests.
6. **Test approval question** — ask after review.
7. **Validation report** — only if testing was approved.
8. **Final summary** — followed by suggestions only and a follow-up question.

## Stop Conditions

Stop and ask immediately when:

- A namespace option has not been approved.
- A class, struct, task, concurrency, ownership, lifetime, or error-model choice could change behavior.
- Method or argument names are unclear or unapproved.
- A field-naming exception may be needed.
- A source comment's intent cannot be determined.
- A compatibility requirement or expected behavior is missing.
- A migration cannot be verified from the available files or tests.
- The user has not approved tests after the review.
