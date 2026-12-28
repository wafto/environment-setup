# environment-setup

Scripts and config to set up or update my macOS development machine.

## Install

```bash
git clone https://github.com/wafto/environment-setup ~/environment-setup
cd ~/environment-setup
./bin/install
```

The repo can live anywhere; the scripts resolve their own location.

## What gets installed

See [docs/specification.md](docs/specification.md). It is the source of truth: everything the
scripts do should be listed there, and undecided items are tracked as open questions.

## Install manually

These apps are not in the Brewfile; download and install them from their vendors:

- [Zed](https://zed.dev/download)
- [Visual Studio Code](https://code.visualstudio.com/download)
- [Claude](https://claude.ai/download)
- [ChatGPT](https://openai.com/chatgpt/download/)
- [Docker Desktop](https://www.docker.com/products/docker-desktop/)
- [DBngin](https://dbngin.com)
- [Postman](https://www.postman.com/downloads/)
- [Figma](https://www.figma.com/downloads/)
- [Obsidian](https://obsidian.md/download)
- [Slack](https://slack.com/downloads/mac)
- [WhatsApp](https://www.whatsapp.com/download)
- [Google Chrome](https://www.google.com/chrome/)
- [AppCleaner](https://freemacsoft.net/appcleaner/)
- [The Unarchiver](https://theunarchiver.com)
- [VLC](https://www.videolan.org/vlc/)
- [Tailscale](https://tailscale.com/download/mac)

Install Zed and VS Code before running `./bin/install` (or re-run it afterwards) so their
config gets linked and the VS Code extensions get installed. For VS Code, run
"Shell Command: Install 'code' command in PATH" from the command palette first.

## AI commit messages

`gcai` generates a Conventional Commits message from staged changes, then lets you
commit, edit, regenerate, or quit. The installer installs both provider CLIs
(`claude` and `codex`); authenticate the provider you choose before using it.

```zsh
gcai                            # Claude
gcai --provider openai           # OpenAI via Codex CLI (codex is also accepted)
gcai --provider openai -y        # generate and commit without review
COMMIT_MODEL=haiku gcai          # choose a model for this invocation
gcai 'fix: handle empty input'   # exact message, no AI
```

To make OpenAI your default, add `export COMMIT_PROVIDER=openai` to your shell
configuration. `--provider claude` overrides that default for one invocation.
`COMMIT_MODEL` selects a model supported by the chosen provider; when unset,
Claude uses `haiku` and Codex uses its configured default. `COMMIT_MAX_BYTES`
limits the diff sent to either provider (default: 60000).
Provider logs are hidden to keep the terminal clean. Run `COMMIT_DEBUG=1 gcai`
to show them when troubleshooting.

## Layout

- `bin/` — `install`, plus helpers `xdebug` and `exclude-from-spotlight` (`update` planned)
- `config/` — `Brewfile`, oh-my-posh theme, Ghostty, Zed and VS Code config
- `home/` — dotfiles: `.zshrc`, `.gitconfig` and `.global-gitignore` are symlinked into `~`;
  `.zshrc` sources `.exports`, `.aliases` and `.functions` from the repo
- `macos/` — macOS defaults
- `docs/` — specification
