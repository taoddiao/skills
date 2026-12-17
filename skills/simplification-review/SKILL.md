---
name: simplification-review
description: Review interfaces, configuration, state, dependencies, and tests for unnecessary complexity. Use when evaluating suspected dead features, identifying a single source of truth (SSOT), weighing removal costs, or deciding whether to add, merge, or delete documentation.
---

# Identify maintenance work that can go away

Establish which behavior and support commitments must survive. For an investigation, report candidates and evidence only. When implementing a requested simplification, stay within scope and verify the behavior that must remain.

## Find the single source of truth (SSOT)

Start with a real change. Investigate when a fact requires manual edits in several places or when two copies can be written independently without a clear conflict policy.

1. Identify who writes and reads each value and when it takes effect. If the values diverge, which one determines the result? Preserve separate responsibilities where differences are legitimate. For example, changing a test configuration should leave a snapshot from an acceptance run intact.
2. If the values must agree, consider keeping one definition and having consumers read it directly, compute it on demand, or generate it at build time. Weigh the synchronization work removed against new dependencies, read costs, and failure risks.
3. If a cache or copy must remain, identify when it may be stale, how it refreshes, and which version readers use after a conflict or failed refresh. Reuse existing checks where possible and state which discrepancies they can detect.

To verify consolidation, change the source in isolation. Confirm that consumers see the update when expected and independent snapshots keep their original values. Retain independent tests that can catch errors in the source itself. Deriving expected results from the logic under test can hide those errors.

## Evaluate documentation additions, mergers, and deletions

- Before adding a page, identify the readers and tasks existing pages serve. If a small update or direct link would suffice, spell out the extra synchronization a new page would require.
- Compare how readers find the same answer before and after a proposed merger. Try the original entry points and common search terms. Count navigation steps, check how much unrelated material readers must scan, and verify they encounter prerequisites before acting. If a merger would hide a risk, maintain the full rule in one place and keep a short warning and link at the decision point.
- Before deleting material, identify unique conditions, decision rationale, and independent evidence. If a newer decision covers only some cases, name the cases where the earlier rule still applies. Keep the reason for rejecting a tempting alternative and the conditions for reconsidering it. Follow the project's retention rules for historical acceptance records.

For example, a configuration reference and a troubleshooting guide may both discuss timeouts. The reference can generate the default from the configuration definition. The guide still needs to explain how to tell whether a request ran before retrying it.

## Challenge each candidate

- Trace definitions to actual use. For code and configuration, check merging, registration, generated code, external callers, persisted reads, and compatibility paths. For documents, check navigation, inbound links, generators, and known external links. Zero static references cannot establish that removal is safe. Tests can show a past commitment while leaving current production use unknown.
- Ask whether two states or fields could lead a consumer to different decisions. Check observation timing, resource ownership, permissions, failure behavior, and historical compatibility.
- Account for the work that disappears, including synchronization, configuration entry points, dependencies, cleanup, and documentation copies. Include any work shifted to a shared library or callers in the cost.
- Make the strongest case for keeping the candidate and seek a use case that would disprove the recommendation. Distinguish behavior-preserving cleanup, deliberate loss of functionality, and speculation. Keep checks that detect independent failures.

For actionable candidates, report the source, consumers, removable parts, remaining obligations, impact, and verification method. Say when there is no net benefit.
