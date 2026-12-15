# QA report for #1000001

Run: job 63 · 2026-12-15T06:55:51Z

6 ACs · 6 pass · 0 fail

| AC | Tests | Result | Proof | Reason |
|---|---|---|---|---|
| AC1 | `TestUpgradeAC1GoDirectiveRequires1275` | pass | `go.mod go directive 1.27.5 >= go1.27.5` |  |
| AC2 | `TestUpgradeAC2ToolchainIsAtLeast1275` | pass | `runtime go1.27.5 >= go1.27.5, no toolchain directive` |  |
| AC3 | `TestUpgradeAC3ToolchainFixesAllSixAdvisories` | pass | `runtime go1.27.5 covers fixes for 6 advisories` |  |
| AC4 | `TestUpgradeAC4CIReadsGoVersionFromGoMod` | pass | `ci.yml uses go-version-file: go.mod and no go-version pin` |  |
| AC5 | `TestUpgradeAC5CIRunsEveryTestUnfiltered` | pass | `ci/test.sh runs vet and unfiltered tests; 8 test files have no Skip calls` |  |
| AC6 | `TestUpgradeAC6NoThirdPartyModuleChanged` | pass | `only require github.com/rivo/uniseg v0.4.7; go.sum has its 2 original lines` |  |

## Repos

| Repo | Branch | Command | Exit |
|---|---|---|---|
| `mamreezaa/relay-pilot-backend` | `feature/1000001-upgrade-stdlib-to-v1275-go20267037-go20267038-go20267039-and-3-more` | `ci/test.sh` | 0 |
| `mamreezaa/relay-pilot-backend` | `feature/1000001-upgrade-stdlib-to-v1275-go20267037-go20267038-go20267039-and-3-more` | `go test -v ./...` | 0 |
| `mamreezaa/relay-pilot-backend` | `feature/1000001-upgrade-stdlib-to-v1275-go20267037-go20267038-go20267039-and-3-more` | `govulncheck -show verbose ./...` | 0 |
