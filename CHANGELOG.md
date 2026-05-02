# CHANGELOG

All notable changes to PidginLedgr are noted here. I try to keep this updated but no promises.

---

## [2.4.1] - 2026-04-18

- Hotfix for settlement invoice generation silently skipping CDR batches with non-standard TAP03 encoding — this was causing underbilling against certain tier-2 partners and honestly I'm not sure how long it's been happening (#1337)
- Fixed date range boundary issue in the reconciliation engine where traffic totals for the last day of a billing cycle were being dropped on month-end runs
- Minor fixes

---

## [2.4.0] - 2026-03-03

- Overhauled the dispute tracking workflow so finance teams can attach supporting CDR exports directly to an open dispute record instead of emailing them around separately (#892)
- Added configurable tolerance thresholds per-agreement for volume variance — previously this was a global setting which was annoying if you had partners with wildly different traffic profiles
- Interoperability improvements for partners still sending NRTRDE files in older formats; the parser was choking on certain optional fields and just giving up (#1201)
- Performance improvements

---

## [2.3.2] - 2025-11-14

- Patched an edge case in the IOT (inter-operator tariff) rate lookup that was applying the wrong rate tier when a roaming agreement had been amended mid-month (#441)
- The settlement dashboard now correctly reflects disputed amounts as pending rather than confirmed — this was a display bug but a bad one given the context
- Dependency updates, nothing interesting

---

## [2.3.0] - 2025-09-29

- Initial release of the bilateral agreement version control feature — you can now track amendments and compare terms across agreement revisions without keeping seventeen copies of a PDF
- Rewrote most of the invoice templating layer because the old one was held together with string literals and spite; output should be identical but the code is much less embarrassing (#388)
- Added export support for GSMA standard settlement statement formats so counterparties who insist on receiving things a specific way stop complaining