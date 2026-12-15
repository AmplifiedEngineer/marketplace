# marketplace

> **Renamed.** The GitHub organization was `pragmatic-engineer`. It is now `amplifiedengineer`. The marketplace was renamed too. It is now `amplifiedengineer`. The plugin id `playbook@pragmatic-engineer` is now `playbook@amplifiedengineer`.
>
> An install you already have on the old id keeps working. It keeps updating until you move. New installs use the new id.
>
> To move, update the `playbook` binary first. The next release after v0.41.0 is the first that knows both ids. v0.41.0 and older know only the old name. Then run these commands:
>
> ```sh
> claude plugin uninstall playbook@pragmatic-engineer
> claude plugin marketplace remove pragmatic-engineer
> claude plugin marketplace add amplifiedengineer/marketplace
> claude plugin install playbook@amplifiedengineer
> ```
>
> Removing the old marketplace deletes the old plugin's cache and plugin data. Your playbook data in `~/.config/playbook` stays.
>
> If the retired hooks plugin is still installed, run `claude plugin uninstall playbook-hooks@pragmatic-engineer`.

The `amplifiedengineer` plugin marketplace for Claude Code and Codex. Claude Code lists two plugins:

- `playbook` lives in [amplifiedengineer/playbook](https://github.com/amplifiedengineer/playbook) under `plugins/playbook`, next to the `playbook` binary.
- `ae` lives in [amplifiedengineer/skills](https://github.com/amplifiedengineer/skills) under `plugins/ae`. It holds Agent Skills for Claude Code and Codex.

Codex lists `ae` only. Playbook reaches Codex through `playbook skills sync`, not through a plugin.

This repository holds only the listings and the checks on them.

The listing needs Claude Code 2.1.77 or later, which serves `git-subdir` plugins from a monorepo without cache collisions. With git older than 2.39 (for example Ubuntu 22.04), use Claude Code 2.1.288 or later.

## Install a plugin

```sh
claude plugin marketplace add amplifiedengineer/marketplace
claude plugin install playbook@amplifiedengineer
claude plugin install ae@amplifiedengineer
```

Install one or both. If you already added the marketplace, run only the install line. Each plugin works on its own. The `playbook` binary is optional, and it adds hooks and a launcher to the `playbook` plugin only.

Codex:

```sh
codex plugin marketplace add amplifiedengineer/marketplace
codex plugin add ae@amplifiedengineer
```

If you added `amplifiedengineer/skills` as a Codex marketplace before, run `codex plugin marketplace remove amplifiedengineer` first. Both have the same name.

## Install the binary

Homebrew first:

```sh
brew install amplifiedengineer/tap/playbook
playbook setup
```

Homebrew 6.0.0 and later asks you to trust non-official taps. Installing a fully qualified name, as above, trusts only that formula.

The install records that trust, so a later `brew upgrade playbook` works by short name. To install by short name without the full name first, run `brew tap amplifiedengineer/tap`, then `brew trust --formula amplifiedengineer/tap/playbook`. For `pbtop`, trust `amplifiedengineer/tap/pbtop`.

The broader option is `brew trust amplifiedengineer/tap`. It covers every current and future formula in the tap.

Run `brew trust` to list what you trust. Run `brew untrust <target>` to remove an entry, with `--formula` for a formula.

Or use the install script. It checks the SHA256 checksum of the release binary:

```sh
curl -fsSL https://raw.githubusercontent.com/amplifiedengineer/playbook/main/install.sh | bash
playbook setup
```

The full install guide is in the [playbook repository](https://github.com/amplifiedengineer/playbook/blob/main/docs/guides/00-install.md).

## Check the listing

```sh
shell/check-marketplace.sh
```

Set `OFFLINE=1` to skip the lookup of the plugin manifest. For what it checks, how releases move the pin and how to roll back, see [docs/how-the-listing-works.md](docs/how-the-listing-works.md).

## History

The plugin once lived here. Its history stays readable in this repository, up to the release `playbook` 0.27.2.

## License

Apache-2.0. See `LICENSE` and `NOTICE`.
