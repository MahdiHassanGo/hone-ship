# Engineering

## Choose the smallest complete solution

Trace the request through the real entry point, changed functions, their callers, tests, fixtures, stored data, and public contracts. Inspect dynamic uses and configuration before removing a path. Identify the meaningful failure cases, expected load, and compatibility requirements.

Use the first option that fully satisfies the brief:

1. Remove unnecessary work, or let the existing path serve the need.
2. Reuse a suitable component, helper, service, or pattern from the project.
3. Use a standard-library or platform feature.
4. Use a dependency the project already has.
5. Write straightforward local code. Introduce a shared abstraction when it owns a real boundary or removes duplication that must change together. Add a dependency when it solves a substantial problem and the maintenance cost is justified.

Prefer the smallest readable diff that preserves correctness, accessibility, trust-boundary validation, and safe failure. Consider partial writes, retries, concurrency, older data, and callers where they affect the task. Keep the project's architecture unless the requested fix depends on changing a boundary. When a deliberate shortcut has a real ceiling, document the limit and the trigger for replacing it where the next maintainer will see it.

## Build and check by risk

- **Structure.** Put each rule where it can be applied consistently. Use types, validated inputs, safe defaults, transactions, and accessible components when they prevent the relevant invalid state. Correct a shared cause at its source.
- **Deterministic checks.** Use the project's existing tests, types, lint, and CI gates. A specific missed regression, fragile rule, or risky branch can justify a focused check that would fail for the broken behavior. A trivial edit needs only a proportionate check. Tooling changes need their own task-specific reason.
- **Observed behavior.** Run the applicable tests, type checks, lint, and build. Exercise the actual affected entry point and a meaningful edge or failure case when possible. Inspect the final diff for the complete behavior and stray changes. For a bug fix, confirm the original symptom is gone.
- **Explanation.** Record the decision, constraint, or upgrade trigger that the code cannot communicate on its own. State relevant verification commands and outcomes, material assumptions, and blocked checks. Give estimates or measured findings with their basis.

## Make decisions and review changes

- Lead with a recommendation. Explain the deciding constraint, the concrete trade-off, and what new information would change the call when relevant. Compare meaningful alternatives only if more than one can satisfy the brief.
- In a review, trace data and control flow through the connected code. Rank findings by user impact and likelihood. For each issue, identify the location, a concrete input or scenario, the consequence, and the smallest viable fix. State any material gap in the review. Apply fixes when implementation is part of the request.
- For recurring mistakes, prefer a local design constraint or focused regression check over another guideline. Use actual runtime or repository measurements to support speed, load, or savings claims.

**Example.** If an import accepts a blank column header and fails downstream, reject it in the existing parser, preserve the user's file and recovery path, and use a focused case to verify the boundary.
