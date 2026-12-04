# dotfiles — Agent Guidelines

chezmoi source for the Macs. `.chezmoiroot` points at `home/`, so only that folder reaches `$HOME`.
Everything else (this file, `install.sh`, `packages/`) stays in the repo.

The repo is public: hosts, addresses, emails and employer names come from 1Password, never from a
file here. CI enforces this with the `FORBIDDEN_PATTERNS` secret.

## The `dotfiles` command

`home/dot_local/bin/executable_dotfiles` is what is typed day to day: `dotfiles install`
(`chezmoi apply`), `dotfiles upgrade` and `dotfiles status`.

- **It stays a thin wrapper.** Each tool prints straight to the terminal; never filter, truncate or
  redirect its output. Install logic belongs in the `.chezmoiscripts` steps, not here.
- **Three subcommands, no more.** Rarer jobs are typed as chezmoi commands.
- **Applying never upgrades.** The steps keep `--no-upgrade`; upgrades happen only in
  `dotfiles upgrade`.
- **`dotfiles upgrade` upgrades everything Homebrew offers,** self-updating apps included (Homebrew 7's
  default for a plain `brew upgrade`). Do not set `HOMEBREW_NO_UPGRADE_AUTO_UPDATES_CASKS` and do
  not pass `--greedy`.
- **Hints printed to the user name `dotfiles install`,** not `chezmoi apply`, except where chezmoi
  failed before it could write the command.

## Releasing

semantic-release cuts versions from conventional commits on `main`; follow the global `releasing`
skill, with these differences:

- **The workflow is `CI`, not `Release`.** The `Release` job runs after both `Verify` jobs pass, so
  watch with `gh run list --workflow CI`.
- **The major version is the target macOS major.** `.releaserc.json` turns a breaking change into a
  minor bump, so automation never leaves the current major. For a new macOS, tag `<major>.0.0` by
  hand on `main`, push the tag and create its GitHub release; later releases continue from it.
- **`feat!:` and `fix!:` count as breaking.** The default parser ignores the `!` and cuts nothing, so
  `parserOpts` in `.releaserc.json` adds it. Keep it in both plugins.
- **Tags have no `v` prefix**, and a release adds no commit to `main`.

Before pushing, `sh -n install.sh` must pass. CI does the rest.

Post-release step: `dotfiles install` with 1Password unlocked, to bring this Mac up to the release.
Fresh installs clone `main`, so they do not depend on a release.
