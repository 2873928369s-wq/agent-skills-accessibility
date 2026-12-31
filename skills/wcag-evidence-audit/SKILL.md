---
name: wcag-evidence-audit
description: Audit a page, component or flow for WCAG 2.2 A/AA barriers with issue-level evidence instead of a single score, separating automated findings from manual checks. Use for an accessibility audit, a11y review, contrast or screen-reader complaint, or before shipping a public interface. Not a legal conformance certification.
---

# WCAG Evidence Audit

An automated score is a smoke test, not proof. A page can score 100 and still trap a keyboard user; a low score tells you nothing until each failure is tied to a real element a person cannot use.

## Inputs to pin down first
- Scope: which pages, states and flows, in which viewport and colour mode.
- Target: WCAG 2.2 AA by default; say so if the project aims elsewhere.
- Access: rendered page if available, source only if not — and label which one you actually checked.

## Procedure
1. Run automated checks first when tooling exists (Lighthouse accessibility, axe, pa11y). Keep the failing nodes, not just the score; each node localizes the component to inspect.
2. Walk the same flow manually: keyboard only, zoom to 200%, and the accessibility tree for names, roles, states, landmarks and heading order.
3. Group findings by user barrier, not by tool rule: cannot perceive it, cannot operate it, cannot understand it, or assistive tech cannot parse it.
4. For every finding record: element or screenshot anchor, WCAG criterion, who is blocked and how, severity, and the smallest fix at the source (semantic element before ARIA).
5. Re-run the identical check after fixing. A fix is verified only when the original failing node and the manual walk both pass; note regressions the fix introduced elsewhere.
6. List what was not checked: authenticated states, error states, empty states, reduced-motion, real screen readers. Unchecked is not passed.

## Rules
- Never report "WCAG compliant" from automated tools alone. Report criteria checked, evidence, and gaps.
- Prefer native HTML semantics over ARIA; an orphan ARIA role with no keyboard behaviour is a new barrier, not a fix.
- Contrast is measured on rendered colours including states (hover, focus, disabled, placeholder), not on design-token names.
- Do not recommend an overlay widget as a substitute for fixing the source.
- Severity follows task blockage: a checkout button with no accessible name outranks ten decorative-image warnings.

## Limits
- This is an engineering audit, not legal advice or an accessibility statement for regulators.
- Without a real screen reader and real users with disabilities, say the audit is partial; do not simulate their experience and call it testing.

## Output and verification
Deliver: scope and method, findings table (anchor, criterion, barrier, severity, fix), verified fixes with before/after evidence, and the unchecked list. Verify by re-running the same automated check and keyboard walk on the fixed build and confirming each closed finding stays closed in every state it appeared in.
