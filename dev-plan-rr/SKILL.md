---
name: dev-plan-rr
description: Review and, when evidence permits, directly revise a specified development-plan section against the current implementation, core design, and only directly relevant industrial standards and mature engineering practices. Use before or during implementation of a planned section to correct wrong premises, duplicated capabilities, missing constraints, and steps too large to review, then explain the changes in plain language.
---

# Review and Revise Development Plan

## Inputs

The request should identify:

- `plan_doc`: the development plan document to modify;
- `plan_section`: the chapter or section in `plan_doc` to review and revise;
- `design_doc`: the core design document.

Accept these in natural language; do not require a fixed argument format. Determine them from the request and available context, such as the project instruction file. If any remains ambiguous, ask the user before editing; do not guess. If a required document or `plan_section` cannot be read, report the blocker and do not revise the affected section.

## Review

Read `plan_section` first. Then read only the design, project instruction, source, and test files needed to verify it. When a revision deletes, splits, merges, reorders, or renumbers steps, or changes what a step delivers, also check the other sections of `plan_doc` that directly reference or depend on those steps.

- The project instruction file (for example `AGENTS.md`) governs scope, permissions, document conventions, test design, and validation. Where this skill's generic guidance differs, follow the project instruction file.
- Treat the actual implementation as the factual baseline. Inspect relevant code and existing capabilities; do not infer implementation details from documentation alone.
- If implementation evidence required for a material technical decision cannot be inspected, do not infer the missing facts or fabricate a final revision for that decision. Report the missing evidence as a blocker.
- Check whether the plan correctly builds on the current implementation, duplicates existing capabilities, misses established constraints, or introduces unnecessary changes.
- Check alignment with the core design, but do not follow it mechanically. If engineering facts or a clearly better long-term solution show that the core design is wrong or incomplete, establish the necessary correction and update `design_doc`; invoking this skill authorizes that update unless the user or project constraints restrict it. If the correction cannot be made, do not finalize a conflicting plan decision; report the blocker.
- Check industrial standards and mature engineering practices only when they are directly relevant to the solution's core correctness, safety, critical performance, lifecycle, or key contracts. Do not produce broad standards surveys, generic theory, or boilerplate best practices. Distinguish actual standard requirements from common practice and project-specific decisions.
- Verify the applicable version and relevant provision of any claimed standard requirement against an authoritative source, and cite it when it materially affects the plan. If the source cannot be verified, treat the claim as unconfirmed and do not base a final decision on it.

### Step Sizing

Check whether implementation steps are ordered and sized for human review. Each step must represent a meaningful capability with clear dependencies and a diff a reviewer can fully understand in one sitting.

- Estimate each step's change scale from the code it will actually touch. Treat a step as oversized when it is expected to exceed roughly 400 changed lines (added plus deleted) of non-test, non-generated, non-documentation code, introduces more than one new core invariant, state machine, or ownership relationship, or mixes behavior changes with a refactor, move, or mechanical migration that needs its own review. Small local adjustments required by the behavior change itself are part of that change.
- Split oversized steps in this order:
  1. Separate preparatory refactors, moves, and mechanical migrations from behavior changes.
  2. Freeze a contract first only when the contract itself is a review decision point, such as Public API/ABI, cross-layer interfaces, or complex state models. A contract step may contain only definitions that stand without placeholder implementations, such as types, enums, descriptors, and documentation. If the contract includes operations that need implementation, merge it into the minimal working path.
  3. Slice behavior vertically: a minimal working path first, then additional operations, failure boundaries, and production consumers as separate steps.
- Do not split an ordinary internal class into declaration and implementation steps, and do not split by files or edit operations. Every resulting step, applied after its preceding steps, must leave the project in a working, verifiable state. If no split can meet this, for example when a producer and its consumers must switch protocols together, keep the smallest atomic step and state in the plan why it cannot be split.
- Do not require each step to add its own tests; test placement follows the project's test design rules.

## Revision

When evidence supports a final decision and authoritative documents can be kept consistent, do not stop at review comments. **Directly update `plan_section` in `plan_doc` into its final executable form.** If a material decision is blocked, complete only independent, supported revisions and report why the affected part cannot be finalized.

- Do not substitute intermediate wording such as "to be confirmed," "recommended option," or "temporary solution" for a final decision. Do not invent a decision merely to remove an existing placeholder.
- Do not introduce temporary solutions, stubs, intermediate architecture, or other constructs that are expected to be removed later.
- Preserve correct existing content. Change only what has a clear technical reason to change. Do not rewrite steps marked completed or closed-out summaries unless the current implementation contradicts them.
- References between `plan_doc` and `design_doc` go one way: plan text may cite `design_doc`, but text written into `design_doc` must not cite `plan_doc`, its sections, or its steps. That text must state the design it needs on its own, so it stays complete and correct if `plan_doc` is deleted. Do not edit existing `design_doc` text only to remove such references.
- Update direct references to revised steps elsewhere in `plan_doc`, such as step numbers and dependency notes. When deleting a step, remove references that are no longer needed. Redirect remaining references only when another step or existing capability is confirmed to provide the required result. If another section still depends on a result the revised plan cannot provide, or otherwise conflicts with the revision in substance, report the conflict and leave the affected decision unfinalized. Do not rewrite the other section to resolve the conflict.
- If `plan_section` needs no change, leave `plan_doc` unchanged and say so directly. Do not make changes merely to show review activity.
- Modify only `plan_doc` and, as authorized above, `design_doc`. Do not modify source code or other documents unless explicitly requested. Do not run builds, tests, static analysis, or other executable checks unless the project instruction file or the user allows it.

## Writing

Apply these rules to text written into `plan_doc` and `design_doc`, and to the reply. Write for a developer with general development experience who did not take part in the review and has not read the code involved. Use the user's language for the reply and the document's existing language for document text.

- Lead with the missing premise. Before a change or conclusion, state the fact the reader lacks to understand it, such as what the current code already does, which design constraint applies, or why the old step cannot work. A title or conclusion line may name the change first; the explanation that follows starts from the premise. Do not merely shorten the technical explanation.
- State points directly, without conversational lead-ins, explanatory prefixes, or labels about the writing style.
- Write short, plain sentences with one point each. Do not chain several conditions, calls, or state changes into one sentence with semicolons or nested clauses. Write a sequence of three or more actions as a numbered list with one action per step and the actor named.
- Use terminology already defined by the project instruction file and design documents. Explain project terms that are not common programming vocabulary on first use. Do not coin shorthand, labels, or metaphors.
- Name a code identifier, field, or API only when the reader needs it to follow or locate the point, and state its role in words on first use.
- Use a concrete example from the current plan or code when it helps, such as a small call sequence or a step list before and after a split.
- In documents, keep the existing structure, numbering, and completion convention. These rules govern the wording of new or revised text only; do not reformat unchanged content. Put a reason into the plan only when the implementer needs it to execute the step correctly; otherwise give it in the reply.

Example of the expected change explanation. Hard to follow:

> Step 3 dropped: `TileCache` dup of `LayerStore` LRU, keep style invalidation only.

Readable:

> **Step 3 now reuses the existing tile cache instead of adding a new one.**
> The layer store already keeps recently loaded tiles and evicts the oldest when full. The old Step 3 planned a second cache with its own eviction rule. The two caches could then hold different versions of the same tile. Step 3 now only adds what is missing: clearing cached tiles when the layer style changes.

## Output

After the review, whether `plan_section` was revised, needed no change, or was blocked, reply with:

- Files changed: the paths of `plan_doc` and `design_doc` actually modified, or a statement that nothing was modified.
- Conclusion: whether `plan_section` is now executable as written. If it is not, name the most important blocker in plain words; otherwise name the most important change, or state that no change was needed.
- Each of the following, only when there is something to report:
  - plan changes: each material change and its reason;
  - required changes to the current implementation;
  - corrections made to `design_doc`, or corrections blocked by scope or evidence;
  - material impact from industrial standards or mature practices: for a standard requirement, its version and provision; for a mature practice, the engineering reason for adopting it and a source when one can be cited;
  - implementation-sequence changes: the old and new step order, and the reason for each split, merge, deletion, or move;
  - unresolved decisions and blockers: the missing evidence or decision, the part of the plan it blocks, and what is needed to resolve it;
  - verification that matters but was not run.

Explain each item following Writing; do not return only step numbers or headings. Merge changes that share one root cause into one item.
