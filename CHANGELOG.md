# Changelog

All notable changes to this project will be documented in this file.

Please choose versions by [Semantic Versioning](http://semver.org/).

* MAJOR version when you make incompatible API changes,
* MINOR version when you add functionality in a backwards-compatible manner, and
* PATCH version when you make backwards-compatible bug fixes.

## Unreleased

- chore: update github.com/bborbe/errors to v1.7.5, github.com/onsi/ginkgo/v2 to v2.41.1, github.com/onsi/gomega to v1.47.7

## v1.2.4

- chore: update go module dependencies

## v1.2.3

- chore: update Go to 1.27.5 and github.com/bborbe/errors to v1.7.2, github.com/onsi/ginkgo/v2 to v2.35.0

## v1.2.2

- chore: update github.com/bborbe/errors to v1.7.1

## v1.2.1

- chore: remove 9 stale vulnerability ignore IDs

## v1.2.0

- feat: add a `check-task-link` gate that fails a PR whose body carries no `Task: <task_identifier>` line, and install a pinned, checksum-verified Trivy release so `test` stops failing on the retired keyring helper

## v1.1.8

- chore: update Go to 1.27.4

## v1.1.7

- chore: update github.com/bborbe/errors to v1.6.6, github.com/onsi/ginkgo/v2 to v2.33.1, github.com/onsi/gomega to v1.44.0

## v1.1.6

- chore: bump golang.org/x/net to v0.62.0 (CVE-2026-97045)

## v1.1.5

- chore: update Go to 1.27.3 and github.com/bborbe/errors to v1.6.3

## v1.1.4

- fix: bump `osv-scanner` to v2.6.0 and `golang.org/x/net` to v0.60.0 so the Linux vulnerability gates stop failing. v2.3.1 pins `golang.org/x/tools` v0.38.0, whose SSA builder aborts with `unexpected expr: *ast.KeyValueExpr` on the promoted-field composite-literal key Go 1.27 permits in the Linux stdlib, so a repo on the old pin passes locally on darwin and fails only in Linux CI. `x/net` v0.58.0 carries `GO-2026-6603/6610/6611/6612/6617`, which fail both `vulncheck` and `trivy`.

## v1.1.3

- chore: update Go to 1.27.2 and github.com/bborbe/errors to v1.6.1

## v1.1.2

- chore: update Go to 1.27.1

## v1.1.1

- chore: update github.com/bborbe/errors to v1.6.0

## v1.1.0

- feat: opt into `autoMerge.trivial` for mechanically-trivial update PRs

## v1.0.8

- chore: update Go to 1.27.0 and github.com/bborbe/errors to v1.5.21, github.com/onsi/ginkgo/v2 to v2.32.1

## v1.0.7

- chore: Bump golangci-lint to v2.13.1 (fixes staticcheck buildir panic on Go 1.27)
- chore: Bump errcheck to v1.20.0 (fixes `package "context" without types` on Go 1.27)
- chore: Run `gofmt -w` last in the `format` target so golines' wrapping is normalized before the gofmt lint check

## v1.0.6

- chore: Bump go toolchain to 1.26.6
- fix: Bump golang.org/x/mod to v0.40.0 (CVE-2026-56864, CVE-2026-56865)
- chore: Bump golang.org/x/net to v0.58.0, golang.org/x/sys to v0.47.0, golang.org/x/text to v0.41.0, golang.org/x/tools to v0.49.0
## v1.0.5

- Update Go to 1.26.6 and update dependencies

## v1.0.4

- fix: Decrypt returns an error instead of panicking when the value is shorter than the GCM nonce
- add regression specs for short and empty Decrypt input
- docs: add License section to README

## v1.0.3

- Bump `golang.org/x/text` to v0.39.0 (CVE-2026-56852)

## v1.0.2

- Bump go toolchain to 1.26.5
- Bump github.com/bborbe/errors to v1.5.16

## v1.0.1

- Update ginkgo to v2.32.0 and gomega to v1.42.1
- Bump indirect golang.org/x dependencies
- Clean up import formatting in test files and mocks

## v1.0.0

- Initial Version
