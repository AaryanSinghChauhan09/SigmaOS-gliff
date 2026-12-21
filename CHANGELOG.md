# Changelog

## Unreleased

### Added

- Add CONTRIBUTING.md (2026-12-02, `2563bcb`)
- Add SECURITY.md (2026-12-02, `3a93a8d`)
- Add docs directory (2026-12-02, `a8a538e`)
- Add CHANGELOG.md (2026-12-02, `4c38203`)
- Add Wiki documentation link to README (2026-11-24, `da51bf8`)
- Add AGENTS.md and COMPONENT.tomL for SigmaOS standards (2026-11-23, `9cda7f4`)

### Fixed

- normalize version to 0.1.0 (rolling release) (2026-11-27, `ef92d56`)

### Changed

- Normalize license to GPL-3.0-or-later (2026-12-02, `799ed18`)
- tools-sigmaos v2.1: dual manifest dep parsing + check command (2026-11-24, `6524f56`)
- Upgrade tools-sigmaos.sh to v2 with interconnect commands (2026-11-24, `faa901f`)
- SigmaOS fork branding (2026-11-23, `1e79fe2`)
- Respect StrictHostKeyChecking set in ssh config (2026-11-04, `4177c0b`)
- Accept unknown ssh host keys on first connect (2026-11-04, `de0236d`)
- Clarify the keep-awake teardown ordering guarantee (2026-10-24, `65b6c4c`)
- Retry unusable hinted encode profiles and test fallback selection (2026-10-24, `ac5a444`)
- Correct Haswell driver documentation and note adaptation coverage (2026-10-24, `b7189b4`)
- Validate sampled plane modifiers and expose import fallback failures (2026-10-24, `f75755e`)
- Cancel keep-awake requests during output teardown (2026-10-24, `3b6a564`)
- Retry the Vulkan Video encode profile without usage hints (2026-10-22, `d6c1070`)
- Keep the create error when a delayed headless output never appears (2026-10-23, `8a194d0`)
- Attach reconnect status documentation to the correct helper (2026-10-22, `bfacef6`)
- Retain the latest incompatibility error on manual reconnect (2026-10-22, `6f6cc9c`)
