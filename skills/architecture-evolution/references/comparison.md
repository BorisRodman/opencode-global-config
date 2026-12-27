# Compare with a reference architecture

## Discovery

Pin both revisions, entry points, build variants and exclusions. Identify the behavior the target must preserve.
If the reference is inaccessible, mark comparisons unverified and continue the target analysis.

Trace one comparable change and one failure through both systems. For each, identify:

- Who owns the rule and its values? Which public operation exposes the result?
- Which callers know about concrete clients, queries, transport formats or another owner's private types?
- Where does composition happen? Which checks prevent a dependency from returning?

Compare the reference's stated rules with its actual imports and behavior. Flag exceptions.
Explain which differences follow from scale, deployment or domain responsibilities.
For each transferable rule, show a concrete cost or risk in the target.

### Graph evidence

Use resolved production dependencies for each supported variant where available.
Record the commands, scope and limitations. Label textual import scans as estimates.
Trace suspicious dependencies through aliases, wrappers and public signatures to the actual decision.

When using Graphify, record its version and filters. Compare equivalent views on both sides.
Separate handwritten production code from tests, fixtures and generated code.
Check the full build for dependencies hidden by those exclusions.
Use hubs and communities to choose what to inspect. Never set a target for visual similarity,
community size, package count or total edges.

## Design and planning

Before proposing slices, define the target's ownership map and permitted dependency directions.
Reuse the existing decision record. Give each rule a stable ID and a falsifiable criterion:

```text
ID | reference evidence | target baseline | required owner and contract | pass condition | verification
```

Cover every in-scope violation. Group identical cases with a reproducible inventory.
Assign each to a repair, a justified exception or an unresolved decision.
Record the approver and rationale for exceptions. Give temporary exceptions an owner and exit condition.
Pending exceptions remain open. Explain why any reference rule does not apply.

For each required rule, specify an allowed example, a forbidden example and a behavior check.
Prefer automated enforcement for stable dependency rules. Identify what still requires human review.
Map each repair and check to a delivery slice. A local repair can satisfy the entire target.

## Delivery and closeout

On resume, recover the agreed rules and recheck the current revision before selecting the next slice.
After each slice, check affected rules and behavior. Track remaining violations and newly introduced dependencies.
If an import disappeared, verify that a wrapper or shared type did not preserve the same dependency.

At closeout, repeat the full baseline procedure on the integrated revision.
Replay normal, partial or invalid input, and recovery cases. Report before and after evidence per rule.
If measurement changed, rerun both revisions with the same method.

Only report alignment when every required rule passes within its approved scope, behavior checks pass,
and all exceptions are explicitly accepted. List exceptions alongside the verdict.
If any rule fails, report the remaining gap. If evidence is missing, name the unverified criteria.
Completed tickets and passing slice checks alone cannot establish alignment.

## Example: selection and publication

A selector moved into its own package but still accepts a collector's inventory and a database client's result.
The reference keeps selection independent of I/O. A query format change should affect only the adapter.

- **Rule S1:** Selection accepts domain values. Its production dependency closure excludes collection and database clients.
- **Proof:** Allow the adapter to construct domain values. Reject a selector importing the client through a helper.
- **Behavior:** Preserve a complete selection. Reject a missing decision without publishing a partial result.
  After corrected input, verify the expected publication.

If the move leaves the client reachable, S1 still fails even when all behavior checks pass.
