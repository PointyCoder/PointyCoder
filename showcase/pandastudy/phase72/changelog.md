# PandaStudy — Phase 7.2 public beta (December 30, 2026)

- Phase 6.4 introduced optional Google Drive sync for a student's own data, automatic synchronization when connected, and offline recovery.
- Phase 6.5 made the planner available from a public URL without an invite code. A Google connection is optional; local-only study remains available.
- Phase 7 introduced opt-in, earn-only Panda Coins, a compact balance, brief reward feedback and unlockable outfits.
- Phase 7.2 adds companion switching (Sprout and Pip), independently saved outfits, live preview reactions, and polish to wardrobe and garden motion. Routine Drive status belongs in Settings; actionable errors remain visible.

## Verification

The release was deployed and verified on Cloudflare with anonymous root access, 16 matched live resources and six denied administrative/private routes. Local checks covered layout, opt-in/out, outfit persistence, reduced motion, backward-compatible backups and a simulated cross-device sync migration. Prior release backups were retained. The recorded demo was made from the archived deployed public build in an isolated fictional profile (no Google sign-in or real student data). It demonstrates UI features, not a live cloud-sync transaction.

AI tutoring is disabled; physical-device and native notification coverage is not exhaustive. This repository is a portfolio showcase, not a source-code release.

[Open PandaStudy](https://pandastudy-beta.pointysergent.workers.dev/)
