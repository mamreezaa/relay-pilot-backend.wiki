# QA report for #1000002

Run: job 71 · 2026-12-15T07:29:31Z

2 ACs · 2 pass · 0 fail

| AC | Tests | Result | Proof | Reason |
|---|---|---|---|---|
| AC1 | `TestBuildAC1ServerBuildsWithGo1275` | pass | `server built with go1.27.5 >= go1.27.5` |  |
| AC2 | `TestBuildAC2ServerHasFixesForAllSixAdvisories` | pass | `server built with go1.27.5 covers fixes for 6 advisories` |  |

## Repos

| Repo | Branch | Command | Exit |
|---|---|---|---|
| `mamreezaa/relay-pilot-backend` | `feature/1000002-upgrade-stdlib-to-v1275-go20267037-go20267038-go20267039-and-3-more` | `ci/test.sh` | 0 |
| `mamreezaa/relay-pilot-backend` | `feature/1000002-upgrade-stdlib-to-v1275-go20267037-go20267038-go20267039-and-3-more` | `go test -count=1 -v ./...` | 0 |
| `mamreezaa/relay-pilot-backend` | `feature/1000002-upgrade-stdlib-to-v1275-go20267037-go20267038-go20267039-and-3-more` | `govulncheck -show verbose ./...` | 0 |
