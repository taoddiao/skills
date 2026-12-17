---
name: change-verification
description: Select checks for a change, assess whether tests cover a regression, or evaluate existing evidence before delivery. Use to determine which checks are sufficient and to verify affected documentation, migration steps, and generated outputs.
---

# Limit conclusions to what the evidence shows

Identify the version and scope under review. For branches, confirm the base and target commits. For local changes, account for staged, unstaged, and untracked files. Read the relevant project instructions, check entry points, and build prerequisites. Run any checks the project requires.

## Work backward from possible failures

1. Identify the consumer, input, and observable result that could change. Follow the affected call, configuration, generation, packaging, or deployment paths to the actual consumer.
2. For each material risk, choose an observation that distinguishes correct behavior from the likely failure. Parsing a configuration cannot establish which configuration the runtime selected. A source-level unit test cannot establish that an installed package contains a resource. Check the consuming system when those risks apply.
3. For new validation rules, cover accepted and rejected inputs. Confirm rejection occurs at the intended step. For regressions, compare with the previous implementation or a controlled bad input in isolation. Preserve the user's working state.
4. Run authorized checks. Confirm the cases actually selected, environment, exit status, skips, output, and version tested. Reuse evidence that still applies. Repeat affected checks when inputs, dependencies, or coverage change.

If no existing test fits, choose the smallest repeatable observation, such as running an example and inspecting the file it produces. When execution is unavailable, distinguish static inspection, previous results, and outstanding checks.

## Check affected documentation and user workflows

Follow the relevant rows. A change in user-visible behavior warrants looking up the existing instructions even when the diff contains no documentation.

| Change | What to verify |
| --- | --- |
| Commands, configuration, interfaces, or failures | Search for the old name, default, or error text in active instructions and examples. In a safe environment, use the documented working directory, prerequisites, and arguments. Check the success signal and relevant failure conditions. |
| Existing users must change steps, settings, or data to upgrade | Check that the change includes migration guidance covering affected versions and users, previous usage, required actions, and how to recognize success. Rehearse on a copy of a supported prior state and check existing data and behavior. A fresh install covers first use only. |
| Source material, templates, or extraction rules | Trace the authoritative source to affected help text, reference pages, tool descriptions, or translations. Regenerate or compare according to project rules. Inspect the final rendering for missing conditions or exceptions, especially in truncated summaries. |
| Pages move or disappear, or headings change | Search for old paths and anchors. Check navigation and referring pages. Verify redirects or legacy anchors where the project promises link compatibility. Start from the original entry point and confirm the intended answer is still reachable. |

## Report the limits of verification

Distinguish a reachable link, a runnable example, and behavior matching the documentation. Report what the checks covered, what remains unverified, and residual risks. A verification request alone does not authorize commits, pushes, releases, or deployment.
