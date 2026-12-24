# Nested operations directories

Keep the Git root and the operations directory separate. A project can keep its
operations files under `custom/ops/` alongside its other local changes. Passing
`--root custom` loses the Git root that task numbering and ignore checks need.

## Find the operations directory

Use `tasks.py init --dir custom/ops` to create a new directory. Resolve the path
from the Git root even when the command runs in a subdirectory. Existing parents
are fine. An existing destination must already hold the marker.

Every command looks for `.ops-tasks` in the same order in each checkout.

1. Check Git's list of tracked markers. A sparse checkout contains only selected
   paths. If an omitted marker could win or tie, report its path and stop.
2. Prefer a marked `ops/`, then the first marked top-level folder in name order.
3. Otherwise include untracked markers outside ignored paths. Use the
   shallowest nested marker. Stop on a tie. Outside Git, search one level at a time.

Stop if an untracked marker would hide a tracked one, even at the top level.
A local copy could give two worktrees the same task number or supply the
wrong environment files.

During a move from `ops/` to `infra/`, the Git index may still list the old
marker. Allow the move when the old marker is absent from disk, Git included
it in the checkout and another top-level folder has a regular marker file.
A symbolic link at the old path or its parent cannot qualify as a move.
Stop before selecting a nested example in place of a missing top-level marker.

Check the paths on disk. Skip symbolic links, Git metadata and other checkouts.
Stop if Git reports a read warning, even if it exits successfully. Check the
marker and library paths against the Git index before writing. A submodule
can look like an empty folder after Git removes its working files. Before
listing environment files, `link-env` must check each marker against the
index of its own checkout. Either checkout could have a submodule at that path.

## Use the full path

Scan `custom/ops/tasks/` on disk and in Git for task numbers. Keep the lock in
the clone's common Git directory. Stop on symbolic links along the path to
`tasks/` in any worktree. A link can hide tasks or lead to another project.
Before creating a task, check whether Git ignores the planned `TODO.md` or
`PLAN.md`. An ignore rule can hide them even when Git tracks the marker.
A sparse checkout can separately exclude the new task folder from staging.

Write missing ignore rules relative to the repository root. Recognize existing
rules such as `/ops/tasks/*/out/` and `/ops/.env*` in `custom/.gitignore`.
Check that Git applies both rules and that it ignores each task's output
folder. If another rule overrides a root rule, report the conflict. Running
`init` again must not append duplicate rules.
