# Changelog

[![SemVer 2.0.0][📌semver-img]][📌semver] [![Keep-A-Changelog 1.0.0][📗keep-changelog-img]][📗keep-changelog]

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog][📗keep-changelog],
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html),
and [yes][📌major-versions-not-sacred], platform and engine support are part of the [public API][📌semver-breaking].
Please file a bug if you notice a violation of semantic versioning.

[📌semver]: https://semver.org/spec/v2.0.0.html
[📌semver-img]: https://img.shields.io/badge/semver-2.0.0-FFDD67.svg?style=flat
[📌semver-breaking]: https://github.com/semver/semver/issues/716#issuecomment-869336139
[📌major-versions-not-sacred]: https://tom.preston-werner.com/2022/05/23/major-version-numbers-are-not-sacred.html
[📗keep-changelog]: https://keepachangelog.com/en/1.0.0/
[📗keep-changelog-img]: https://img.shields.io/badge/keep--a--changelog-1.0.0-FFDD67.svg?style=flat

## [Unreleased]

### Added

### Changed

### Deprecated

### Removed

### Fixed

### Security

## [3.0.24] - 2026-12-24

- TAG: [v3.0.24][3.0.24t]
- COVERAGE: 99.67% -- 303/304 lines in 13 files
- BRANCH COVERAGE: 91.11% -- 82/90 branches in 13 files
- 20.99% documented

### Added

- kettle-jem-template-20261214-001 - Templating now adds new template defaults to `patterns` and `license_eye.dependency_licenses` in `.structuredmerge/kettle-jem.yml`, keeps project-added items, and drops only items the template itself removed (tracked under `config_defaults` in `.structuredmerge/kettle-jem.lock`). Empty `.github/FUNDING.yml` platform values (`open_collective`, `ko_fi`, `liberapay`, `buy_me_a_coffee`) are filled from configured funding values; existing values are never overwritten.

### Changed

- [kc] kettle-jem/template: updated 17 project files since the last release:
  - code and tests (1)
  - configuration (2)
  - dependencies (11)
  - other (2)
  - workflows (1)

- kettle-jem-template-20261215-001 - Default CI platforms to Linux for projects without a platform selection; macOS and Windows can be enabled in kettle-jem configuration.
- kettle-jem-template-20261216-002 - Duel performance regression guards are now enabled by default for `full`-profile gems (opt out with `workflows.duel: false`), seeding a starter `duel/boot_duel.rb` (`duel_process` using `code:` for Duel 0.4.0+) when no `duel/**/*_duel.rb` benchmarks exist yet; existing projects with custom `duel_process` benchmarks should rename `ruby:` to `code:` for Duel 0.4.0.

### Fixed

- kettle-jem-template-20261216-001 - `README.md` templating removes a stale duplicate `## 🦷 FLOSS Funding` section (with its dangling `OPENCOLLECTIVE-ORGANIZATIONS:END` marker and duplicate `[kettle-readme-backers]` reference) left by kettle-jem 8.0.0, and separates headings glued to a closing HTML tag so they are recognized.
- kettle-jem-template-20261217-001 - Copyright notices (`LICENSE.md` and related files) collapse author name aliases from kettle-jem's packaged defaults even when this project's `.structuredmerge/kettle-jem.yml` predates them, removing duplicate holder lines for the same person.
- kettle-jem-template-20261222-001 - `.gitignore` now ignores `Gemfile.local.lock` unanchored at any depth so local-path Bundler lockfiles in standalone gems and monorepo subgems are not accidentally committed.
- kettle-jem-template-20261223-001 - Ignore Combustion internal application test logs.

## [3.0.23] - 2026-12-15

- TAG: [v3.0.23][3.0.23t]
- COVERAGE: 99.67% -- 303/304 lines in 13 files
- BRANCH COVERAGE: 91.11% -- 82/90 branches in 13 files
- 20.99% documented

### Changed

- [kc] kettle-jem/template: updated 14 project files since the last release:
  - code and tests (1)
  - dependencies (7)
  - documentation (2)
  - other (4)

- kettle-jem-template-20261212-003 - Update the generated Discord notifier workflow to pin sarisia/actions-status-discord v1.17.0.

### Fixed

- kettle-jem-template-20261212-004 - Refresh the appraisal-root lockfile after templating changes direct sibling wiring so release tooling can find the locked nomono bootstrap gem.

- kettle-jem-template-20261212-005 - Generated `Appraisal.root.gemfile` now declares `gem "nomono"` outside the env-gated direct-sibling block (guarded by `!respond_to?(:generator_only)` and skipped below Ruby 3.2, nomono's own floor), so Bundler keeps nomono registry-locked in `Appraisal.root.gemfile.lock` across rewrites in every env while old-Ruby compatibility lanes can still bundle; previously the first plain-env `bundle` run dropped it and release bootstrap isolation failed with `Cannot isolate Gemfile bootstrap "nomono"`.

- kettle-jem-template-20261212-006 - Generated `Appraisal.root.gemfile` loads `gemfiles/modular/templating.gemfile` under plain Bundler (`bundle check`/`install`/`update`) when `K_JEM_TEMPLATING=true` or `STRUCTUREDMERGE_DEV` is set, not only inside `generator_only`, so unreleased StructuredMerge siblings resolve outside Appraisal generation.

- kettle-jem-template-20261213-001 - `.gitignore` no longer ignores the main `Gemfile.lock`: templating removes legacy `Gemfile.lock`, `/Gemfile.lock`, and `**/Gemfile.lock` rules, because the lockfile must be committed.

- kettle-jem-template-20261213-002 - Direct-sibling Gemfile wiring now covers sibling gems checked out in a directory with a different name (for example the `ruby-openid` gem in `ruby-openid2/`), passing nomono a `subdirs:` map, so the family `*_DEV` variable resolves them locally.

## [3.0.22] - 2026-12-12

- TAG: [v3.0.22][3.0.22t]
- COVERAGE: 99.67% -- 303/304 lines in 13 files
- BRANCH COVERAGE: 91.11% -- 82/90 branches in 13 files
- 20.99% documented

### Added

- kettle-jem-template-20261206-002 - New optional `templates.include` / `templates.exclude` config keys layer durable per-project deviations over the template profile's default entries; both are re-applied on every templating run. Typical use: monorepos that lint at the root can exclude member RuboCop configs (`exclude: [.rubocop, .rubocop.yml, .rubocop_rspec.yml]`) without the profile sync restoring them.

### Changed

- [kc] kettle-jem/template: updated 34 project files since the last release:
  - code and tests (1)
  - dependencies (26)
  - documentation (2)
  - other (2)
  - workflows (3)

- kettle-jem-template-20261206-001 - The modular templating Gemfile now admits `tree_sitter_language_pack` 2.x
  (default requirements `"< 3", ">= 1.16.2"`, was `"~> 1.16", ">= 1.16.2"`), so bundles resolve the TSLP 2.0 alef-generated native binding; TSLP 2.0 requires Ruby >= 3.3, so older Rubies keep resolving 1.x.
- kettle-jem-template-20261207-001 - Documented the changelog and release policy in `AGENTS.md`: user-facing changes require an `## [Unreleased]` entry in `CHANGELOG.md` in the same PR (added via `bundle exec kettle-changelog --add-unreleased-entry`, the only approved method), purely internal changes need no entry, and no release should be proposed or cut when `## [Unreleased]` is empty.
- kettle-jem-template-20261210-003 - Gated `.github/workflows/platforms.yml` pull requests (macOS and Windows) on branch names (`platforms/*`, `macos/*`, `windows/*`, `feature/release*`) or `Release ` PR titles — matching JRuby and TruffleRuby workflows — and documented the branch conventions in `CONTRIBUTING.md`.

### Fixed

- kettle-jem-template-20261207-002 - Direct-sibling dependency blocks in generated `Gemfile`s indent the nomono bootstrap consistently with the enclosing `if` block; previously only its first line inherited indentation and the rest rendered flush-left, producing `Layout/IndentationConsistency` and `Layout/CommentIndentation` findings.

- kettle-jem-template-20261207-003 - Generated `gemfiles/modular/templating.gemfile` aligns the TSLP requirement branch with the project layout style (indented bodies, aligned `else`/`end`, no space inside hash braces).

- kettle-jem-template-20261207-004 - Generated `gemfiles/modular/style_local.gemfile` no longer ends its `local_gem_requirements` hash with a trailing comma (`Style/TrailingCommaInHashLiteral`).

- kettle-jem-template-20261207-005 - Generated `.simplecov` uses `SimpleCov::Configuration.method_defined?(:cover)`, satisfying RuboCop's `Style/ModuleMemberExistenceCheck`.

- kettle-jem-template-20261209-001 - Materialized every Ruby-series bucket and transitive modular gemfile referenced by static modular loaders (`gemfiles/modular/x_std_libs.gemfile`, `gemfiles/modular/rspec.gemfile`, `gemfiles/modular/runtime_heads.gemfile`, etc.), preventing Dependabot `dependency_file_not_found` errors on static `eval_gemfile` scans.

- kettle-jem-template-20261210-001 - Updated `.github/workflows/perf.yml` to pass HEAD's exact version-file Ruby (`steps.baseline.outputs.head_ruby`) to `setup-ruby-flash`, preventing Duel `c.ruby = :version_file` mismatches from floating minor caches or `mise.toml` task lines.

- kettle-jem-template-20261210-002 - Generated env-switched direct-sibling `eval_nomono_gems` wiring into `Appraisal.root.gemfile` (guarded by `!respond_to?(:generator_only)` so Appraisal2 skips it), allowing Bundler updates on `Appraisal.root.gemfile` to resolve unreleased sibling gems when `<FAMILY>_DEV` is set.

- kettle-jem-template-20261212-001 - License links in generated `LICENSE.md` and `README.md` percent-encode spaces in license file names (e.g. `Apache%20Software%20License%202.0.md`); raw spaces made the link target an invalid URI and crashed `rake yard` via `yard-relative_markdown_links`.

- kettle-jem-template-20261212-002 - The generated gemspec packages the RBS signature at `sig/<entrypoint_require>.rbs`, the path kettle-jem writes it to; gems whose name differs from their entrypoint (e.g. `ruby-openid` -> `openid`) no longer silently drop the signature from the package.

## [3.0.21] - 2026-12-06

- TAG: [v3.0.21][3.0.21t]
- COVERAGE: 99.67% -- 303/304 lines in 13 files
- BRANCH COVERAGE: 91.11% -- 82/90 branches in 13 files
- 20.99% documented

### Changed

- [kc] kettle-jem/template: updated 25 project files since the last release:
  - code and tests (1)
  - dependencies (9)
  - other (1)
  - workflows (14)

- kettle-jem-template-20261204-002 - Gated the `AGENTS.md` `autoload` loading
  guidance on Ruby `>= 3.2` (and single-threaded CLIs), recommending eager `require_relative` (`require` on `< 1.9.2`) for multi-threaded `< 3.2` or TruffleRuby libraries.

## [3.0.20] - 2026-12-04

- TAG: [v3.0.20][3.0.20t]
- COVERAGE: 99.67% -- 303/304 lines in 13 files
- BRANCH COVERAGE: 91.11% -- 82/90 branches in 13 files
- 20.99% documented

### Changed

- [kc] kettle-jem/template: updated 10 project files since the last release:
  - code and tests (1)
  - dependencies (8)
  - other (1)

- kettle-jem-template-20261204-001 - Documented the `autoload` library-loading
  convention and the `kettle-jem`-managed `version.rb` `require_relative` exception in `AGENTS.md`.

## [3.0.19] - 2026-12-04

- TAG: [v3.0.19][3.0.19t]
- COVERAGE: 99.67% -- 303/304 lines in 13 files
- BRANCH COVERAGE: 91.11% -- 82/90 branches in 13 files
- 20.99% documented

### Added

- kettle-jem-template-20261025-001 - Duel performance regression guards: the
  Perf workflow compares each pull request, each push to main, and, on a
  schedule, the last release, and `rake duel` compares local changes, with
  the benchmarks in `duel/`.

### Changed

- [kc] kettle-jem/template: updated 33 project files since the last release:
  - code and tests (1)
  - configuration (1)
  - dependencies (11)
  - documentation (3)
  - other (9)
  - workflows (8)

- kettle-jem-template-20261203-002 - Updated `CODE_OF_CONDUCT.md` and README
  badges from Contributor Covenant 2.1 to Contributor Covenant 3.0.
- kettle-jem-template-20261203-004 - Development Gemfiles now pass
  `relative_paths: true` to `nomono` (`>= 1.1.20`) so sibling `Gemfile.lock`
  PATH remotes stay relative and checkout-independent.
- kettle-jem-template-20261203-006 - Trimmed generated `AGENTS.md` to ~4k
  characters by removing duplicate sections, a hardcoded local path, and
  IDE-specific tool names.

- kettle-jem-template-20261203-007 - Split non-Linux CI lanes (macOS and
  Windows) out of `.github/workflows/current.yml` into `.github/workflows/platforms.yml`
  (with `fail-fast: false`) so macOS runner starvation does not turn the Current MRI badge red.

### Removed

- kettle-jem-template-20261203-005 - Removed retired Tidelift funding links
  and badges; `SECURITY.md` now directs vulnerability reports to GitHub Private
  Vulnerability Reporting.

## [3.0.18] - 2026-11-27

- TAG: [v3.0.18][3.0.18t]
- COVERAGE: 99.67% -- 303/304 lines in 13 files
- BRANCH COVERAGE: 91.11% -- 82/90 branches in 13 files
- 20.99% documented

### Changed

- [kc] kettle-jem/prepare: updated 5 project files since the last release:
  - dependencies (5)

- [kc] kettle-jem/template: updated 4 project files since the last release:
  - code and tests (1)
  - dependencies (2)
  - documentation (1)

## [3.0.17] - 2026-11-25

- TAG: [v3.0.17][3.0.17t]
- COVERAGE: 99.67% -- 303/304 lines in 13 files
- BRANCH COVERAGE: 91.11% -- 82/90 branches in 13 files
- 20.99% documented

### Changed

- [kc] kettle-jem/prepare: updated 16 project files since the last release:
  - dependencies (16)

- [kc] kettle-jem/template: updated 31 project files since the last release:
  - code and tests (2)
  - dependencies (8)
  - other (3)
  - workflows (18)

### Fixed

- K_SOUP_COV_MIN_LINE and K_SOUP_COV_MIN_BRANCH accept decimal percentages (for example 61.78); they were truncated with to_i, so a floor set to measured coverage silently dropped the fraction

## [3.0.16] - 2026-10-28

- TAG: [v3.0.16][3.0.16t]
- COVERAGE: 99.67% -- 303/304 lines in 13 files
- BRANCH COVERAGE: 91.11% -- 82/90 branches in 13 files
- 20.99% documented

### Changed

- [kc] kettle-jem/prepare: updated 5 project files:
  - configuration (1)
  - dependencies (4)

- [kc] kettle-jem/template: updated 4 project files:
  - code and tests (1)
  - documentation (1)
  - other (1)
  - workflows (1)

## [3.0.15] - 2026-10-25

- TAG: [v3.0.15][3.0.15t]
- COVERAGE: 99.67% -- 303/304 lines in 13 files
- BRANCH COVERAGE: 91.11% -- 82/90 branches in 13 files
- 20.99% documented

### Added

- `K_SOUP_COV_MIN_STRICT=true` opts into strict coverage criteria, enabling branch and
  method coverage (and eval coverage where supported) and requiring 100% line, branch,
  and method coverage when hard minimum enforcement is on.

### Changed

- [kc] kettle-jem/prepare: updated 9 project files:
  - dependencies (9)

- [kc] kettle-jem/template: updated 4 project files:
  - dependencies (2)
  - documentation (1)
  - workflows (1)

### Fixed

- Strict branch, method, and supported eval metrics stay enabled in turbo_tests2 workers
  even though hard threshold enforcement is disabled there, allowing final collation to
  enforce the 100% line, branch, and method minimums.

- With `K_SOUP_COV_MIN_HARD=true` and `K_SOUP_COV_MIN_STRICT` unset or false,
  the SimpleCov config and the turbo_tests2 collation now merge
  `K_SOUP_COV_MIN_LINE` and `K_SOUP_COV_MIN_BRANCH` into the minimums a
  project already configured (for example with SimpleCov's `strict` profile
  in `.simplecov`) instead of replacing them. The higher value wins for each
  criterion, and criteria kettle-soup-cover does not manage, such as method
  coverage, are kept. Before, a project's method minimum was silently dropped
  and its line and branch minimums could be lowered, with no way to restore
  them after collation.

## [3.0.14] - 2026-10-25

- TAG: [v3.0.14][3.0.14t]
- COVERAGE: 100.00% -- 282/282 lines in 12 files
- BRANCH COVERAGE: 91.67% -- 77/84 branches in 12 files
- 20.00% documented

### Changed

- [kc] kettle-jem/prepare: updated 19 project files:
  - dependencies (19)

- [kc] kettle-jem/template: updated 10 project files:
  - code and tests (2)
  - dependencies (2)
  - documentation (1)
  - workflows (5)

## [3.0.13] - 2026-10-15

- TAG: [v3.0.13][3.0.13t]
- COVERAGE: 100.00% -- 282/282 lines in 12 files
- BRANCH COVERAGE: 91.67% -- 77/84 branches in 12 files
- 20.00% documented

### Changed

- [kc] kettle-jem/prepare: updated 7 project files:
  - configuration (1)
  - dependencies (6)

- [kc] kettle-jem/template: updated 19 project files:
  - code and tests (1)
  - documentation (1)
  - workflows (17)

## [3.0.12] - 2026-10-10

- TAG: [v3.0.12][3.0.12t]
- COVERAGE: 100.00% -- 282/282 lines in 12 files
- BRANCH COVERAGE: 91.67% -- 77/84 branches in 12 files
- 20.00% documented

### Changed

- [kc] kettle-jem/prepare: updated 12 project files:
  - dependencies (12)

- [kc] kettle-jem/template: updated 4 project files:
  - code and tests (1)
  - dependencies (1)
  - documentation (1)
  - workflows (1)

## [3.0.11] - 2026-09-28

- TAG: [v3.0.11][3.0.11t]
- COVERAGE: 100.00% -- 282/282 lines in 12 files
- BRANCH COVERAGE: 91.67% -- 77/84 branches in 12 files
- 20.00% documented

### Added

- kettle-jem-template-20260913-001 - Templating now also surfaces a review
  entry in `dependency_conflicts.resolve` when a direct development
  dependency doesn't support one or more of this project's declared
  `engines:` and has no template-managed modular home (e.g. `sqlite3` on
  `jruby`). Review each entry and pick a resolution per the project's own
  engine support needs.

### Changed

- [kc] kettle-jem/prepare: updated 14 project files:
  - configuration (1)
  - dependencies (13)

- [kc] kettle-jem/template: updated 22 project files:
  - code and tests (2)
  - configuration (1)
  - dependencies (1)
  - workflows (18)

## [3.0.10] - 2026-08-28

- TAG: [v3.0.10][3.0.10t]
- COVERAGE: 100.00% -- 282/282 lines in 12 files
- BRANCH COVERAGE: 91.67% -- 77/84 branches in 12 files
- 20.00% documented

### Changed

- [kc] kettle-jem/prepare: updated 12 project files:
  - configuration (1)
  - dependencies (11)

- [kc] kettle-jem/template: updated 7 project files:
  - code and tests (1)
  - configuration (1)
  - dependencies (1)
  - documentation (2)
  - other (2)

## [3.0.9] - 2026-08-02

- TAG: [v3.0.9][3.0.9t]
- COVERAGE: 100.00% -- 282/282 lines in 12 files
- BRANCH COVERAGE: 91.67% -- 77/84 branches in 12 files
- 20.00% documented

### Fixed

- kettle-jem-template-20260802-001 - Devcontainer JSON files now merge as JSONC,
  preserving comments and trailing commas during template updates.

## [3.0.8] - 2026-08-01

- TAG: [v3.0.8][3.0.8t]
- COVERAGE: 100.00% -- 282/282 lines in 12 files
- BRANCH COVERAGE: 91.67% -- 77/84 branches in 12 files
- 20.00% documented

### Changed

- kettle-jem-template-20260801-001 - Generated README gem dashboard links now
  use ClickGems instead of BestGems.

### Fixed

- kettle-jem-template-20260801-002 - Generated RSpec helpers now normalize
  managed configuration block bindings structurally, preventing mixed block
  parameter names from producing invalid configuration after a merge.
- kettle-jem-template-20260801-003 - Generated project metadata and
  documentation now normalize configured underscore hostnames to valid
  hyphenated hostnames.
- kettle-jem-template-20260801-004 - Generated organization README logos now
  use GitHub's stable organization avatar endpoint instead of assuming a
  matching Galtzo-hosted asset exists.

## [3.0.7] - 2026-07-31

- TAG: [v3.0.7][3.0.7t]
- COVERAGE: 100.00% -- 282/282 lines in 12 files
- BRANCH COVERAGE: 91.67% -- 77/84 branches in 12 files
- 20.00% documented

### Added

### Fixed

- kettle-jem-template-20260728-003 - Generated dep-heads workflows now run
  TruffleRuby jobs with current RubyGems and Bundler, avoiding setup failures
  before the test suite starts.
- kettle-jem-template-20260728-004 - Generated dep-heads workflows now use the
  setup-ruby Bundler install path for direct appraisal Gemfiles, avoiding rv
  lockfile parser failures on Git and path dependencies.
- kettle-jem-template-20260728-005 - VersionGem bootstrap now creates the
  missing canonical version spec when a project only has shim namespace version
  specs.
- kettle-jem-template-20260729-002 - VersionGem bootstrap now preserves
  and templates dedicated `version_gem.rb` entrypoints even when the gemspec
  dependency is intentionally omitted, and generated anonymous-loader specs
  cover both `version.rb` and `version_gem.rb`.
- kettle-jem-template-20260730-001 - Gemspec package file enumeration now runs
  relative to the gemspec directory, so release package contents stay correct
  even when the gemspec is loaded from another working directory.

## [3.0.6] - 2026-07-28

- TAG: [v3.0.6][3.0.6t]
- COVERAGE: 98.58% -- 278/282 lines in 12 files
- BRANCH COVERAGE: 91.67% -- 77/84 branches in 12 files
- 20.00% documented

### Added

- kettle-jem-template-20260726-001 - Projects now include YARD lint
  configuration and documentation dependencies so documentation issues fail
  before generated docs are refreshed.

- kettle-jem-template-20260727-001 - Spec harness documentation now lists the
  RSpec helpers provided by `kettle-test`.

### Changed

- The `kettle-soup-cover` executable startup header is now shown only when
  `--verbose` is passed; `-v` and `--version` still print just the executable
  version and exit.
- Turbo test parent collation now runs every configured SimpleCov formatter
  while suppressing repeated formatter status lines, keeping default task
  coverage output compact without reducing formatter coverage.

- kettle-jem-template-20260725-002 - Version specs now use `anonymous_loader` to
  cover `version.rb` without redefining constants, or are removed when version
  specs are not managed for the project.

- kettle-jem-template-20260728-001 - Generated Ruby workflows now use clearer
  setup-ruby-flash planning and can prepare appraisal-only jobs without
  installing the main Gemfile bundle.

### Fixed

- kettle-jem-template-20260726-002 - Generated version files now document their
  version namespace and constants, reducing warning-only YARD lint output.

- kettle-jem-template-20260726-003 - Coverage upload steps now treat Coveralls,
  QLTY, and Codecov as optional, so provider outages do not fail CI when local
  coverage thresholds still pass.
- kettle-jem-template-20260728-002 - Generated RuboCop configs now ignore the
  same `gemfiles/vendor/bundle` tree as `.gitignore`, so vendored dependency
  installs are not reported as project lint debt.

## [3.0.5] - 2026-07-25

- TAG: [v3.0.5][3.0.5t]
- COVERAGE: 100.00% -- 257/257 lines in 12 files
- BRANCH COVERAGE: 93.24% -- 69/74 branches in 12 files
- 16.90% documented

### Changed

- The `kettle-soup-cover` executable now supports `-v` / `--version` and prints
  a standard startup header on normal runs.

- kettle-jem-template-20260725-001 - Generated JRuby and TruffleRuby workflow
  files now run when pull request head branches start with `feature/release`,
  so release CI monitoring does not report intentionally skipped engine
  workflows as failures.

### Fixed

- The `kettle-soup-cover` executable now uses normal `require` loading for its
  version file, avoiding `require_relative` lint drift in shipped executables.

- Turbo test coverage collation now disables SimpleCov's process-exit formatter
  after the explicit collate report, preventing duplicate coverage reports from
  one `turbo_tests2` run.

## [3.0.4] - 2026-07-21

- TAG: [v3.0.4][3.0.4t]
- COVERAGE: 100.00% -- 243/243 lines in 12 files
- BRANCH COVERAGE: 94.12% -- 64/68 branches in 12 files
- 16.18% documented

### Changed

- kettle-jem-template-20260720-002 - Generated development Gemfiles now use the
  released `tree_sitter_language_pack` gem 1.13.3 or newer by default.
- kettle-jem-template-20260720-003 - Generated StructuredMerge Git diff driver
  config now uses the installed `smorg-rb` Ruby driver name.
- kettle-jem-template-20260720-005 - Generated README Support & Community rows
  now include a RubyForum help badge.

## [3.0.3] - 2026-07-19

- TAG: [v3.0.3][3.0.3t]
- COVERAGE: 100.00% -- 243/243 lines in 12 files
- BRANCH COVERAGE: 94.12% -- 64/68 branches in 12 files
- 16.18% documented

### Changed

- Restored `kettle-wash` as a runtime dependency because the shipped
  `coverage` rake task uses it to reload coverage constants after setting ENV.

## [3.0.2] - 2026-07-19

- TAG: [v3.0.2][3.0.2t]
- COVERAGE: 100.00% -- 243/243 lines in 12 files
- BRANCH COVERAGE: 94.12% -- 64/68 branches in 12 files
- 16.18% documented

### Added

- Added `Kettle::Soup::Cover::Constants::WASHED_CONSTANTS` as the contract used
  by the spec harness to validate constant reload behavior.

### Changed

- `kettle-wash` is now a development dependency used by the test harness instead
  of a runtime dependency loaded during coverage bootstrap.

- kettle-jem-template-20260716-002 - Generated gemspec manifests now ship fewer
  repository-only files by default to reduce downstream distro packaging churn.

- Updated the README coverage setup, environment variable reference, and
  turbo_tests2 usage notes to match the current implementation.

### Fixed

- Specs now reset coverage constants through `kettle-wash` instead of the old
  `Kettle::Soup::Cover.reset_const` helper.

## [3.0.1] - 2026-07-18

- TAG: [v3.0.1][3.0.1t]
- COVERAGE: 100.00% -- 272/272 lines in 13 files
- BRANCH COVERAGE: 94.05% -- 79/84 branches in 13 files
- 15.58% documented

### Fixed

- turbo_tests2 workers now write SimpleCov reports under isolated
  `coverage/turbo_tests/<worker>` directories so only the parent collation step
  publishes root coverage reports such as `coverage/coverage.json`.
- turbo_tests2 workers now explicitly disable SimpleCov merge finalization so
  parent-owned collation remains the only final coverage report writer.
- turbo_tests2 rake hooks now restore coverage constants before setup or
  cleanup, preventing post-suite collation failures after specs reload constants.

## [3.0.0] - 2026-07-13

- TAG: [v3.0.0][3.0.0t]
- COVERAGE: 100.00% -- 258/258 lines in 13 files
- BRANCH COVERAGE: 98.57% -- 69/70 branches in 13 files
- 16.22% documented

### Changed

- `require "kettle/soup/cover"` no longer loads `version_gem` by default;
  require `kettle/soup/cover/version_gem` for the optional
  `VersionGem::Basic` extension.

## [3.0.0.rc6] - 2026-07-03

- TAG: [v3.0.0.rc6][3.0.0.rc6t]
- COVERAGE: 100.00% -- 257/257 lines in 12 files
- BRANCH COVERAGE: 98.57% -- 69/70 branches in 12 files
- 16.22% documented

### Fixed

- Package configured license files in gem release file lists.

## [3.0.0.rc5] - 2026-06-24

- TAG: [v3.0.0.rc5][3.0.0.rc5t]
- COVERAGE: 100.00% -- 257/257 lines in 12 files
- BRANCH COVERAGE: 100.00% -- 70/70 branches in 12 files
- 16.22% documented

### Changed

- Updated to latest kettle-jem template
  - Updated GHA SHA pins
  - Updated dependencies

## [3.0.0.rc4] - 2026-06-21

- TAG: [v3.0.0.rc4][3.0.0.rc4t]
- COVERAGE: 98.44% -- 253/257 lines in 12 files
- BRANCH COVERAGE: 95.71% -- 67/70 branches in 12 files
- 16.22% documented

### Removed

- Removed the `simplecov_json_formatter` dependency because SimpleCov v1
  includes `SimpleCov::Formatter::JSONFormatter`.

### Fixed

- Avoided redefining SimpleCov's built-in JSON formatter when coverage uses the
  JSON output format.

## [3.0.0.rc3] - 2026-06-21

- TAG: [v3.0.0.rc3][3.0.0.rc3t]
- COVERAGE: 98.44% -- 253/257 lines in 12 files
- BRANCH COVERAGE: 95.71% -- 67/70 branches in 12 files
- 16.22% documented

### Fixed

- Corrected OpenCollective funding metadata to use the `kettle-dev` collective.
- Aligned turbo_tests2 coverage workers with SimpleCov's shared resultset
  coordination by keeping worker resultsets under the canonical coverage root
  with unique worker command names, while preserving SimpleCov's final-worker
  formatter flow.

## [3.0.0.rc2] - 2026-06-20

- TAG: [v3.0.0.rc2][3.0.0.rc2t]
- COVERAGE: 100.00% -- 258/258 lines in 12 files
- BRANCH COVERAGE: 100.00% -- 72/72 branches in 12 files
- 16.44% documented

### Added

- Added support for JRuby 10.1 and TruffleRuby 34.0.

### Changed

- Retemplated project metadata and CI/development automation with `kettle-jem` v7.0.0.
- Updated SimpleCov configuration to use the v1 `cover`, `skip`, and `merging`
  APIs and to start coverage from the test helper instead of `.simplecov`.

### Fixed

- Fixed GitHub Actions release validation on `next` by allowing workflow push
  triggers to run on the release branch.

## [3.0.0.rc1] - 2026-06-19

- TAG: [v3.0.0.rc1][3.0.0.rc1t]
- COVERAGE: 100.00% -- 247/247 lines in 11 files
- BRANCH COVERAGE: 100.00% -- 68/68 branches in 11 files
- 16.44% documented

### Changed

- Upgrade to simplecov v1.0.pre
- Upgrade to simplecov-cobertura v4.0.pre
- Upgrade to version_gem v1.1.12
- latest kettle-jem template

### Fixed

- Fixed LCOV formatter loading to require the maintained
  `simplecov_lcov_formatter` dependency instead of the obsolete
  `simplecov-lcov` library name.

## [2.0.2] - 2026-06-09

- TAG: [v2.0.2][2.0.2t]
- COVERAGE: 100.00% -- 247/247 lines in 11 files
- BRANCH COVERAGE: 100.00% -- 68/68 branches in 11 files
- 16.44% documented

### Changed

- Retemplated development tooling for `kettle-dev` 2.2.3.

### Fixed

- Updated generated project metadata links to use the migrated `kettle-dev`
  GitHub organization.
- Restored `docs/CNAME` so the generated documentation site keeps its custom domain.

## [2.0.1] - 2026-06-02

- TAG: [v2.0.1][2.0.1t]
- COVERAGE: 100.00% -- 247/247 lines in 11 files
- BRANCH COVERAGE: 100.00% -- 68/68 branches in 11 files
- 16.44% documented

### Fixed

- Added `turbo_tests2:setup` and `turbo_tests2:cleanup` rake hook aliases so
  coverage setup and collation work when runners use either the legacy
  `turbo_tests` namespace or the current `turbo_tests2` namespace.
- Suppressed SimpleCov report formatter output inside `turbo_tests2` worker
  processes so only the parent collation process publishes coverage reports.

## [2.0.0] - 2026-06-02

- TAG: [v2.0.0][2.0.0t]
- COVERAGE: 100.00% -- 244/244 lines in 11 files
- BRANCH COVERAGE: 100.00% -- 70/70 branches in 11 files
- 16.67% documented

### Changed

- Raised direct runtime, development, style, and documentation dependency floors
  to their latest released compatible versions.
- Raised the minimum supported Ruby version from 2.7 to 3.2.

### Fixed

- Restored full CI coverage for the self-tested `coverage` rake task opener
  branches after re-templating.

## [1.1.3] - 2026-05-24

- TAG: [v1.1.3][1.1.3t]
- COVERAGE: 96.72% -- 236/244 lines in 11 files
- BRANCH COVERAGE: 85.71% -- 60/70 branches in 11 files
- 16.67% documented

### Fixed

- Removed duplicate-load warnings in the spec bootstrap while preserving coverage
  tracking for the library under test.
- Covered Ruby 4.0.5 / SimpleCov branch paths that were causing `bin/rake` to
  fail the configured coverage gate.
- Stabilized self-test coverage for rake task files so randomized spec order no
  longer changes the final branch coverage result.
- Removed the duplicate RuboCop Gradual run from the style workflow and fixed
  the generated style appraisal Gemfile for Ruby 4 extracted stdlibs.
- Removed the duplicate current workflow job caused by stale matrix axes.
- Marked generated workflow files as template-owned to prevent stale YAML keys
  from surviving future template runs.

- Isolated the spec-helper rake-task coverage exerciser under `tmp/` so
  turbo_tests2 workers cannot delete each other's real coverage artifacts before
  parent-process collation.
- `turbo_tests:cleanup` now publishes merged worker JSON coverage back to the
  canonical `coverage/coverage.json` path after collating worker resultsets, so
  CI uploaders and release tooling can continue to read standard coverage paths.
- Parsed `K_SOUP_COV_OPEN_BIN` with shellwords before opening the HTML report so
  opener commands with arguments report unavailable executables consistently
  across Ruby engines.

## [1.1.2] - 2026-05-23

- TAG: [v1.1.2][1.1.2t]
- COVERAGE: 96.06% -- 195/203 lines in 11 files
- BRANCH COVERAGE: 80.00% -- 40/50 branches in 11 files
- 18.46% documented

### Added

- `CLEAN_RESULTSET` / `K_SOUP_COV_CLEAN_RESULTSET`: deletes `coverage/.resultset.json`
  before SimpleCov starts to prevent stale entries from prior runs (e.g. after a refactor
  that shifts line/branch IDs) from producing phantom uncovered branches. Defaults to
  `false` on CI (each job already starts clean) and `true` locally (where developers
  re-run tests frequently). Override via `K_SOUP_COV_CLEAN_RESULTSET=true/false` or by
  setting the constant directly in Ruby. `Kettle::Soup::Cover.clean_resultset!` is also
  exposed as a public method for callers who want to trigger cleanup explicitly.
  **Note:** set `K_SOUP_COV_CLEAN_RESULTSET=false` inside `.simplecov_spawn.rb` so
  spawned subprocesses do not wipe the resultset being accumulated by the main process.
- Added `turbo_tests:setup` and `turbo_tests:cleanup` rake hooks for
  `turbo_tests2` coverage collection.
- Added `K_SOUP_COV_TURBO_TESTS` and `K_SOUP_COV_TURBO_TESTS_DIR` support so
  parallel workers write coverage under per-worker directories and the cleanup
  hook can collate the resultsets.

### Changed

- Updated documentation on hostile takeover of RubyGems
  - https://dev.to/galtzo/hostile-takeover-of-rubygems-my-thoughts-5hlo

### Fixed

- Deferred hard coverage minimum enforcement for `turbo_tests2` workers to the
  final collated coverage report, so individual workers with partial coverage do
  not fail before merged coverage is available.

## [1.1.1] - 2025-12-28

- TAG: [v1.1.1][1.1.1t]
- COVERAGE: 93.62% -- 132/141 lines in 10 files
- BRANCH COVERAGE: 50.00% -- 15/30 branches in 10 files
- 15.56% documented

### Added

- Added regression tests for `MIN_COVERAGE_HARD` behavior

### Fixed

- **BUGFIX**: `K_SOUP_COV_MIN_HARD=false` now correctly disables minimum coverage enforcement in CI
  - Previously, the condition `IS_CI || MIN_COVERAGE_HARD` meant minimum coverage was always enforced in CI
  - Now `MIN_COVERAGE_HARD` takes precedence: if explicitly set to `false`, minimum coverage is not enforced
  - The default behavior is unchanged: in CI without explicit setting, minimum coverage is still enforced

## [1.1.0] - 2025-12-28

- TAG: [v1.1.0][1.1.0t]
- COVERAGE: 93.62% -- 132/141 lines in 10 files
- BRANCH COVERAGE: 53.33% -- 16/30 branches in 10 files
- 15.56% documented

### Added

- When `ENV["MAX_ROWS"] == "0"`, explicitly, skip simplecov-console TTY output.
- Script `exe/kettle-soup-cover` generates coverage report
  - defaults to reading `$K_SOUP_COV_DIR/coverage.json`
  - prints a summarized report
  - accepts `-p/--path` or a positional path to coverage.json
  - requires the `json` formatter be configured in `$K_SOUP_COV_FORMATTERS` (or an explicit JSON path as above).

### Changed

- **Coverage merging is now enabled by default** - `USE_MERGING` defaults to `true`
  - Essential for projects that split tests into multiple rake tasks
  - Set `K_SOUP_COV_USE_MERGING=false` to disable
  - Aggregate coverage from multiple test runs (e.g., FFI specs, integration specs, unit specs) when uniquely named:
  - ```rake

    # Matrix checks will run in between FFI and MRI

    desc("Run Backend Matrix Specs")
    RSpec::Core::RakeTask.new(:backend_matrix_specs) do |t|
    t.pattern = "./spec_matrix/**/*_spec.rb"
    end
    desc("Set SimpleCov command name for backend matrix specs")
    task(:set_matrix_command_name) do
    ENV["K_SOUP_COV_COMMAND_NAME"] = "Backend Matrix Specs"
    end
    Rake::Task[:backend_matrix_specs].enhance([:set_matrix_command_name])
    ```
- **Merge timeout** - `MERGE_TIMEOUT` defaults to 3600 seconds (1 hour)
  - Sufficient for most test suites to complete all split tasks
  - Set `K_SOUP_COV_MERGE_TIMEOUT` to override

## [1.0.10] - 2025-07-15

- COVERAGE: 93.43% -- 128/137 lines in 10 files
- BRANCH COVERAGE: 50.00% -- 16/32 branches in 10 files
- 11.11% documented

### Added

- Add GitHub Pages site to badge info table
- YARD config, GFM compatible with relative file links
- Documentation site on GitHub Pages
  - [kettle-soup-cover.galtzo.com](https://kettle-soup-cover.galtzo.com)
- Auto-assign issues in the GitHub issue tracker

### Changed

- Updated `spec.homepage_uri` in gemspec to GitHub Pages YARD documentation site
- Updated contact email in gemspec to `floss@galtzo.com`
- Upgraded runtime dependency minimums:
  - simplecov-cobertura v3.0.0
  - simplecov-html v0.13.1
  - simplecov-rcov v0.3.7
  - simplecov-console v0.9.3
  - version_gem v1.1.8

## [1.0.9] - 2025-05-20

- COVERAGE: 93.43% -- 128/137 lines in 10 files
- BRANCH COVERAGE: 50.00% -- 16/32 branches in 10 files
- 11.11% documented

### Added

- YARD config, GFM compatible with relative file links
- Documentation site on GitHub Pages
  - [kettle-soup-cover.galtzo.com](https://kettle-soup-cover.galtzo.com)

### Changed

- Updated `spec.homepage_uri` in gemspec to GitHub Pages YARD documentation site

## [1.0.8] - 2025-05-20

- COVERAGE: 93.43% -- 128/137 lines in 10 files
- BRANCH COVERAGE: 50.00% -- 16/32 branches in 10 files
- 11.11% documented

### Added

- Link to discussions on GitHub

### Changed

- Fixed `spec.homepage` and `spec.source_code_uri` in gemspec

## [1.0.7] - 2025-05-20

- COVERAGE: 93.43% -- 128/137 lines in 10 files
- BRANCH COVERAGE: 50.00% -- 16/32 branches in 10 files
- 11.11% documented

### Added

- Document usage with minitest
- Document usage with https://github.com/irongut/CodeCoverageSummary
- Document usage with https://github.com/marocchino/sticky-pull-request-comment
- More documentation improvements
- Link to Discord

### Changed

 - Gem build: Don't check for cert if SKIP_GEM_SIGNING is set
   - Allows linux packaging systems to build gem without signing via rubygems
 - Update homepage in gemspec
 - Improved loading of version.rb in gemspec

## [1.0.6] - 2025-05-04

- COVERAGE: 93.43% -- 128/137 lines in 10 files
- BRANCH COVERAGE: 50.00% -- 16/32 branches in 10 files
- 11.11% documented

### Added

- Support for linux, and other OSes, in `coverage` rake task
  - previously was macOS only (would raise error on other OSes)
- ✨ `Kettle::Soup::Cover::OPEN_BIN`
  - Set `export K_SOUP_COV_OPEN_BIN=open` to use macOS' `open` command in `coverage` task
  - Set `export K_SOUP_COV_OPEN_BIN=xdg-open` to use Linux' `xdg-open` command in `coverage` task
  - Set `export K_SOUP_COV_OPEN_BIN=` to just print the path to the HTML coverage report in `coverage` task
- Test coverage increased from 55 => 93 for lines
- Test coverage increased from 25 => 50 for branches

### Changed

- Refactored internals in ways that should not affect public APIs
  - allows much greater test coverage
  - report a bug if anything breaks!
- Going forward all releases will be signed by my key that expires 2045-04-29

### Fixed

- require hooks such that both work equally well:
  - `require "kettle/soup/cover"`
  - `require "kettle-soup-cover"`
- Allow unsigned gem builds (for linux distros)
  - In the ENV set `SKIP_GEM_SIGNING` to any value

## [1.0.5] - 2025-04-03

### Added

- Documentation
- Support for malformed `K_SOUP_COV_FORMATTERS` (extra spaces)
- Code coverage tools QLTY, and CodeCov.io
- Added Ruby 3.3, 3.4 to CI

### Changed

- Update to Contributor Covenant 2.1
- Allow unsigned gem builds (for linux distros)
- Checksums are now created by `stone_checksums` gem

### Fixed

- Incorrect documentation of ENV variables that control gem behavior
- Prefer `Kernel.load` > `load` in gemspec
  - https://github.com/simplecov-ruby/simplecov/issues/557#issuecomment-2630782358

## [1.0.4] - 2024-06-11

### Added

- Documentation

### Changed

- `version_gem` requirement to 1.0.4

## [1.0.3] - 2024-05-23

### Added

- Documentation
- Mirror repo on GitHub: https://github.com/kettle-dev/kettle-soup-cover
- More tests

### Fixed

- Incorrect URLs for homepage, etc

## [1.0.2] - 2023-10-19

### Fixed

- Include new `coverage` rake task in the built gem
  - Goddamnit
- Try to get checksum for SHA-256 to match what is published on Rubygems.org

## [1.0.1] - 2023-10-19

### Fixed

- Include new `coverage` rake task in the built gem

## [1.0.0] - 2023-10-19

### Added

- ✨ `Regexp.escape` the `FILTER_DIRS` to allow for paths to be excluded from coverage
  - paths must always start at the root of the project, but no leading or trailing slash
- ✨ Rake task `coverage` will run spec suite, and open results in a browser.
- ✨ `Kettle::Soup::Cover::PREFIX` allows configuration of a custom ENV variable name prefix
  - Set `export K_SOUP_COV_DEBUG="K_SOUP_COV_"` (default shown)
- ✨ `Kettle::Soup::Cover::USE_MERGING`
  - Set `export K_SOUP_COV_USE_MERGING=true`
- ✨ `Kettle::Soup::Cover::MERGE_TIMEOUT`
  - Set `export K_SOUP_COV_MERGE_TIMEOUT=3600`
- ✨ `Kettle::Soup::Cover::DEBUG` - similar to `VERBOSE`, only moreso!
  - Set `export K_SOUP_COV_DEBUG=true`
  - NOTE: This gem actually has zero output statements.
    - The utility of `DEBUG` and `VERBOSE` being a part of this library is
      to normalize handling of this common logical need in other libraries.
- ✨ `Kettle::Soup::Cover.load_filters`
  - `Kettle::Soup::Cover::Filters::GtLineFilter`
  - `Kettle::Soup::Cover::Filters::LtLineFilter`
- More and better documentation

### Changed

- This gem no longer does `require "simplecov"`
  - Instead you can `require "simplecov" if Kettle::Soup::Cover::DO_COV` wherever you deem fit

### Fixed

- All ENV vars now begin with a uniform prefix for this gem:
  - `K_SOUP_COV_*`

## [0.1.0] - 2023-10-17

- Initial release

[Unreleased]: https://github.com/kettle-dev/kettle-soup-cover/compare/v3.0.24...HEAD
[3.0.24]: https://github.com/kettle-dev/kettle-soup-cover/compare/v3.0.23...v3.0.24
[3.0.24t]: https://github.com/kettle-dev/kettle-soup-cover/releases/tag/v3.0.24
[3.0.23]: https://github.com/kettle-dev/kettle-soup-cover/compare/v3.0.22...v3.0.23
[3.0.23t]: https://github.com/kettle-dev/kettle-soup-cover/releases/tag/v3.0.23
[3.0.22]: https://github.com/kettle-dev/kettle-soup-cover/compare/v3.0.21...v3.0.22
[3.0.22t]: https://github.com/kettle-dev/kettle-soup-cover/releases/tag/v3.0.22
[3.0.21]: https://github.com/kettle-dev/kettle-soup-cover/compare/v3.0.20...v3.0.21
[3.0.21t]: https://github.com/kettle-dev/kettle-soup-cover/releases/tag/v3.0.21
[3.0.20]: https://github.com/kettle-dev/kettle-soup-cover/compare/v3.0.19...v3.0.20
[3.0.20t]: https://github.com/kettle-dev/kettle-soup-cover/releases/tag/v3.0.20
[3.0.19]: https://github.com/kettle-dev/kettle-soup-cover/compare/v3.0.18...v3.0.19
[3.0.19t]: https://github.com/kettle-dev/kettle-soup-cover/releases/tag/v3.0.19
[3.0.18]: https://github.com/kettle-dev/kettle-soup-cover/compare/v3.0.17...v3.0.18
[3.0.18t]: https://github.com/kettle-dev/kettle-soup-cover/releases/tag/v3.0.18
[3.0.17]: https://github.com/kettle-dev/kettle-soup-cover/compare/v3.0.16...v3.0.17
[3.0.17t]: https://github.com/kettle-dev/kettle-soup-cover/releases/tag/v3.0.17
[3.0.16]: https://github.com/kettle-dev/kettle-soup-cover/compare/v3.0.15...v3.0.16
[3.0.16t]: https://github.com/kettle-dev/kettle-soup-cover/releases/tag/v3.0.16
[3.0.15]: https://github.com/kettle-dev/kettle-soup-cover/compare/v3.0.14...v3.0.15
[3.0.15t]: https://github.com/kettle-dev/kettle-soup-cover/releases/tag/v3.0.15
[3.0.14]: https://github.com/kettle-dev/kettle-soup-cover/compare/v3.0.13...v3.0.14
[3.0.14t]: https://github.com/kettle-dev/kettle-soup-cover/releases/tag/v3.0.14
[3.0.13]: https://github.com/kettle-dev/kettle-soup-cover/compare/v3.0.12...v3.0.13
[3.0.13t]: https://github.com/kettle-dev/kettle-soup-cover/releases/tag/v3.0.13
[3.0.12]: https://github.com/kettle-dev/kettle-soup-cover/compare/v3.0.11...v3.0.12
[3.0.12t]: https://github.com/kettle-dev/kettle-soup-cover/releases/tag/v3.0.12
[3.0.11]: https://github.com/kettle-dev/kettle-soup-cover/compare/v3.0.10...v3.0.11
[3.0.11t]: https://github.com/kettle-dev/kettle-soup-cover/releases/tag/v3.0.11
[3.0.10]: https://github.com/kettle-dev/kettle-soup-cover/compare/v3.0.9...v3.0.10
[3.0.10t]: https://github.com/kettle-dev/kettle-soup-cover/releases/tag/v3.0.10
[3.0.9]: https://github.com/kettle-dev/kettle-soup-cover/compare/v3.0.8...v3.0.9
[3.0.9t]: https://github.com/kettle-dev/kettle-soup-cover/releases/tag/v3.0.9
[3.0.8]: https://github.com/kettle-dev/kettle-soup-cover/compare/v3.0.7...v3.0.8
[3.0.8t]: https://github.com/kettle-dev/kettle-soup-cover/releases/tag/v3.0.8
[3.0.7]: https://github.com/kettle-dev/kettle-soup-cover/compare/v3.0.6...v3.0.7
[3.0.7t]: https://github.com/kettle-dev/kettle-soup-cover/releases/tag/v3.0.7
[3.0.6]: https://github.com/kettle-dev/kettle-soup-cover/compare/v3.0.5...v3.0.6
[3.0.6t]: https://github.com/kettle-dev/kettle-soup-cover/releases/tag/v3.0.6
[3.0.5]: https://github.com/kettle-dev/kettle-soup-cover/compare/v3.0.4...v3.0.5
[3.0.5t]: https://github.com/kettle-dev/kettle-soup-cover/releases/tag/v3.0.5
[3.0.4]: https://github.com/kettle-dev/kettle-soup-cover/compare/v3.0.3...v3.0.4
[3.0.4t]: https://github.com/kettle-dev/kettle-soup-cover/releases/tag/v3.0.4
[3.0.3]: https://github.com/kettle-dev/kettle-soup-cover/compare/v3.0.2...v3.0.3
[3.0.3t]: https://github.com/kettle-dev/kettle-soup-cover/releases/tag/v3.0.3
[3.0.2]: https://github.com/kettle-dev/kettle-soup-cover/compare/v3.0.1...v3.0.2
[3.0.2t]: https://github.com/kettle-dev/kettle-soup-cover/releases/tag/v3.0.2
[3.0.1]: https://github.com/kettle-dev/kettle-soup-cover/compare/v3.0.0...v3.0.1
[3.0.1t]: https://github.com/kettle-dev/kettle-soup-cover/releases/tag/v3.0.1
[3.0.0]: https://github.com/kettle-dev/kettle-soup-cover/compare/v3.0.0.rc6...v3.0.0
[3.0.0t]: https://github.com/kettle-dev/kettle-soup-cover/releases/tag/v3.0.0
[3.0.0.rc6]: https://github.com/kettle-dev/kettle-soup-cover/compare/v3.0.0.rc5...v3.0.0.rc6
[3.0.0.rc6t]: https://github.com/kettle-dev/kettle-soup-cover/releases/tag/v3.0.0.rc6
[3.0.0.rc5]: https://github.com/kettle-dev/kettle-soup-cover/compare/v3.0.0.rc4...v3.0.0.rc5
[3.0.0.rc5t]: https://github.com/kettle-dev/kettle-soup-cover/releases/tag/v3.0.0.rc5
[3.0.0.rc4]: https://github.com/kettle-dev/kettle-soup-cover/compare/v3.0.0.rc3...v3.0.0.rc4
[3.0.0.rc4t]: https://github.com/kettle-dev/kettle-soup-cover/releases/tag/v3.0.0.rc4
[3.0.0.rc3t]: https://github.com/kettle-dev/kettle-soup-cover/releases/tag/v3.0.0.rc3
[3.0.0.rc2t]: https://github.com/kettle-dev/kettle-soup-cover/releases/tag/v3.0.0.rc2
[3.0.0.rc1t]: https://github.com/kettle-dev/kettle-soup-cover/releases/tag/v3.0.0.rc1
[2.0.2]: https://github.com/kettle-dev/kettle-soup-cover/compare/v2.0.1...v2.0.2
[2.0.2t]: https://github.com/kettle-dev/kettle-soup-cover/releases/tag/v2.0.2
[2.0.1]: https://github.com/kettle-dev/kettle-soup-cover/compare/v2.0.0...v2.0.1
[2.0.1t]: https://github.com/kettle-dev/kettle-soup-cover/releases/tag/v2.0.1
[2.0.0]: https://github.com/kettle-dev/kettle-soup-cover/compare/v1.1.3...v2.0.0
[2.0.0t]: https://github.com/kettle-dev/kettle-soup-cover/releases/tag/v2.0.0
[1.1.3]: https://github.com/kettle-dev/kettle-soup-cover/compare/v1.1.2...v1.1.3
[1.1.3t]: https://github.com/kettle-dev/kettle-soup-cover/releases/tag/v1.1.3
[1.1.2]: https://github.com/kettle-dev/kettle-soup-cover/compare/v1.1.1...v1.1.2
[1.1.2t]: https://github.com/kettle-dev/kettle-soup-cover/releases/tag/v1.1.2
[1.1.1]: https://github.com/kettle-dev/kettle-soup-cover/compare/v1.1.0...v1.1.1
[1.1.1t]: https://github.com/kettle-dev/kettle-soup-cover/releases/tag/v1.1.1
[1.1.0]: https://github.com/kettle-dev/kettle-soup-cover/compare/v1.0.10...v1.1.0
[1.1.0t]: https://github.com/kettle-dev/kettle-soup-cover/releases/tag/v1.1.0
[1.0.10]: https://gitlab.com/kettle-dev/kettle-soup-cover/-/compare/v1.0.9...v1.0.10
[1.0.9]: https://gitlab.com/kettle-dev/kettle-soup-cover/-/compare/v1.0.8...v1.0.9
[1.0.8]: https://gitlab.com/kettle-dev/kettle-soup-cover/-/compare/v1.0.7...v1.0.8
[1.0.7]: https://gitlab.com/kettle-dev/kettle-soup-cover/-/compare/v1.0.6...v1.0.7
[1.0.6]: https://gitlab.com/kettle-dev/kettle-soup-cover/-/compare/v1.0.5...v1.0.6
[1.0.5]: https://gitlab.com/kettle-dev/kettle-soup-cover/-/compare/v1.0.4...v1.0.5
[1.0.4]: https://gitlab.com/kettle-dev/kettle-soup-cover/-/compare/v1.0.3...v1.0.4
[1.0.3]: https://gitlab.com/kettle-dev/kettle-soup-cover/-/compare/v1.0.2...v1.0.3
[1.0.2]: https://gitlab.com/kettle-dev/kettle-soup-cover/-/compare/v1.0.1...v1.0.2
[1.0.1]: https://gitlab.com/kettle-dev/kettle-soup-cover/-/compare/v1.0.0...v1.0.1
[1.0.0]: https://gitlab.com/kettle-dev/kettle-soup-cover/-/compare/v0.1.0...v1.0.0
[0.1.0]: https://github.com/kettle-dev/kettle-soup-cover/compare/97ddbbca309b87c7f6eed0137b08cad74ec81235...v0.1.0
