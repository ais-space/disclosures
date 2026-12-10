# Pending & Active Disclosures (Numbered Anonymized Board)

Reports sent under coordinated vulnerability disclosure (embargo running) and active evaluations.

## Strict Pre-Embargo Anonymization Rule

Because the mere fact that an unpatched vulnerability exists in a specific repository can tip off attackers before a fix is released, **we never publish the name of an affected project while an embargo is active**.

Every engagement is assigned a sequential identifier (**`Case #NNN`**) and listed only by its general technology domain, report submission date, and embargo window.

When an embargo period concludes, each numbered entry resolves to one of two permanent states:

1. **Public Disclosure (after vendor fix or embargo completion):**
   > *"Case #NNN is project `<Project Name>`; vulnerability `<Summary>` was identified and fixed — full technical report and vendor patch: `disclosures/published/<project>/`."*
2. **Permanent Confidentiality (at maintainer's request):**
   > *"Case #NNN — Despite the expiration of the embargo period, at the maintainer's request we do not disclose the project name or technical details, respecting their right to confidentiality."*

---

## Lifecycle

Every numbered case moves through these statuses in order:

1. `preparation` — target repository scoped (public code, commit history, license check); evaluation queued.
2. `in work` — independent evaluation and execution-based verification in progress.
3. `embargo since DATE` — execution-verified findings reported privately to the maintainer; project identity and all technical details remain strictly confidential until remediation and embargo resolution.
4. `resolved (published)` or `resolved (private by maintainer request)` — final state recorded upon embargo completion.

---

## Live Board

**Case #001 — Rust / WebAssembly Plug-in Runtime SDK**
- **Status:** `embargo since 2026-10-16`
- **Reports sent:** 2026-10-16
- **Embargo window:** 2026-10-16 → guidance end 2027-01-14 (90 days, aligned with maintainer release cycle)
- **Verification:** Execution-verified findings acknowledged by maintainer; patch scheduled for upcoming release.

**Case #002 — Rust / WebAssembly Host Library**
- **Status:** `published 2026-12-10` — Case #002 is project `anlumo/webxtism`; vulnerabilities (guest-triggered host aborts, missing-limits hang) were identified and fixed — full technical report and vendor patch: `disclosures/published/webxtism-robustness.md`.
- **Reports sent:** 2026-10-22 (3 execution-verified findings with reproducible PoC harness)
- **Embargo window:** 2026-10-22 → lifted by the maintainer (may be published at any time)
- **Verification:** Reproducible local execution traces delivered privately to maintainer; patch re-verified by execution (pins `195c1a6`, `b456fb8`).

**Case #003 — Solidity Smart-Contract Library**
- **Status:** `in work`
- **Reports sent:** — (evaluation in progress)
- **Embargo window:** —
- **Verification:** Local fork execution and invariant verification.
