---
name: technical-writing
description: Write, review, or reorganize software guides, reference pages, and code comments. Use when behavior changes, readers struggle to find answers, or prose needs a single source of truth (SSOT), a check for missing exceptions, or cleanup of AI-generated filler.
---

# Help readers make the right decision

Follow the project's language, documentation ownership, generation, and verification rules. For a review, report findings only. When editing, update only the affected material.

## Choose a primary reader and task

For each page, identify what the reader already has, what they need to decide, how they will recognize success, and where they are likely to get stuck. Before creating a page, check whether an existing one can serve that task.

In a guide, give the shortest safe sequence in prerequisite order. Put risks before the relevant action and follow it with the success signal and recovery steps for likely failures. Introduce advanced options and implementation details as needed. Organize reference pages by what readers look up. Link first-use instructions and exhaustive parameter tables in both directions when they live on separate pages.

## Verify claims

- Distinguish current behavior, intended behavior, and observations from a particular version. Check the actual entry point, configuration precedence, implementation, and tests. When sources disagree, determine whether the implementation violates a documented promise, the docs are stale, or the conditions differ. If the evidence is inconclusive, describe the conflict and the missing evidence.
- Look for counterexamples to words like "always," "only," and "guarantees." Check relevant defaults, explicit overrides, invalid inputs, failures, and cancellation paths. Distinguish request acceptance, operation completion, and downstream effects.
- Where authorized, run examples from the documented working directory with the stated arguments and check the observable result. For operations with external effects, prefer isolation, previews, or existing records. State what each source establishes. Do not publish, delete, or overwrite data solely to verify prose.

## Keep a single source of truth (SSOT)

A fact can appear in several places. If it changes tomorrow, which source determines the new value and which copies require manual edits?

- Locate the existing definition. Distinguish a default, the effective value after overrides, and a value observed in one run. Give the conditions and evidence for each.
- Update the authoritative source first. Link to or generate exhaustive lists and volatile values. When copies are necessary, look for an automated comparison and check derived content after the change. If a help screen, IDE, or generated catalog extracts only the first sentence, include any condition that changes the reader's decision in that sentence.
- Keep essential failure conditions, exceptions, and safety limits where readers decide what to do. Link to the full explanation. Preserve original values and versions in historical records.

For example, if a configuration parser defines the default timeout, a guide can link to the reference generated from that parser. If a timeout leaves the remote operation running, warn about duplicate execution next to the retry step.

## Test how readers find and use the answer

Use headings that match tasks, configuration keys, or error messages readers search for. Use one term per concept. Navigate from the project entry point, then jump straight to the section a search would return. If readers must follow several links or scan unrelated material, add a direct link or split by topic. Restore missing conditions if reading the section alone could lead to misuse.

Assume a newcomer has no access to chat or review history. Can a user act safely, recognize the result, and recover from likely failures? Can a maintainer follow links to the state location, responsible component, and code to change? Apply the questions relevant to the page's intended task.

## Edit prose and code comments

Check the page's purpose and each paragraph's contribution before polishing sentences. Document requirements that types leave implicit near the interface, such as units, ownership, lifetime, ordering, and which outputs remain valid after failure. In internal comments, explain what breaks if a constraint is violated. In test comments, explain why unusual inputs or indirect observations are necessary.

Remove code narration, chat references, and review history. Keep reasons that still prevent mistakes. For AI-generated filler, repeated rules, or a broader documentation audit, use the [anti-slop checklist and examples](references/anti-slop.md).

"Shutdown cancels tasks" can hide who waits. If the implementation guarantees it, write "Shutdown requests cancellation and waits for workers to exit before releasing the connection." If it only requests cancellation, identify who must wait for workers to exit.

## Handle superseded guidance

Describe current behavior in ordinary guides. Keep old usage and upgrade steps in migration instructions. When a new decision supersedes an earlier one, state its scope and preserve conditions and reasons that still apply. Follow project retention rules. Keep experiment versions, samples, denominators, counterexamples, and limits on conclusions.

## Review in two passes

First, check the actor, action, conditions, timing, obligations, exceptions, and consequences against evidence. Then remove material that does not affect the reader's decision and check that the promises still mean the same thing.

Run the project's relevant checks. Report changes to reader actions, evidence collected, and anything unverified. A working link confirms reachability. A compiling example confirms compilation.
