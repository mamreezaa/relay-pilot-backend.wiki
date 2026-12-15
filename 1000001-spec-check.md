# Spec validation for #1000001

Round 1 · run: job 62 · 2026-12-15T06:54:36Z

Findings: 1 Minor

Met: 10 of 10 requirements and acceptance criteria

| Requirement | Result | Where | Evidence |
|---|---|---|---|
| R1 | met | `relay-pilot-backend/go.mod:3` | `The go directive is raised from 1.27 to 1.27.5, so the module is built with the 1.27.5 standard library; Go 1.27.4 is refused.` |
| R2 | met | `relay-pilot-backend/go.mod:3` | `Requiring Go 1.27.5 clears all six advisories: the Go vulnerability database lists 1.27.5 as the 1.27 fix for each, and govulncheck on this head finds none.` |
| R3 | met | `relay-pilot-backend/.github/workflows/ci.yml:15` | `The unchanged workflow passes go-version-file: go.mod to actions/setup-go and then runs ci/test.sh, so CI builds and tests with 1.27.5.` |
| R4 | met | `relay-pilot-backend/go.mod:5` | `The module is above Go 1.22, uniseg v0.4.7 is still the only requirement, and ci/test.sh passed in the upgrade PR's CI run.` |
| AC1 | met | `relay-pilot-backend/go.mod:3` | `Line 3 is go 1.27.5; with Go 1.27.4 and GOTOOLCHAIN=local the go command stops with 'go.mod requires go >= 1.27.5' (seen with go list ./...).` |
| AC2 | met | `relay-pilot-backend/go.mod:3` | `The go 1.27.5 line, with no toolchain line, makes an installed Go 1.27.4 switch; go version in the repo root prints go1.27.5.` |
| AC3 | met | `relay-pilot-backend/go.mod:3` | `govulncheck v1.11.0 -show verbose ./... on this head with Go 1.27.5 and the 2026-12-11 database reports no vulnerabilities and none of the six IDs.` |
| AC4 | met | `relay-pilot-backend/.github/workflows/ci.yml:15` | `go-version-file: go.mod is unchanged, and the setup-go step log of PR #4 (run 49482550799) shows GOVERSION go1.27.5.` |
| AC5 | met | `relay-pilot-backend/ci/test.sh:7` | `ci/test.sh passed on Go 1.27.5 in PR #4's CI run, routes_test.go logged 'go 1.27, requires [github.com/rivo/uniseg]', and no existing test file is changed or skipped.` |
| AC6 | met | `relay-pilot-backend/go.mod:5` | `The single line require github.com/rivo/uniseg v0.4.7 is unchanged, and go.sum is not in the delivery's diff.` |

| Severity | Source | Where | Requirement | Finding |
|---|---|---|---|---|
| Minor | `spec validation` | `relay-pilot-backend/upgrade_test.go:1` |  | `The delivery adds a 171-line test file, while the spec expects only go.mod to need editing and its smoke checklist says the PR diff shows only the Go version change; that checklist item cannot be ticked as written.` |
