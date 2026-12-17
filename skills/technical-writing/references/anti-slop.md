# Anti-slop checklist and examples

Check for duplicate maintenance across documents before editing paragraphs and sentences. Treat search hits as leads. Before cutting a passage, ask which condition the reader might miss, which step they might skip, or which decision they might change.

| Signal | How to decide what to keep |
| --- | --- |
| Several pages repeat a rule | Search for a distinctive phrase and compare where each rule applies. Keep the shared rationale with the rule's definition and each local risk or exception beside its action. |
| Handwritten parameter lists or feature status tables | Compare against configuration definitions, registries, or generators. Link directly to the inventory and keep guidance on choosing among options. Preserve the original results in versioned acceptance records. |
| "In this fix," "per option two," or "after review" | Hide the chat, drafts, and pull request. Resolve each reference from the remaining material. Describe current behavior and limits. Link to a durable decision record when the reasoning still matters. |
| A walkthrough of code or test steps | Compare with the adjacent code. Keep constraints, failure modes, or reasons for unusual inputs that readers cannot infer. Delete passages that add no information. |
| "Ensures reliability" or "fast and flexible" | Look for a verifiable mechanism, applicable condition, or measurement. Narrow claims to the evidence and remove unsupported praise. |
| Blocks of bold text or repeated warnings | Identify the condition that changes the next action. Put it before that action and emphasize only the relevant clause. |

## Turn change history into an actionable constraint

Suppose a timeout ends the client's wait, the server may still execute the request, and the service supports status lookup by request ID.

- "This update improves retries to ensure reliable execution." The reader still cannot decide whether to retry.
- "The server may still be processing the request after a timeout. Check its status using the request ID before retrying to avoid duplicate execution." The reader knows the risk and the next step.

If the service lacks status lookup, describe the recovery options it actually supports, what they can confirm, and what remains unknown.
