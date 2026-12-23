# Automated maintenance status

Observed: 2026-12-23T23:30:28+00:00. Updated by repository events and the scheduled status workflow.

Published release: [v4.46.65](https://github.com/Perseusxrltd/mnemion/releases/tag/v4.46.65). [Release evidence](RELEASE_STATUS.md) · [Full requirements](PRODUCT_REQUIREMENTS.md).

This inventory reports GitHub state; issue closure does not prove that an entire product requirement is complete. Build observations cover the latest 100 runs, retaining the latest relevant run per workflow and branch. Active builds report job progress and failures from the same observation; completed failures are inspected once per changed attempt. This automation never retries a build or publishes a release.

## Open issues (8)

| Issue | Report | Last activity |
| --- | --- | --- |
| [#44](https://github.com/Perseusxrltd/mnemion/issues/44) | Integration acceptance: verify the separate Grok Bot cloud client end to end | 2026-10-20T11:20:12Z |
| [#47](https://github.com/Perseusxrltd/mnemion/issues/47) | Field report \(4\.46\.40\): multi-agent usage audit — slow/hanging search, suspended connector scope, noisy activity log, unusable vault over MCP, and features left unused | 2026-12-16T13:33:58Z |
| [#48](https://github.com/Perseusxrltd/mnemion/issues/48) | Mnemion as the single system: full replacement of LEDGER/DISPATCH/files, plus vault compatibility | 2026-10-28T09:04:09Z |
| [#49](https://github.com/Perseusxrltd/mnemion/issues/49) | macOS Studio dies at launch: ad-hoc signature rejects Electron Framework | 2026-10-29T15:12:33Z |
| [#50](https://github.com/Perseusxrltd/mnemion/issues/50) | macOS asks for the login keychain password on every Studio secret | 2026-10-29T15:24:22Z |
| [#51](https://github.com/Perseusxrltd/mnemion/issues/51) | Feature: cross-device agent memory continuity and reviewed configuration bundles | 2026-10-29T15:46:04Z |
| [#52](https://github.com/Perseusxrltd/mnemion/issues/52) | Field report: self-hosted MCP endpoint returns reverse-proxy 502 on every route \(no health/version reachable\) | 2026-11-13T13:14:37Z |
| [#53](https://github.com/Perseusxrltd/mnemion/issues/53) | Field report \(4\.46\.52\): 7-day outage from a stale watchdog repair intent; off-site backups blocked by fixed size limit | 2026-11-13T13:14:32Z |

## Relevant builds

| Workflow | Branch | State | Evidence |
| --- | --- | --- | --- |
| ci\.yml | codex/mnemion-review-20261214 | failure | [Run 49396842386](https://github.com/Perseusxrltd/mnemion/actions/runs/49396842386) |
| database-cache\.yml | main | failure | [Run 51320887053](https://github.com/Perseusxrltd/mnemion/actions/runs/51320887053) |
| website-release\.yml | main | success | [Run 51463786475](https://github.com/Perseusxrltd/mnemion/actions/runs/51463786475) |

## Unsuccessful jobs

- [Run 49396842386](https://github.com/Perseusxrltd/mnemion/actions/runs/49396842386): supervision \(macos-26\) (cancelled). No unsuccessful step was reported. No runner was assigned and no steps were reported.
- [Run 51320887053](https://github.com/Perseusxrltd/mnemion/actions/runs/51320887053): database / Database / macos / arm64 (cancelled). No unsuccessful step was reported. No runner was assigned and no steps were reported.
- [Run 51320887053](https://github.com/Perseusxrltd/mnemion/actions/runs/51320887053): database / Database / macos / x64 (cancelled). No unsuccessful step was reported. No runner was assigned and no steps were reported.
