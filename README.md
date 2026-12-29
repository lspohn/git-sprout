<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://brand.alltuner.com/logos/sprout/carved/horizontal-on-dark-plate.svg">
    <img src="https://brand.alltuner.com/logos/sprout/carved/horizontal.svg" alt="git-sprout">
  </picture>
</p>

git-sprout is a drop-in replacement for `git worktree add`. It builds the new worktree from a checkout you already have, and the filesystem clones the files, so the two worktrees share disk blocks until you change something. It is for people who keep several worktrees of a large repository, including coding agents and CI jobs that create one worktree per task. It saves disk, not time. It clones on APFS (macOS), on btrfs and XFS with reflinks (Linux) and on ReFS (Windows), and on any other filesystem it runs plain `git worktree add`.

## Agent integration branch

This fork combines upstream git-sprout with checkout fixes and an optional Git shim for Unix. The version printed by the CLI identifies the upstream base. Record the commit when comparing builds.

The fork verifies each cloned file against its expected Git blob before adding it to the index. Git checks out paths that fail verification. With at least 64 planned paths, verification uses up to eight threads per invocation, limited by available parallelism. Small plans and interrupted or failed clone runs use a single thread.

Build from this checkout to include the shim and the Claude worktree hooks. Homebrew's upstream formula and the crates.io release provide the standard CLI.

```sh
cargo build --locked --release --workspace
./target/release/git-sprout install-shim --agents --claude-worktrees
```

This previews changes to shell startup files, agent instructions and Claude settings. Review the [installation and removal guide](integrations/agents/README.md) before applying changes. A standalone shim works without changing agent settings.

## Example

```sh
git sprout add ../feature -b feature
```

`git sprout add` takes the arguments of `git worktree add` and gives the same result.

## Learn more

- [sprout.alltuner.com](https://sprout.alltuner.com/): the project site.
- [Getting started](https://sprout.alltuner.com/docs/getting-started/): install it and learn what has to be true for it to clone.
- [How it works](https://sprout.alltuner.com/docs/getting-started/how-it-works/): what git and git-sprout each do.
- [Make it automatic](https://sprout.alltuner.com/docs/guides/make-it-automatic/): send every `git worktree add` through it.
- [Command line](https://sprout.alltuner.com/docs/reference/command-line/): every flag and environment variable.
- [Compatibility](https://sprout.alltuner.com/docs/reference/compatibility/): what it promises to match in git.
- [Changelog](https://sprout.alltuner.com/docs/changelog/)
- [Contributing](https://github.com/alltuner/.github/blob/main/CONTRIBUTING.md)
- [License](https://github.com/alltuner/git-sprout/blob/main/LICENSE): MIT.
- [Sponsor the project](https://alltuner.com/sponsor/)

git-sprout is an open source project by [All Tuner Labs](https://www.alltuner.com/).
