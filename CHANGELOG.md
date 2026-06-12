# CHANGELOG

All notable changes to PidginLedgr will be documented here.
Format loosely follows [Keep a Changelog](https://keepachangelog.com/en/1.0.0/) — loosely because sometimes I forget.

---

## [0.9.4] - 2026-06-12

### Fixed
- Reconciliation drift when multi-currency entries span midnight (this was driving me insane, took 3 days, see #881)
- `ledger export` was silently swallowing decimal precision for XOF/GNF amounts — everything got truncated to 2 places. Fixed. Finally.
- Import parser choked on BOM characters in CSV files from certain West African bank exports (looking at you, Ecobank template v3)
- Session tokens not invalidating on logout properly — Fatima flagged this on May 30th and I kept pushing it, sorry
- Double-entry validation allowed orphaned debit lines if the corresponding credit was in a soft-deleted account. Bad. Very bad.

### Improved
- Exchange rate cache now refreshes every 4 hours instead of daily — rate volatility in the target markets makes daily basically useless
- CLI `--dry-run` flag now actually shows what it would write instead of just saying "ok". Genuinely embarrassed this took this long
- Error messages for malformed journal entries are now... readable. Previously it just said `ERR_PARSE`. Cool, very helpful
- Account tree rendering is 40% faster for ledgers with >2000 accounts (TODO: benchmark again once Kofi adds the sub-account feature, CR-2291)

### Known Issues
- `pidginledgr sync --remote` will occasionally hang on first run if the remote hasn't been touched in >72h. Workaround: run it twice. I know. JIRA-8827. Not my bug, it's in the upstream socket lib but nobody believes me
- PDF export for RTL account names still breaks layout — Arabic/Hebrew display names render left-to-right in the generated PDF. Blocked since March 14. Need to figure out if we swap libs or patch weasyprint ourselves
- Windows support is still "experimental" which means "works on my machine sometimes" — #441

### Notes
<!-- vraiment je sais pas pourquoi cette version a pris autant de temps -->
<!-- it's 2:17am and I'm committing this before I lose my nerve -->

The multi-currency rounding fix (the big one) changes how cents are stored internally for CFA franc-denominated entries. **Existing data is not affected** — the migration in `db/migrations/0047_xof_precision.sql` is additive only. But please back up before upgrading if you're running anything older than 0.9.1.

---

## [0.9.3] - 2026-04-29

### Fixed
- Hot reload broke the entire accounts module in dev mode (#862)
- `created_at` timestamps were being stored in local time instead of UTC — how did this survive this long
- Filtering by tag with special characters (ampersand, slash) caused 500 errors

### Improved
- Switched password hashing from bcrypt rounds=10 to rounds=12 — tiny perf cost, worth it
- Added `--config` flag to CLI so you don't have to keep setting env vars manually (Dmitri has been asking for this since forever)

---

## [0.9.2] - 2026-03-01

### Fixed
- Journal entry form validation was firing twice on submit, creating duplicate entries for some users. Absolute nightmare to debug
- API rate limit headers were off by one (returning 429 one request too early)

### Added
- Basic webhook support for entry creation/deletion — undocumented for now, use at your own risk

---

## [0.9.1] - 2026-01-18

### Fixed
- Startup crash when `PIDGIN_DB_URL` env var was unset (should fall back to SQLite, not explode)
- Report date range picker was ignoring timezone offset

---

## [0.9.0] - 2026-01-03

Initial public beta. Things mostly work. Some things definitely don't.

<!-- TODO: write proper changelog entries for pre-0.9.0 internal builds — blocked on finding the old notes -->