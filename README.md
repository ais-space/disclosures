# Disclosures — Execution-Verified Security Findings

Independent security findings identified in open-source software and reported privately to maintainers under coordinated vulnerability disclosure (CVD).

Found with **Sir Revizor** — our closed code-security analysis and execution-verification system (not to be confused with the archived open-source runtime tracer *AIS Revizor*).

## Structure & Anonymization Policy

- **[`disclosures/pending.md`](disclosures/pending.md)** — active evaluations and reports currently under embargo.
  - **Strict pre-embargo privacy:** While an embargo is active, **not even the project name is disclosed publicly**. Cases are tracked sequentially (`Case #001`, `Case #002`, ...) by technology domain, report date, and embargo window so that no unpatched repository is exposed to third-party hunters.
  - **Post-embargo resolution:** Once the embargo concludes, a numbered case is either unveiled with a link to the vendor patch (`"Case #NNN is Project X..."`) under `disclosures/published/`, or permanently closed with the notice: *"Despite expiration of the embargo period, at the maintainer's request we do not disclose the project name or technical details, respecting their right to confidentiality."*
- **[`disclosures/published/`](disclosures/published/)** — full technical reports and public upstream links:
  - **[`wasm-bindgen` CLI (#5459, #5460, PR #5461)](disclosures/published/wasm-bindgen-robustness.md)** — two execution-verified robustness defects (non-security panics on malformed WASM input, reported publicly with minimal 11-byte WASM reproducers).
  - **[`webxtism` host runtime (3 findings, fixed)](disclosures/published/webxtism-robustness.md)** — guest-triggered host panics and missing-limits hang, all fixed by the maintainer and re-verified by execution (embargo lifted).

## Policy

See **[SECURITY.md](SECURITY.md)** for our full Coordinated Vulnerability Disclosure policy (local-only verification, 90-day default embargo or alignment with maintainer CVD rules, and immediate unconditional disclosure for critical/funds-at-risk defects).

## Continuous Code Security Monitoring

For development teams seeking ongoing protection on every commit and pull request across their entire language stack (under mutual NDA, with zero public disclosure):

- **Service & Sample Reports:** **[https://ais-platform.dev/monitoring/](https://ais-platform.dev/monitoring/)** ([SIL Layer for AI Agents](https://ais-platform.dev/monitoring/sil/))

## Contact

- **Vladimir Sitnikov** — `founder@ais-platform.dev`
- **Telegram:** [@Pastalog](https://t.me/Pastalog)
- **LinkedIn:** [Vladimir Sitnikov](https://www.linkedin.com/in/vladimir-sitnikov-3a61433b5)
- **Website:** [https://ais-platform.dev](https://ais-platform.dev)

## License

Published report texts: [CC-BY-4.0](LICENSE).
