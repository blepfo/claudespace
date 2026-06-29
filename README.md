# claudespace

A single-window tmux workspace for running multiple [Claude Code](https://docs.anthropic.com/en/docs/claude-code) instances in parallel using git worktrees.

```
┌──────────────┬───────────────┬────────────────┐
│ claude       │ claude        │ claude         │
│ (worktree 1) │ (worktree 2)  │ (worktree 3)  │
├──────────────┼───────────────┼────────────────┤
│ shell        │ shell         │ shell          │
│ (worktree 1) │ (worktree 2)  │ (worktree 3)  │
└──────────────┴───────────────┴────────────────┘
```

Each column is a git worktree with a Claude Code instance on top and a shell below. Columns can be added, hidden, and deleted independently.

Worktrees are stored at `~/.claude-worktrees/<repo>/`, which is the same location Claude Desktop uses — so worktrees created by either tool appear in both.

## Prerequisites

- [tmux](https://github.com/tmux/tmux) (3.1+)
- [git](https://git-scm.com/)
- [Claude Code CLI](https://docs.anthropic.com/en/docs/claude-code)

## Installation

Clone the repo and symlink the script onto your `$PATH`:

```bash
git clone https://github.com/blepfo/claudespace.git
ln -sf "$(pwd)/claudespace/claudespace" ~/.local/bin/claudespace
```

Or, for a standalone install without cloning (no Slack bridge support):

```bash
curl -o ~/.local/bin/claudespace https://raw.githubusercontent.com/blepfo/claudespace/main/claudespace
chmod +x ~/.local/bin/claudespace
```

### tmux config (optional)

Copy the recommended tmux config for claudespace (mouse support, vi-mode, larger scrollback, active pane highlighting):

```bash
cp "$(dirname "$(which claudespace)")/../.tmux.conf" ~/.tmux.conf
```

Or directly from the repo:

```bash
curl -o ~/.tmux.conf https://raw.githubusercontent.com/blepfo/claudespace/main/.tmux.conf
```

### Tab completion

Add to your `~/.bashrc` or `~/.zshrc`:

```bash
eval "$(claudespace completions)"
```

## Usage

### Start a session

```bash
cd your-repo
claudespace init
```

This creates a tmux session and attaches to it. From here, add worktree columns.

### Add a worktree column

```bash
claudespace add feature-x          # branch from HEAD
claudespace add bugfix develop      # branch from develop
```

Creates a git worktree, opens Claude Code in the top pane, and a shell in the bottom pane. If the worktree already exists (e.g., previously hidden), it reuses it.

### Hide a column

```bash
claudespace hide feature-x
```

Kills the tmux panes but keeps the worktree on disk. You can re-add it later with `claudespace add feature-x`.

### Delete a column

```bash
claudespace delete feature-x
```

Kills panes, removes the git worktree, and deletes the branch. Prompts for confirmation.

### Deploy a worktree to a branch

From a worktree's shell pane:

```bash
claudespace deploy develop       # rebase onto develop and fast-forward merge
claudespace deploy main          # rebase onto main instead
```

Auto-detects the current worktree from your working directory. Rebases the worktree's branch on top of the target, then fast-forward merges it. Refuses to run if the worktree has uncommitted changes. Does not push automatically — prints the push command for you to run.

### Move a column

```bash
claudespace move left    # Swap current column with the one to its left
claudespace move right   # Swap current column with the one to its right
```

Wraps around at the edges. Works from any pane in the column.

### Rename a column

```bash
claudespace rename my-feature
```

Re-tags the current column's panes to `claude:my-feature` and `shell:my-feature`. Useful after manually splitting a pane or to correct a column's identity.

### Slack bridge

Optionally connect claudespace to Slack — each pane gets a thread, Claude's notifications appear there, and you can reply in the thread to send input back to the pane. Requires a one-time Slack app setup. See [`.projects/slack-bridge/README.md`](.projects/slack-bridge/README.md) for full instructions.

```bash
cd claude-slack-bridge
cp .env.example .env     # fill in Slack tokens
npm install

claudespace slack        # start the bridge in a tmux window
claudespace slack stop   # stop it
```

The bridge is fully optional — if it's not running, everything else works normally.

### Other commands

```bash
claudespace balance     # Rebuild the column grid (self-healing)
claudespace list        # Show active columns
claudespace attach      # Reattach to the session
claudespace kill        # Kill the tmux session
```

Running `add`, `hide`, `delete`, or `deploy` without a name shows available worktrees as suggestions.

### Recovering a messed-up grid

`claudespace balance` rebuilds the grid into clean `claude`-on-top / `shell`-on-bottom
columns and is the one command to run whenever the layout gets disturbed. It:

- **Adopts manually-created panes** — if you accidentally close a shell (e.g. `Ctrl+D`)
  and split a new pane in with `prefix + "`, balance recognizes it as that column's shell.
- **Recreates missing shells** — a column left with only its `claude` pane gets a fresh
  shell split in below it, so you never have to split-then-rebalance by hand.
- **Pairs by column then name** — robust to duplicate column names and to tmux layouts
  that scatter panes (it warns if two columns share a name).
- **Respawns dead panes** — with `remain-on-exit` on (set by `init`), an accidental
  `Ctrl+D` leaves the shell pane as a recoverable "dead" placeholder instead of collapsing
  the layout; balance brings it back to life.

The recommended `.tmux.conf` also unbinds `prefix + Space` (tmux's `next-layout`), which
otherwise scrambles the grid and is easy to hit by accident.

## .worktreeinclude

Create a `.worktreeinclude` file in your repo root to list gitignored files that should be copied into new worktrees (e.g., `.env`, `local_data/`). One pattern per line, comments with `#`.

```
# .worktreeinclude
.env
.env.local
local_data/
```

This replicates what Claude Desktop does automatically when creating worktrees.

## Configuration

| Environment Variable | Default | Description |
|---|---|---|
| `CSPACE_SESSION` | `claudespace` | tmux session name |
| `CSPACE_WT_DIR` | `~/.claude-worktrees/<repo>` | Worktree parent directory |

## How it works

- Each worktree column is a pair of tmux panes (claude + shell) arranged vertically within a column.
- Panes are tracked using tmux user-defined options (`@cspace`), which are immune to applications overwriting pane titles.
- When adding columns beyond the first, claudespace restructures the tmux pane tree (break shell panes out, add the column, rejoin) to ensure proper side-by-side layout.
- Moving columns uses geometry-based detection (pane x/y positions) rather than tags, so it works reliably even with manually created panes.
