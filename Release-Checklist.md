# Instructions for a new `pliron` release

* Ensure `cargo-release` is installed. (To install it, run `cargo install cargo-release`).
* Do the following on a clean workspace after ensuring that CI succeeds.

## Version Bump
 - `cargo release version minor --workspace`: This is for bumping the minor version and updating all intra-workspace dependencies to the new version. For example `pliron` should depend on the new version of `pliron-derive`, `pliron-llvm` should depend on the new version of `pliron` etc. This command will only show what will happen, but will not make any changes. It's a dry run.
 - `cargo release version minor --workspace --execute`: Actually make the changes as seen in the previous step.
 - `git diff`: Validate all changes.
 - `git add .`: Stage all changes.
 - `git commit -m "Bump version to v<MAJOR>.<MINOR>.<PATCH>`
 - `git push origin master`

## Tag a new release on GitHub with Release Notes
  - Go to https://github.com/pliron-org/pliron/compare/ and compare `master` with the most recent release.
  - With previous release notes as a template, compose release notes for the current release.
  - Go to https://github.com/pliron-org/pliron/releases/new and draft a new release. Release are titled and tagged as `v<MAJOR>.<MINOR>.<PATCH>`.

## Publish on `crates.io`
  - `cargo publish --workspace -n`: Dry run (`-n`) for publishing the workspace.
  - `cargo publish --workspace`: Done.