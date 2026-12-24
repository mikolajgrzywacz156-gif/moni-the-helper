Nomi
Automatic, invisible snapshots for your Git working tree.

Nomi runs quietly in the background, monitoring your Git repositories and periodically capturing your uncommitted edits into dedicated side branches. It never touches your HEAD, active branch, or staged index. When a mistake, bad refactor, or crash wipes out hours of progress, you simply roll back to a Nomi snapshot and pick up where you left off.

Relying on editor undo (Ctrl+Z) only protects one file at a time—and vanishes the moment an app crashes. Nomi treats your entire repository as a single timeline, giving you repo-wide recovery points from minutes or hours ago without cluttering your normal Git workflow.

Quick Start
1. Start the background daemon
Launch Nomi from any directory. Appending & pushes it into the background so your shell stays free (alternatively, run nomi serve in a dedicated terminal pane):

Bash
nomi serve &
2. Register repositories to monitor
Move into each repository you want protected and tell Nomi to start tracking it:

Bash
cd path/to/your/repo
nomi watch
Tip: To register all existing Git repositories under your home directory at once:

Bash
find ~ -type d -name .git -prune | xargs -I= sh -c "cd =/..; nomi watch"
3. Code as usual
Keep editing files without staging or committing. Whenever you want to inspect the safety snapshots Nomi has created, run:

Bash
git log --all
For every real commit you make, Nomi maintains a parallel branch and logs your work-in-progress there without interfering with your working directory.

4. Stop the daemon
To shut down the running background process from any directory:

Bash
nomi kill
Recovering Lost Work
Snapshot branches follow the format nomi/<commit-hash>. To print the branch currently tracking your working tree:

Bash
echo "nomi/$(git rev-parse HEAD)"
Use git log or tig to browse the snapshots and copy the hash of the state you want to restore ($THE_HASH). Then run:

Bash
# Discard current working tree changes (or run `git stash` first to be safe)
git reset HEAD --hard

# Restore files from the snapshot commit
git checkout $THE_HASH

# Re-align HEAD back to master while keeping the recovered edits uncommitted
git checkout -b temp-branch
git reset master
git checkout master
git branch -D temp-branch
Installation
Cargo (Rust)
With Cargo installed:

Bash
# Latest release
cargo install nomi

# Latest development version from GitHub
cargo install --git https://github.com/tkellogg/nomi
Build from Source (Linux / macOS)
Install Rust (e.g., brew install rustup && brew install rust).

Clone and enter the repository:

Bash
git clone https://github.com/tkellogg/nomi.git
cd nomi
Install locally:

Bash
cargo install --path .
(If Cargo fails to fetch dependencies, retry with CARGO_NET_GIT_FETCH_WITH_CLI=true cargo install --path ..)

macOS (Homebrew)
Installs Nomi and configures a launchctl background service automatically:

Bash
brew install nomi
Windows
Install Rust via rustup-init.

Clone the repository and navigate into it:

Bash
git clone https://github.com/tkellogg/nomi.git
cd nomi
Build and install:

Bash
cargo install --path .
(Use CARGO_NET_GIT_FETCH_WITH_CLI=true cargo install --path . if dependency fetching fails.)

Arch Linux (AUR)
Bash
paru -S nomi-git
Nix / NixOS
Run pre-compiled binaries:

Bash
nix shell nixpkgs#nomi
Run the latest development build via flake:

Bash
nix run github:tkellogg/nomi
Open a development shell:

Bash
nix develop github:tkellogg/nomi
FAQ
Is Nomi safe for daily use?

Yes. It relies on libgit2 under the hood to write commits and has been used in production since January 1, 2022 without major issues.

How frequently does it snapshot my files?

Roughly every 5 seconds. Its internal loop pauses for 5 seconds between scans, so actual intervals will be slightly longer when processing large repositories or heavy workloads.

Created by Tim Kellogg.
