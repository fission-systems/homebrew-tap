# Homebrew tap for Fission

```bash
brew install fission-systems/tap/fission-cli
```

This installs `fission_cli` and its resources (Sleigh processor specifications
and signatures) under the Homebrew prefix. The binary finds them on its own.

`Formula/fission-cli.rb` is generated for each release by
[Fission's CD workflow](https://github.com/fission-systems/Fission/blob/main/.github/workflows/cd.yml)
from the release's archive checksums and attached to the release.
[`update-formula.yml`](.github/workflows/update-formula.yml) copies it here.
Before it commits, it checks that the release is published and final, that
its tag points at the commit its `release.json` names, that the formula
matches its checksum and version, that every archive URL and SHA-256 in it is
the release's own (against `SHA256SUMS`), and that `brew install` and
`brew test` pass on macOS arm64, macOS x86-64 and Linux. It never moves the
tap to an older version. Do not edit the formula by hand.

Fission's *Release downstream* workflow runs it as soon as a release is
published; the hourly schedule is the recovery path. By hand: Actions ->
Update formula -> Run workflow (`dry_run` checks and install-tests without
committing). To roll back, revert the formula commit and disable the
workflow until the release is fixed, or the schedule moves it forward again.

The formula is `fission-cli`, not `fission`: Homebrew already has an unrelated
cask with that name.

Project: <https://github.com/fission-systems/Fission>
