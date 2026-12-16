# When `aegis` is not on PATH

Tell the Owner, in a few lines, then stop. Do not run the install or `aegis init` yourself: both are the Owner's.

1. Install the command with one line:

   ```bash
   curl -fsSL https://critiko.com/aegis/install.sh | sh
   ```

   On macOS, `brew install critiko-com/tap/aegis` does the same.
2. The script puts `aegis` in `/usr/local/bin` when it may write there, otherwise in `~/.local/bin`, and prints `add <DIR> to PATH` when that directory is not on PATH. Then add it for the shell in use and open a new terminal:

| Shell | Line to add | File |
|---|---|---|
| zsh | `export PATH="$HOME/.local/bin:$PATH"` | `~/.zshrc` |
| bash | `export PATH="$HOME/.local/bin:$PATH"` | `~/.bashrc` (`~/.bash_profile` on macOS) |
| fish | `fish_add_path $HOME/.local/bin` | run once |

3. `aegis --version` prints the installed version.
4. Once on this machine, `aegis init --browser`: it opens the approval page, where the invite the Owner was sent approves this device, and saves this device's key. Keys come by invite for now.

When you cannot tell which shell the Owner uses, give the zsh and bash rows. Do not edit those files yourself.

## When a command cannot read the key

A command that stops with `the Worker's token file could not be read` and `nothing was sent or stored` runs on a machine that has no key yet. Give the Owner step 4 and stop; when they say it is done, run the same command again.
