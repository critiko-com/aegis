# Aegis plugin

The `aegis` skill for your coding agent. It drives the `aegis` command on an app you own: whether one test account can read another's data, then a fix, a recheck and the passing check saved as a regression test. The command sends every request and makes every judgement; the skill is plain text that tells your agent how to run it.

Tested with `aegis 0.4.0`, skill version 2. The skill checks the installed command with `aegis skill-status 2` before anything else and stops when the two do not match.

## 1. Install the aegis command

```bash
curl -fsSL https://critiko.com/aegis/install.sh | sh
```

On macOS you can use Homebrew instead:

```bash
brew install critiko-com/tap/aegis
```

The script installs to `/usr/local/bin` when it may write there, otherwise to `~/.local/bin`, and tells you when that directory is not on your `PATH`. `aegis --version` prints the installed version.

Then approve this machine once:

```bash
aegis init --browser
```

It opens an approval page, where your invite approves this device, and saves this device's key. Keys come by invite for now.

## 2. Add the plugin to your tool

### Claude Code

```text
/plugin marketplace add critiko-com/aegis
/plugin install aegis@critiko
```

Or from a terminal: `claude plugin marketplace add critiko-com/aegis`, then `claude plugin install aegis@critiko`.

### Codex

```bash
codex plugin marketplace add critiko-com/aegis
codex plugin add aegis@critiko
```

Start a new Codex task afterwards.

### Cursor

Not yet tried in Cursor; these steps follow Cursor's plugin documentation. In Cursor, open Customize, choose to add plugins from a GitHub repository, give it `https://github.com/critiko-com/aegis`, and install `aegis` for your user or your project. A team admin can instead import the repository as a team marketplace (Dashboard, Plugins & MCPs, New marketplace, Import from a repository).

To try it from a local copy: copy `plugins/aegis/` to `~/.cursor/plugins/local/aegis/` and reload the window.

### Antigravity

```bash
agy plugin install https://github.com/critiko-com/aegis/tree/main/plugins/aegis
```

Antigravity loads it on the next turn. This was tried from a local copy (`agy plugin install <copy>/plugins/aegis`); the GitHub address form follows Antigravity's documentation.

## 3. Check your app

In your app's repository, tell your agent:

```text
Check my app with Aegis.
```

The agent starts with `aegis app-check`, which reads the routes of the current commit and builds the plan. Before anything is sent, you confirm the plan yourself on the approval page; the agent cannot confirm for you. You need:

- an https address of a staging or local copy of the app that you own (never production unless you name it),
- two test accounts in a file outside the repository that only you can read,
- an allowlist file with the hosts you allow.

The agent asks for what is missing. The skill tells it never to open the accounts file, never to send a request to your app itself, and never to confirm a plan for you; those are instructions to the agent, not a boundary it cannot cross.

## What is in this repository

| Path | What it is |
|---|---|
| `plugins/aegis/skills/aegis/` | The skill: `SKILL.md` and its `references/` |
| `LICENSE` | MIT |
| `plugins/aegis/.claude-plugin/`, `.codex-plugin/`, `.cursor-plugin/`, `.antigravity-plugin/` | The plugin's manifest for each tool |
| `.claude-plugin/`, `.agents/plugins/`, `.cursor-plugin/` | The catalog each tool reads when you add this repository |

Only check apps you own.

## License

MIT, see [LICENSE](LICENSE). The license covers this plugin (the skill text and the manifests), not the `aegis` command.
