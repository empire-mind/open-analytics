# EmpireMind source ownership and release checks

## Source and scope

The maintained fork is [empire-mind/open-analytics](https://github.com/empire-mind/open-analytics).
Upstream remains [every-app/open-analytics](https://github.com/every-app/open-analytics).
This fork starts from upstream commit
[`24c8f01ec82939ab7faea21ec850be73c35e9683`](https://github.com/every-app/open-analytics/commit/24c8f01ec82939ab7faea21ec850be73c35e9683).
Source ownership does not establish which build is installed on a gateway.

Preserve the InsightFlare attribution and licence, app identity, resource
declarations, migration history and exact SDK/CLI versions when importing updates.
The README's installation links describe upstream releases; they do not select
an EmpireMind release.

## Review and package

Open a focused PR against this fork. CI keeps `pnpm run check:verify` and its
existing format, lint, translation, architecture, type, test, schema and build
checks. Verification stays on **Node 24.22.2**, as pinned in
[the CI workflow](../../.github/workflows/ci.yml). The upstream comment records
the SQLite funnel-query failure on newer Node versions. Packaging retains its
separate Node 22 requirement; do not change either runtime without running the
relevant suite.

The Release workflow packages PRs, pushes to main, version tags and manual runs
without deployment credentials. It stores `everyapp-release.tar.gz`,
`SHA256SUMS` and `SOURCE_COMMIT` in the `everyapp-release` run artifact and
checks the CLI-reported hash against the generated archive.

Verification and packaging use pinned GitHub-owned actions and the
`packageManager` version through Corepack. Install with the frozen lockfile.
Follow [CONTRIBUTING.md](../../CONTRIBUTING.md) for local checks and read the
EveryApp skill referenced in `AGENTS.md` before running its CLI.

The publisher is a separate job with write permission, restricted to the exact
upstream repository. Routine fork PRs, pushes, tags and manual packaging cannot
publish a release. Build jobs have read-only repository permission. A review
artifact is not a published release or a deployed app.

## Import updates and approve a release

1. Record the upstream commit and compare it with the maintained branch. Import
   changes through a PR, explicitly reviewing dependencies, tracker behaviour,
   identity and permission handling, public share routes and migrations.
2. Require passing CI and packaging for the reviewed candidate. Inspect the
   artifact's `SOURCE_COMMIT` and run `sha256sum --check SHA256SUMS` after download.
   Retain the run URL, commit and archive hash with the review decision. A checksum
   establishes file integrity; it does not replace source review or provenance.
3. Use signed commits and the repository's branch and tag rules. Keep workflow
   changes visible for explicit maintainer review.
4. Before publishing an EmpireMind release, review a deliberate owned release
   process with an immutable tag, matching checksums and a retained previous
   artifact. This commissioning change does not introduce that publisher.
5. Approve installation separately after an authorised gateway check confirms
   compatibility, settings, data backup and restoration. Preserve the deployed
   `MAIN_SECRET` through its approved secret reference; replacing it changes the
   key used to sign pagination cursors. A previous archive does not by itself
   reverse a schema migration.

Keep account identifiers, secret values, customer data and operational evidence
in private operational records, outside this public repository.
