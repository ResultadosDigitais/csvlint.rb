# CI Improvement Plan — csvlint.rb

Prepared: 2026-12-07
Scope: `.github/workflows/push.yml`, `.circleci/config.yml`, `Dockerfile`, `Rakefile`,
`csvlint.gemspec`, `.github/dependabot.yml`, and the related test harness.
Status: proposal only — no workflow changes are included in the Ruby 4.0 support PR.

## Summary

The pipeline is small and works, but it is carrying avoidable risk and cost. It spends
five of its eight test jobs on end-of-life Ruby versions, re-runs `bundle install` after
`ruby/setup-ruby` has already done so, and runs the Rake default task — which includes a
Coveralls upload — in every matrix job. The most valuable changes are: test only
supported Rubies, run specs and features explicitly, and make the network-dependent
CSVW fixture download deterministic/cacheable. Release automation and action pinning are
worth doing afterwards.

## Current state

| Area | What exists | Notes |
|---|---|---|
| GitHub Actions (`CI`) | `test` matrix + `lint` job (`.github/workflows/push.yml`) | Triggers on push/PR to `master` and `ruby3`; `workflow_dispatch` |
| Test matrix | Ruby 2.5, 2.6, 2.7, 3.1, 3.2, 3.3, 3.4, 4.0 (`push.yml:13`) | 2.5–3.2 are EOL; 5 of 8 jobs test unsupported interpreters |
| Test command | `bundle exec rake` (`push.yml:24`) | Rake default = specs + features + `coveralls:push` (`Rakefile:17`) |
| Lint | `bundle exec standardrb` on Ruby 4.0 (`push.yml:36`) | Uses `actions/checkout@v2` (`push.yml:28`) |
| Checkout | `actions/checkout@v3` / `@v2` (`push.yml:16,28`) | Current major is `v7` (2026-12-07) |
| Ruby setup | `ruby/setup-ruby@v1` + `bundler-cache: true` (`push.yml:17-20`) | Correct choice; `v1` is still maintained |
| Redundant install | `bundle install` after `bundler-cache` (`push.yml:21-22,33-34`) | Duplicate work in every job |
| Permissions | none | Inherits repository default token permissions |
| Concurrency / timeouts | none | Duplicate PR runs can pile up |
| Dependencies | `Gemfile.lock` is gitignored (`.gitignore:6`) | Every job resolves fresh; no stable cache key |
| CircleCI | `build` job on `cimg/ruby:4.0` (`.circleci/config.yml`) | Runs `rake spec` only; declared `ruby-version` parameter is unused; duplicates GHA |
| Dockerfile | `ruby:4.0.10`, frozen bundle (`Dockerfile`) | Never built or exercised in CI |
| Release | none | No tag-triggered gem build or publish workflow |
| Dependabot | bundler daily, actions weekly (`.github/dependabot.yml`) | No grouping or target-branch policy |

## P0 — Correctness and reliability

### 1. Stop running `coveralls:push` in every matrix job

`bundle exec rake` (`push.yml:24`) invokes `task default: [:spec, :features, "coveralls:push"]`
(`Rakefile:17`). Every one of the eight jobs therefore attempts a coverage upload, which is
both fragile (tokens/service detection) and semantically wrong (each job overwrites the
previous result).

**Change:** replace the test step with explicit tasks:

```yaml
- name: Run specs
  run: bundle exec rake spec
- name: Run features
  run: bundle exec rake features
```

If coverage is still wanted, add one dedicated job that runs the whole suite and uploads
once, with `COVERALLS_PARALLEL=true` and a `COVERALLS_REPO_TOKEN` secret — or remove the
Coveralls task entirely (see P1.4).

**Risk:** low; only CI invocation changes. **Verify:** the four checks should report the
same RSpec/Cucumber counts as today.

### 2. Trim the test matrix to supported Ruby versions

Current EOL status (endoflife.date, 2026-12-07):

| Version | EOL |
|---|---|
| 2.5 | 2021-03-31 |
| 2.6 | 2022-03-31 |
| 2.7 | 2023-03-31 |
| 3.0 | 2024-03-31 (already removed in `23203ae`) |
| 3.1 | 2025-03-31 |
| 3.2 | 2026-03-31 |
| 3.3 | 2027-03-31 |
| 3.4 | 2028-03-31 |
| 4.0 | 2029-03-31 |

**Change:** reduce to `['3.3', '3.4', '4.0']` (optionally keep `3.2` until its March 2026
EOL). Remove `2.5`, `2.6`, `2.7`, `3.1`. This cuts CI time roughly in half and removes
the oldest dependency-resolution branches.

**Decision required:** align `spec.required_ruby_version` (`csvlint.gemspec:19`) with the
tested floor. Either raise it to `>= 3.2`/`>= 3.3`, or keep `>= 2.5` for consumers while
explicitly documenting "tested on 3.3+". Leaving the claim at `>= 2.5` while no longer
testing it is a policy choice that should be recorded.

### 3. Make the CSVW fixture download deterministic

`features/support/load_tests.rb` downloads the W3C manifest and fixtures at runtime when
they are absent, and generates `features/csvw_validation_tests.feature`. Both the fixture
directory and the generated feature file are gitignored (`.gitignore`
`features/csvw_validation_tests.feature`, `features/fixtures/csvw`). Consequences:

- CI depends on `w3c.github.io` availability (the retry/backoff in `a7468eb` mitigates but
  does not remove this).
- The generated scenarios can change between runs because they follow a live manifest,
  so the same commit can pass or fail later.

**Change (preferred):** cache the downloaded fixtures and manifest in CI with
`actions/cache`, keyed by the manifest URL/content hash, or vendor a pinned snapshot
(e.g. a tarball or committed JSON+CSV set). A pinned upstream tag/commit would also make
the CSVW conformance run reproducible.

**Change (minimum):** cache `features/fixtures` and the generated feature file between
runs. **Verify:** run the feature job twice with the network blocked after the first run;
the second run must pass from cache.

### 4. Add least-privilege permissions, concurrency, and timeouts

```yaml
permissions:
  contents: read
concurrency:
  group: ci-${{ github.ref }}
  cancel-in-progress: ${{ github.event_name == 'pull_request' }}
jobs:
  test:
    timeout-minutes: 20
  lint:
    timeout-minutes: 10
```

This prevents stale-token exposure, cancels superseded PR runs, and stops hung jobs from
holding runners for the default six hours.

### 5. Remove the redundant `bundle install`

`bundler-cache: true` (`push.yml:19,31`) already installs dependencies. The following
`bundle install` steps (`push.yml:21-22,33-34`) duplicate that work in every job.
**Change:** delete both steps. If a step is kept for clarity, add `--jobs 4` and move it
before the cache, but the simple answer is to remove it.

### 6. Update stale branch filters after consolidation

`push` and `pull_request` filter on `[master, ruby3]` (`push.yml:4,6`). `ruby3` is being
consolidated into `master` by this change. After merge, narrow both filters to `[master]`
so CI does not keep running for a retired branch.

## P1 — Coverage, cost, and dependency health

### 1. Decide whether the lockfile should be committed

`Gemfile.lock` is ignored (`.gitignore:6`). For a library that is conventional, but it means
each CI job re-resolves the full dependency graph, caching is ineffective, and past CI
breakage came from drift (cucumber/aruba incompatibility, coveralls/json conflicts — see
`a09262b`, `34958d7`, `23203ae`). Options, in order of preference:

1. Keep the lockfile out of the gem, but add a CI-only lockfile (e.g. `gemfiles/ci.gemfile.lock`
   via Appraisal) for deterministic installs.
2. Commit `Gemfile.lock` despite the gem convention; CI becomes reproducible and Dependabot
   still updates it.
3. Keep current behavior and accept fresh resolution; document it.

### 2. Reduce development-dependency weight

The bundle is heavy for a small gem and every matrix job pays for it:

- `spork` 0.9.2 (2013) is required by `features/support/env.rb`, but `Spork.each_run`
  outside a Spork server is effectively a plain `yield`. Removing the `require "spork"`
  wrapper and the gemspec dependency (`csvlint.gemspec:42`) removes an unmaintained gem.
- `github_changelog_generator` (`csvlint.gemspec:49`) pulls `faraday`, `octokit`, and
  `activesupport` purely for manual changelog generation. Move it to a separate
  `Gemfile` group that CI does not install, or drop it.
- `byebug`, `rdf`, and `rdf-turtle` are legitimate test/debug dependencies; keep them.

**Risk:** low for `spork` (no-op in this setup); verify the feature suite after removal.
**Verify:** `bundle exec rake spec features` and `bundle exec standardrb`.

### 3. Decide the coverage story

`simplecov 0.16.1`, `simplecov-rcov 0.3.7`, and `coveralls 0.8.23` are old, and
`spec_helper.rb`/`features/support/env.rb` call `Coveralls.wear_merged!` unconditionally.
Either:

- **Keep coverage:** upgrade `simplecov`, drop `simplecov-rcov` if the RCov formatter is
  unused, and upload from one job with a token.
- **Drop coverage:** remove `coveralls`, `simplecov-rcov`, the `Coveralls.wear_merged!`
  calls, and the `coveralls:push` task (`Rakefile:8,12,17`). This simplifies the default
  task and CI.

### 4. Exercise the Dockerfile (optional)

Add a single job that runs `docker build .` on Ruby 4.0. Low cost and catches breakage in
the `bundle config --global frozen 1` + `bundle install` path, which nothing currently
tests.

### 5. OS coverage (optional)

Ubuntu-only is reasonable. If native-extension support on macOS is a real consumer
concern, add `macos-latest` for one Ruby (4.0) only; do not multiply the whole matrix.

## P2 — Modernization and hygiene

1. **Action versions.** `actions/checkout@v3` (`push.yml:16`) and `@v2` (`push.yml:28`)
   are several majors behind (current `v7.0.1`). Update to the current major and let
   Dependabot keep them current. `ruby/setup-ruby@v1` is the recommended floating major
   and is actively maintained.
2. **Dependabot configuration.** Daily bundler updates are noisy for a small gem; use
   weekly with `groups:` for minor/patch updates, and set `target-branch: master`. Keep
   the actions ecosystem weekly.
3. **Workflow clarity.** Rename the lint step "Run the tests" to "Run standardrb"; name
   jobs `test`/`lint` explicitly. `fail-fast: false` (`push.yml:14`) is correct — keep it.
4. **Release automation.** Add a tag-triggered workflow on `v*` that:
   - runs the suite,
   - builds `csvlint-<version>.gem`,
   - installs the built gem into a clean environment and runs `csvlint --version`,
   - uploads the `.gem` as a workflow artifact (and optionally attaches it to a GitHub
     Release).
   If publishing to RubyGems is desired, prefer RubyGems trusted publishing (OIDC) over a
   long-lived API key, behind a manual `environment` approval. Confirm the publishing
   org/name first — this fork is `ResultadosDigitais/csvlint.rb`, while the gem name
   `csvlint` is already published upstream at 1.5.0.
5. **CircleCI.** Delete `.circleci/config.yml` if GitHub Actions is canonical. It runs only
   `rake spec`, duplicates GHA, declares an unused `ruby-version` parameter
   (`.circleci/config.yml:4-6`), and uses legacy `version: 2` syntax without workflows. If
   CircleCI is still required, modernize it to 2.1 with a workflow and the 4.0 image, but
   that is duplicated effort.
6. **Pin actions by commit SHA** (optional hardening) in addition to major tags. This is
   most valuable for release/publishing workflows; Dependabot can update SHA pins.

## Do not do / low value

- Do **not** add Ruby 2.x jobs back, or a many-version matrix, for a small gem.
- Do **not** pin exact patch versions (e.g. `3.4.8`) in the matrix; use minor streams
  (`3.4`, `4.0`) so jobs pick up security patches.
- Do **not** add CodeQL/SAST: this is a pure-Ruby library with no compiled application
  surface; the signal is low relative to cost.
- Do **not** make Coveralls a required status unless the coverage pipeline is owned and
  maintained.
- Do **not** run the full suite on every OS for every Ruby.

## Suggested target `.github/workflows/push.yml` outline

```yaml
name: CI
on:
  push:
    branches: [master]
  pull_request:
    branches: [master]
  workflow_dispatch:

permissions:
  contents: read

concurrency:
  group: ci-${{ github.ref }}
  cancel-in-progress: ${{ github.event_name == 'pull_request' }}

jobs:
  test:
    runs-on: ubuntu-latest
    timeout-minutes: 20
    strategy:
      fail-fast: false
      matrix:
        ruby-version: ['3.3', '3.4', '4.0']
    steps:
      - uses: actions/checkout@v7
      - uses: ruby/setup-ruby@v1
        with:
          bundler-cache: true
          ruby-version: ${{ matrix.ruby-version }}
      - run: bundle exec rake spec
      - run: bundle exec rake features

  lint:
    runs-on: ubuntu-latest
    timeout-minutes: 10
    steps:
      - uses: actions/checkout@v7
      - uses: ruby/setup-ruby@v1
        with:
          bundler-cache: true
          ruby-version: '4.0'
      - run: bundle exec standardrb
```

## Suggested cleanup order (small, reviewable PRs)

1. Remove redundant `bundle install`; add `permissions`, `concurrency`, and timeouts;
   replace `rake` with `rake spec` + `rake features`; narrow triggers to `master`.
2. Trim the matrix to supported Rubies; align `required_ruby_version`/README.
3. Cache/pin CSVW fixtures and the generated feature file.
4. Remove `spork`; move or drop `github_changelog_generator`; settle the coverage story.
5. Delete or modernize CircleCI; add the Dockerfile build job.
6. Add the tag-triggered release workflow (and publishing only if confirmed).

Each step should keep the suite green on Ruby 3.3, 3.4, and 4.0.

## Assumptions and open questions

- **Support policy:** what is the minimum Ruby version this fork intends to support? The
  gemspec says 2.5; the code is now verified on 3.2–4.0.
- **Coverage:** is Coveralls still consumed by anyone, or is it legacy noise?
- **Publishing:** should releases go to RubyGems, and under which owner? The `csvlint` name
  is taken upstream, so a fork publish may need a different gem name or must not publish.
- **CircleCI:** is the project still connected, or is it dead configuration?
- **CSVW fixtures:** is following the live W3C manifest intentional (conformance tracking)
  or incidental? If intentional, record the upstream revision in the report.
