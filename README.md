# github-workflows
An internal repository for storing the most up-to-date Github Actions workflows that are commonly used across our repositories.

## Workflows

All workflows are reusable (`workflow_call`) and are referenced from other repositories as
`sybila/github-workflows/.github/workflows/<file>@<ref>`:

 - [`rust-build-and-check.yml`](.github/workflows/rust-build-and-check.yml) and
   [`rust-z3-build-and-check.yml`](.github/workflows/rust-z3-build-and-check.yml): build, test and lint a Rust crate
   (the Z3 variant also installs Z3). On pull requests with formatting issues, they can also push a `cargo fmt` fix to
   the pull request branch when the caller passes the optional `FORMAT_PUSH_TOKEN` secret (see the `fmt-fix` job).
 - [`rust-release-and-publish.yml`](.github/workflows/rust-release-and-publish.yml) and
   [`rust-z3-release-and-publish.yml`](.github/workflows/rust-z3-release-and-publish.yml): publish a Rust crate to
   crates.io and generate release notes.
 - [`pr-review.yml`](.github/workflows/pr-review.yml): answer PR-Agent `/review`, `/describe`, `/improve` and `/ask`
   pull request comments using OpenRouter or the Sybila and e-INFRA CZ model endpoints. The header of the file shows
   how to call it and how to choose a model in a comment.
