# Nomi

**Automatic, invisible snapshots for your Git working tree.**

Nomi runs quietly in the background, monitoring your Git repositories and periodically capturing your uncommitted edits into dedicated side branches. It never touches your `HEAD`, active branch, or staged index. When a mistake, bad refactor, or crash wipes out hours of progress, you simply roll back to a Nomi snapshot and pick up where you left off.

Relying on editor undo (`Ctrl+Z`) only protects one file at a time—and vanishes the moment an app crashes. Nomi treats your entire repository as a single timeline, giving you repo-wide recovery points from minutes or hours ago without cluttering your normal Git workflow.

## Quick Start

### 1. Start the background daemon
Launch Nomi from any directory. Appending `&` pushes it into the background so your shell stays free (alternatively, run `nomi serve` in a dedicated terminal pane):

```bash
nomi serve &
```

### 2. Register repositories to monitor
Move into each repository you want protected and tell Nomi to start tracking it:

```bash
cd path/to/your/repo
nomi watch
```

> **Tip:** To register all existing Git repositories under your home directory at once:
> ```bash
> find ~ -type d -name .git -prune | xargs -I= sh -c "cd =/..; nomi watch"
> ```

### 3. Code as usual
Keep editing files without staging or committing. Whenever you want to inspect the safety snapshots Nomi has created, run:

```bash
git log --all
```

For every real commit you make, Nomi maintains a parallel branch and logs your work-in-progress there without interfering with your working directory.

### 4. Stop the daemon
To shut down the running background process from any directory:

```bash
nomi kill
```

## Recovering Lost Work

Snapshot branches follow the format `nomi/<commit-hash>`. To print the branch currently tracking your working tree:

```bash
echo "nomi/$(git rev-parse HEAD)"
```

Use `git log` or `tig` to browse the snapshots and copy the hash of the state you want to restore (`$THE_HASH`). Then run:

```bash
# Discard current working tree changes (or run `git stash` first to be safe)
git reset HEAD --hard

# Restore files from
