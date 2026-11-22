# Security & Coordinated Disclosure Policy

## Coordinated Vulnerability Disclosure (CVD)

This repository tracks independent security findings identified in open-source software using **Sir Revizor** (our closed execution-verified code analysis system) and reported privately to project maintainers.

We follow a strict **90-day coordinated disclosure policy** by default (or align with the maintainer's own published CVD timeline when stricter):

1. **Local-Only Verification:** All research and Proof-of-Concept (PoC) verification is performed strictly against local clones, local forks, or isolated test harnesses. We never interact with production deployments or live user funds.
2. **Private Reporting:** Findings are reported privately to the project's official security contact (`SECURITY.md`, `security.txt`, or official advisory channel). Every report includes the affected commit and file/line, root-cause explanation, reproducible execution test/trace, and a suggested fix.
3. **Immediate Free Disclosure for Critical / Funds-at-Risk Issues:** Any critical or high-severity defect putting live funds or production infrastructure at immediate risk is disclosed to the maintainer immediately and free of charge, with zero commercial conditions attached.

## Strict Pre-Embargo Anonymization (`Case #NNN`)

To prevent tipping off third parties while a vulnerability remains unpatched, **we do not publish the project name, repository URL, file names, or mechanism hints while an embargo is active**:

- **During the embargo (`disclosures/pending.md`):** Each case is recorded solely under a sequential number (`Case #001`, `Case #002`, ...) with its technology domain (e.g., *Rust / WebAssembly Runtime*), submission date, and embargo window.
- **After the embargo concludes:**
  - **Public resolution:** `"Case #NNN is project <Name>; defect <Summary> was identified and patched"` — accompanied by the full report under `disclosures/published/<project>/` and a link to the vendor fix or advisory; **or**
  - **Confidential resolution at maintainer's request:** `"Case #NNN — Despite expiration of the embargo period, at the maintainer's request we do not disclose the project name or technical details, respecting their right to confidentiality."`

*(Note: For commercial subscribers of [Sir Revizor Continuous Code Security Monitoring](https://ais-platform.dev/monitoring/), all findings are covered by mutual confidentiality and are never disclosed publicly).*

## Contact

- **Vladimir Sitnikov** — `founder@ais-platform.dev`
- **Website:** [https://ais-platform.dev](https://ais-platform.dev) ([SIL Layer](https://ais-platform.dev/sil/))
- **Telegram:** [@Pastalog](https://t.me/Pastalog)
- **LinkedIn:** [Vladimir Sitnikov](https://www.linkedin.com/in/vladimir-sitnikov-3a61433b5)
