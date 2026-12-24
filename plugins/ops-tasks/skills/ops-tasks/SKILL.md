---
name: ops-tasks
description: Create, plan, run and record infrastructure operations tasks kept as NN-slug/ folders under an operations directory (ops/ by default) with TODO.md (problem and ideas), PLAN.md (checked steps with exact commands and before/after checks) and scripts/ (numbered helpers with offline --test). Use it whenever the user starts a new operations task, asks for a plan or runbook, wants to tick or record a step that was done, adds or changes a helper script in a task folder, asks for the status of the tasks, or wants the task folders checked or brought into shape, even when they do not name the skill. Do not use it for a standalone script, playbook or configuration file that is not part of an operations task being created or maintained.
---

# Operations tasks

Each operations task lives in one folder with the same three parts.

```
<ops-dir>/
  .ops-tasks           empty marker: this folder holds tasks/ and the .env* files
  .env                 settings and credentials of the default connection, when it uses an env file; created by the user, git-ignored
  tasks/
    NN-slug/
      TODO.md          problem, ideas, status
      PLAN.md          steps with exact commands, checks and results
      scripts/         optional: exists once the task has a helper
        NN-verb-object.sh          helper, numbered by creation order in this task; a remote helper runs on a remote system
        tests/NN-verb-object.json  offline test cases for the helper
        tests/testdata/            fake fixtures for the tests
      out/             captured state, one folder per run (git-ignored)
    lib/               installed from this skill's assets/lib/ by `tasks.py init`; edit the skill, not this copy
      stubtest.py      shared offline test runner for the helpers
      with_timeout.sh  shared time limit for one command and every process it starts
```

- `<ops-dir>` is the path from the Git root to the folder with `.ops-tasks`. Prefer a marked `ops/`, then the first marked top-level folder in name order. Otherwise use the shallowest nested marker among tracked files and untracked files that Git does not ignore. Skip symbolic links, Git metadata and other checkouts.
- Stop on a tie between nested markers or when an untracked marker hides a tracked one. Show the user the conflicting paths. If a sparse checkout omits a marker that could win or tie, include its folder in the checkout before continuing.
- A missing tracked top-level marker blocks fallback to a nested folder. During a move between top-level folders, the old marker must be absent and the new marker must be a regular file. A symbolic link at the old marker or its parent blocks the move.
- For a new nested folder, run `tasks.py init --dir custom/ops`. Use the full path the user requested. Omit `--root` so Git finds the checkout root. Once the marker exists, all commands find it automatically.
- Parent folders may exist. If the destination exists without a marker, `init` stops because the folder may belong to the project. Ask the user whether to use a new folder (`init --dir <path>`) or mark the existing one. Never create the marker in an existing folder without the user's confirmation.
- The env files are `<ops-dir>/.env*`, all git-ignored. Each helper's Connections entry names the one it loads. In a worktree they are links to the main checkout's files (see Worktrees).

- `NN` is two digits: one above every number the scan in Task numbers finds. `slug` is lowercase words joined by hyphens.
- Create each task with `tasks.py new <slug> --title "<Title>"`. If Git ignores the planned `TODO.md` or `PLAN.md`, resolve the ignore rule before retrying. In a sparse checkout, include `<ops-dir>/tasks/` so Git can stage the new files.
- Resolve `scripts/tasks.py` from the directory containing this loaded `SKILL.md`. Run it directly by its absolute path. Quote the path in shell commands. Keep the working directory in the user's repo so it finds the right git root. In command examples, `tasks.py` means that absolute path; it is not a command on `PATH`. Never save the installed skill path in repo files: it changes with every plugin version.
- Write in the style that the user's and the repo's instructions set, such as `CLAUDE.md` and `AGENTS.md`.

## TODO.md: the problem and the ideas

TODO.md stays short. It answers "what is wrong, and what could we do". Facts and procedures go to PLAN.md; a TODO.md that grows commands has turned into a runbook again.

Required, in this order:

1. `# Title`
2. `Status: <open | planned | in progress | done | dropped> (since YYYY-MM-DD)`. This line is the authoritative task status. Change it when the state changes.
3. `Deadline: YYYY-MM-DD` or `Deadline: none`, and `Plan: [PLAN.md](PLAN.md)`.
4. `## Problem`: 2 to 5 sentences. What is wrong, what it affects, and by when it must be fixed.
5. `## Ideas`: one line per idea with its trade-off, marked **Chosen**, **Rejected: reason**, or **Open**. Keep ideas that were rejected; they explain the plan.
6. `## Links` (optional): related tasks, tickets, documents.

Template: [assets/TODO.md](assets/TODO.md).

## PLAN.md: the steps

PLAN.md is the working record. Someone else must be able to run it, and to see afterwards what was done.

Required headings: `## Goal`, `## Stop conditions`, `## Rollback`, `## Log`. Usually also `## Facts`, `## Connections`, `## Steps` and `## Not used`. Template: [assets/PLAN.md](assets/PLAN.md).

- **Facts:** the current value of each fact the steps rely on, with when it was checked (date, time, zone), how, and when to check it again. Older values move to the Log. Before resuming a paused task or entering a change window, re-check the facts the next steps rely on.
- **Goal:** a goal that must hold over time ("stays below X") names a finite acceptance period and who monitors it afterwards.
- **Connections:** one row per resource the task uses: a system it reads or changes, a repo it reads facts from or changes, a pipeline it runs or checks. Columns: `ID | Kind | Target | Settings and credentials from | Allowed actions`.
  - **Kind:** `system`, `repo` or `pipeline`. A pipeline gets a row only when the task runs or checks it.
  - **Target:** the exact identity: host, API URL or cluster context; the hosting project (`gitlab.com/group/app`); for a pipeline, its project, job and environment.
  - **Local checkout:** name a clone on the operator's machine by an env variable, one per repo (`APP_REPO`), never by an absolute path: the path differs per machine. Set the variable in `<ops-dir>/.env*` and name that file in "Settings and credentials from". In commands, write `"${APP_REPO:?set APP_REPO in <ops-dir>/.env}"`, so an unset variable stops the command; with an empty value, `git -C ""` runs in the current folder and reads the wrong repo.
  - **SSH alias:** when an alias in the operator's `~/.ssh/config` sets the host, user and key, write `~/.ssh/config, alias <name>` in "Settings and credentials from". That connection needs no env file. The target check reads `ssh -G <name>` with the same options as the helper's `ssh` calls, fails when that read fails, and compares the `hostname` line exactly with the Target. When the Target also names a port or user, compare the `port` and `user` lines too.
  - **Allowed actions:** what the user authorized, with scope: `read`, `push branch ops/NN-slug`, `open MR`, `merge to main`, `run deploy-prod for <revision>`. The row records authorization; it does not grant it, and broader credentials do not widen it. A system that may only be read cannot be changed through a repo or pipeline either.
  - **Managed systems:** a table with at least one real row (an ID that does not start with `<`) needs exactly one line after it, in the Connections section, that starts with `Managed systems:` at the beginning of the line: `Managed systems: <answer>`. A plan has one Connections section. For each system whose state a repo declares, the answer names which repo declares which part and which pipeline applies it. Write `none` when you established that no such system is involved, and `unknown` when that is not established yet. Start the answer with words: `lint` reads a value that starts with `<` as the unfilled template. In the plan of a done or dropped task that never recorded the answer, write `unknown` with the date you added the line; do not reconstruct it. Record unknowns and investigate read-only; do not run dependent changes until the owner and the route are known.
  - **Uses:** a step whose target is easy to confuse (several resources, terminal switches, direct commands, GUI actions) names its IDs on a line under its heading: `Uses: staging`. It helps the operator; it is not a safety check.

### Steps

Number steps `N.M`: `N` is the phase, `M` the step in it; never renumber a step that ran. Keep all steps under `## Steps`, or, for a long plan, replace it with `## Phase N: <title>` sections, each opening with one line on when it runs and what it needs (window, downtime, gate). Inside `## Phase N`, step IDs start with `N.`.

For a step that changes infrastructure, use three parts:

- **Before** (read-only): the exact commands that show the current state, and the expected result.
- **Do:** each action as a checkbox, with the exact command and a short comment per line. Mark commands that cannot be undone. Some commands only start a job that keeps running after they return, for example a clone or a backup. Word such a box as what you did ("Start the clone task"), tick it when the job was accepted, and let the After check confirm that the job finished and succeeded.
- **After** (read-only: no infrastructure change; local evidence files and read-only sessions are fine): the exact commands that show the new state, the expected result, and one box `- [ ] After check passed.` with the step's Result under it.

A decision, a phone call or a ticket needs one checkbox and an acceptance check. A GUI action that changes something is a changing step: Before, Do with the exact click path (**Menu → Item → Button**), After.

Shell is bash everywhere. Each terminal starts with `bash` before its first block, and plan code blocks are fenced as `bash`; other content names its language (`text`, `ini`). Put anything longer than a few commands into a helper. A hidden prompt is `read -rsp 'Password: ' VAR; echo`.

Commands must be finite. Bound how often a wait polls, and make the check after it fail with a message, so the next command does not run on a bad state:

```bash
for i in $(seq 1 30); do govc vm.info vm1 | grep -q poweredOff && break; sleep 10; done   # 30 polls, 10 s apart
govc vm.info vm1 | grep -q poweredOff || { echo "STOP: vm1 is still on after 30 polls"; false; }

for i in $(seq 1 30); do curl -fsS --max-time 10 https://app.example.test/health >/dev/null && break; sleep 10; done  # each call ≤ 10 s: ≤ 10 min
curl -fsS --max-time 10 https://app.example.test/health >/dev/null || { echo "STOP: app not healthy after 30 attempts"; false; }
```

Chain the next command with `&&`, or say to run the next block only when no `STOP` was printed. This bounds the polling. Each call is bounded only if the tool has its own limit (`curl --max-time`); otherwise the operator stops a hung call with Ctrl-C. Say so in the plan. For a hard limit, use a helper with `with_timeout`; do not source a bash library into the interactive shell.

Handle the expected non-zero exits on purpose: `grep` without a match exits 1, and `diff` exits 1 when files differ. Say what that exit means next to the command. A check for absence must fail when the read fails: capture the output first (`out=$(cmd) && ! grep -q X <<<"$out"`), never pipe a failing read into `grep`.

### Ticking and recording

- Tick an action box when the action ran without error. Tick **After check passed** only when the After check passed, and put the Result under it: `Result (YYYY-MM-DD): <measured values>`. A changing step is complete only when that box is ticked; a read-only or decision step, when its acceptance check is met.
- If the After check fails, keep the ticked actions, leave the After box open, write the outcome under it, and add a Log entry. Before re-running an action, check the current state; an open box alone is no reason to retry.
- Do not repeat a Result in the Log.
- Move an alternative or optional step that was not run to `## Not used`, with the date, the reason and its step ID. Checkboxes there do not count.

### Repos and pipelines

- **Evidence:** a fact from a repo records the repo ID, the full commit SHA, the file path and what it shows, read from that commit (`git -C "${APP_REPO:?set APP_REPO in <ops-dir>/.env}" show <sha>:<path>`), not from the working tree. Label uncommitted content as working-tree evidence. Pin submodules, CI includes and artifacts when they affect the conclusion. A repo shows what is declared, not what is deployed: compare it with the deployed revision and the live values before planning a change, and check again before applying.
- **Read access** must not modify the checkout or its git metadata: use `git show`, `git log` and `git ls-tree`, or a temporary independent clone. `git fetch`, `git worktree add` and running the repo's scripts or CI each need their own allowed action.
- **Change path:** pushing, opening or merging an MR, and running a pipeline job are changing steps. Find the real trigger in the CI rules first (push, MR, merge, tag, schedule, manual job), and check the base and inputs before the action that can apply. Each After checks its action's own result: the remote ref for a push, the MR for opening one, the merged revision and what it triggers for a merge. A green pipeline alone is not enough: check that the intended deployment job, including downstream jobs, ran successfully for the expected revision or artifact and environment, then check the system. Results record the applicable revision, MR, pipeline and job IDs, artifact digest and environment.
- **Direct change to a managed system** (for example in an incident): name its scope and time, which automation is held (including queued or running jobs), who resumes it, and how repo and live state are reconciled. Holding or resuming automation must be within the authorized scope.

### When facts change outside the plan

- Record the change in the Log: date, measured values, the exact commands. Mark any explanation "inference, not confirmed" unless the owner (named, dated) or logs confirm it.
- Update Facts to the new value. Write "corrected" when the old value was wrong, "superseded" when the system changed. Never rewrite completed Results or baselines.
- A step whose existing acceptance criteria are now verified gets its After box ticked, with a Result citing the Log entry; its unrun actions move to `## Not used`. An action that became unnecessary without that proof is recorded as "no longer needed because …". Failed or partial actions stay where they are.
- Stop only the changing actions that depend on an unexplained change to the target's identity, data integrity, ownership of an operation in progress, capacity assumptions or a usable rollback. Write the failed precondition and the evidence needed to clear it. Read-only work continues.
- A check that cannot run means "unknown", not "unchanged". Keep external deadlines; withdraw forecasts that no longer hold, with their assumptions.
- Tell the user the facts. Ask for a new go-ahead only when the authorized scope or a step's gate requires it.

### One task or two

Start a new task for a separate deliverable with its own completion criteria, or for follow-up work that would keep the current goal open. A different owner, approval, schedule or rollback is a signal, not a reason. To split: create the task with `tasks.py new` (status `open`, no inherited deadline), move only work that has not started, leave a redirect at each moved step ID and an entry in `## Not used`, record the old-to-new step mapping in the new plan, and link both TODOs.

### Stop conditions, Rollback, Log

- **Stop conditions:** states in which the work must not start or must stop, each with a command that checks it.
- **Rollback:** for each changing step, how to undo it. Say plainly when a step cannot be undone, and name the step ID. A revert MR changes the source; it does not by itself prove that deployed state, data, schema, credentials or artifacts were restored. Verify the recovery; when rollback is impossible, name the recovery or forward-fix route.
- **Log:** dated entries only for deviations, failed attempts, and events that span steps. Refer to step IDs.

## scripts/: helpers

Write a helper when a command sequence repeats (for example the same state check before and after a change), or when it needs parsing, a guard, or a test. A one-line command used once stays in PLAN.md.

Rules, and why:

- **Bash only:** `NN-verb-object.sh`, numbered by creation order within the task, first line `#!/usr/bin/env bash`, run directly so the shebang picks the shell. Use `jq` for JSON and `awk` or `sed` for text. Link the helper from every step that uses it.
- **Header:** `Purpose:`, `Usage:`, `Effect:` (`read-only` or `changes: ...`), `Runs on:`, `Connection:` (the Connections IDs, comma-separated, or `none`) and `Exit:` codes. Template: [assets/script.sh](assets/script.sh).
- **Paths:** the template sets `HERE` to the helper's own folder and `LIB` to `<ops-dir>/tasks/lib`, found relative to `HERE`. Use `"$LIB/..."` for the shared files and paths relative to `$HERE` for the rest, never a path from the repo root.
- **Connection:** a helper reads settings only from the source its Connections entry names. The env file `<ops-dir>/.env`, loaded through `${OPS_ENV_FILE:-$HERE/../../../.env}`, holds the default connection; a helper for another connection must not load it, because it would override that connection's settings. Every loader keeps the form `${OPS_ENV_FILE:-<path>}`: the tests set `OPS_ENV_FILE` to a fake file, so a hard-coded path would read the real one. A helper whose connection needs an env file must stop when the file is missing or unreadable; the template's unconditional `source` under `set -euo pipefail` does that.
- **Secrets:** never in `<ops-dir>/tasks/` (plans, helpers, tests, `out/`). They live in the env file or the password manager named in Connections. Read a typed secret with a hidden prompt; never print it, and never pass it as a command-line argument when the tool has another input (environment variable, standard input, file). A tool that only takes it as an argument is a documented exception: say so in the plan; other local processes can see the argument while the command runs. Never print an env file or show its values; to see what it holds, list the variable names only (`sed 's/=.*/=<redacted>/' <ops-dir>/.env`). For CI variables, record names, owning project or group, credential identity, and protection and environment scope, never values. Check that the intended job can use them without dumping variable APIs, env files or job logs; masking is not a guarantee.
- **Target:** before any call, check that the helper talks to the system named in its Connections entry, and exit 2 if not. Compare the parsed identifier exactly (host, context, account), never as a substring: `api.example.com.evil.net` contains `api.example.com`. Never print the rejected value. The template shows checks for a URL, an SSH host, an SSH alias and a Kubernetes context. For a repo: the git root, the hosting project against the allowed remote forms (SSH and HTTPS of the same project; another project, such as a fork, only with its own ID for that action) and the full commit; for a push, also the push URL (`git remote get-url --push --all`) and the branch, compared without printing URLs. For a pipeline: the project, job, source revision or artifact, environment or account, and relevant non-secret inputs.
- **`--test` first:** handle `--test` before loading credentials or any setup.
- **Dry run by default:** a helper that changes anything prints the exact target and action and changes nothing unless given `--apply`. During `--apply` it checks the preconditions again. Unknown flags exit 2. A dry run can still open sessions or write local files; it only promises no infrastructure change.
- **Finite:** a time limit on every network call (`source "$LIB/with_timeout.sh"`, then `with_timeout <tool> ...`, or the tool's own limit such as `curl --max-time`), bounded retries, a non-zero exit on failure, and a printed next step after a failure. Give network calls no stdin (`</dev/null`): a tool that reads it can swallow a typed secret or a loop's list. `with_timeout` kills the command's whole process group, keeps piped input, and returns 124 on timeout. `set -euo pipefail` is a start, not the error handling.
- **Loops:** read a list on its own descriptor (`while read -r x <&3; do ...; done 3<<<"$list"`), so a command inside the loop cannot eat the list.
- **Diagnostics:** a read-only checker runs every section, prints `ERROR: ...` for each failed read, and exits 1 at the end if anything failed. A value that was read and is bad (for example health `red`) is data, not a failed read.
- **Evidence:** write captured state to a new folder per run, `<ops-dir>/tasks/NN-slug/out/$(date +%Y%m%dT%H%M%S)/`. Set it once per session and reuse it for before/after files.
- **No hidden network paths:** never call a network tool by absolute path (`/usr/bin/curl`) and never use `/dev/tcp`; both bypass the test stubs, and `lint` rejects them.

### Remote helpers

A remote helper runs on a system from `## Connections` (a server, VM or container), not on the operator's machine. Write one when a step needs several commands, parsing or a guard on that system. A single command stays an `ssh` line in PLAN.md or in a local helper.

The helper rules above apply, with these differences. Template: [assets/remote-script.sh](assets/remote-script.sh).

- **Header:** `Runs on: remote: <ID> (<OS, bash version, user>)`, where `<ID>` is the Connections ID of the system it runs on. `Connection:` lists the same ID, and any system the helper calls from there.
- **Self-contained:** the remote system has no `<ops-dir>/tasks/lib/` and no env file. A remote helper sources nothing, does not call `with_timeout`, and needs only the tools on that system. It uses `$0` only in its `--test` branch: when bash reads the script from standard input, `$0` is `bash`.
- **One block:** everything after the header sits in one `{ ... }` block, with `{` and `}` on lines of their own. Bash reads the whole block before it runs any of it. A cut-off transfer runs nothing, and no command reads the rest of the script as its input. Inside the block, the template keeps the code in `main` and ends with `main "$@"` and `exit`.
- **`--test` on the operator's machine only:** the branch finds `stubtest.py` through the helper's own path in the task folder. Anywhere else, it says where to run the tests and exits 2.
- **Tools:** at the start, check with `command -v` that every tool the helper calls exists, and exit 2 with the name of the missing one.
- **Target:** before any other command, compare `uname -n` exactly with the host names written in the helper, and exit 2 if none matches. `uname -n` reads the local name; `hostname -f` can hang on a DNS lookup.
- **Finite:** call each command that can hang (service and package managers, mounts, network calls) through the template's `run`: `timeout` from GNU coreutils, with no stdin. `TIMEOUT` must stay above 0, because `timeout 0` means no limit. Stopping the local `ssh` does not stop the helper on the remote system; only its own limits do.
- **Settings and secrets:** settings come as arguments. A remote helper gets no secret from the operator's machine, neither as an argument nor as an environment variable. When it needs a credential, it reads it on the remote system, from the source its Connections entry names.
- **Evidence:** the helper prints what it found and writes no evidence files on the remote system. The plan step or the local helper that runs it saves the output under `out/`.
- **Portable options:** the tests run the local tools of the operator's machine (BSD versions on macOS), and the remote system usually has the GNU versions. Use options that both accept (not `sed -i`, `date -d` or `grep -P`). When the helper needs a version-specific option, stub that tool in the tests.

Run a remote helper by sending the file to bash on the remote system, which keeps no copy. The command sends the file as it is in the working tree, so commit the helper first. The check sends it only when the file is in `HEAD` and has no changes since:

```bash
f=<ops-dir>/tasks/NN-slug/scripts/03-restart-app.sh
if git cat-file -e "HEAD:./$f" && git diff --quiet HEAD -- "$f"; then
  ssh -o BatchMode=yes -o ConnectTimeout=10 web01.example.test 'bash -s -- --apply' < "$f"
else
  echo "STOP: $f is not committed as it is"
fi
```

- Write `'sudo bash -s -- --apply'` when the helper needs root.
- Do not use `ssh -n` here: the script reaches bash on standard input.
- A local helper that runs a remote helper, for example on several systems, uses `with_timeout ssh -o BatchMode=yes -o ConnectTimeout=10 "$host" 'bash -s -- --apply' < "$HERE/03-restart-app.sh"`. Its tests stub `ssh`; the remote helper's own tests cover what runs on the remote system.
- Copy the file to the remote system only when it must run without the session, for example from cron or a systemd timer. The plan then records its path there, and Rollback says how to remove it.

### Testing helpers

Every helper supports `--test`. It runs offline self-tests, prints one `PASS <case>` or `FAIL <case>: <reason>` line per case, and exits non-zero if any case fails.

A helper's `--test` runs `<ops-dir>/tasks/lib/stubtest.py`: it runs the real helper once per case from `scripts/tests/<helper>.json`, with a fake env file, stubbed commands that record every call, and no other network tools on `PATH`. It is a controlled test environment, not a network sandbox. The environment rules and the tests file format are in the runner's header ([assets/lib/stubtest.py](assets/lib/stubtest.py)).

Cover these cases, scaled by the kind of helper:

| Helper | Required cases |
|---|---|
| read-only | success with parsed output; each read failure on its own (one case per failing source); malformed or missing data; authentication failure; wrong target, including look-alike hosts; timeout; no changing call in any case (`calls_absent_regex`) |
| changing | the read-only cases, plus: dry run makes zero changing calls; `--apply` makes exactly the expected calls (`calls`); failed precondition; partial failure |
| remote | the cases above for a read-only or changing helper, plus: wrong system, including a look-alike name (`web01.test.invalid.evil`); a missing tool |

A remote helper's tests run on the operator's machine, like every helper's. They stub `uname` and each tool the helper calls on the remote system, `timeout` included. A `timeout` stub receives the wrapped command as its arguments, so its rules match that command: `{"args_regex": " systemctl is-active app$", "stdout": "active\n"}`. A rule with `"exit": 124` simulates a command that hit its time limit.

Fixtures must use fake names, addresses and credentials (`*.test.invalid`, `not-a-real-password`).

To change the shared library: edit `plugins/ops-tasks/skills/ops-tasks/assets/lib/` in the plugin repo `cloud-simple/ops-tasks`, not the installed copy, run its tests there (`plugins/ops-tasks/skills/ops-tasks/assets/lib/stubtest.py --test`, `plugins/ops-tasks/skills/ops-tasks/assets/lib/with_timeout.sh --test`), release the plugin, then follow Workflow step 0 in each repo.

## Task numbers

`tasks.py new` gives a new task the number one above every number this clone uses:

- the task folders on disk in every worktree of the clone;
- the committed `<ops-dir>/tasks` of every worktree's current commit, and of every local and remote-tracking branch.

It holds a lock while it scans and creates the folder, so two `new` runs in one clone get different numbers. It never fetches: run `git fetch` first to see the branches that others pushed. It does not see tags, deleted history or unpushed branches of other clones, so a number can still repeat. `lint` warns when two task folders in one tree share a number. Keep both folders: renaming one breaks links into it.

`new` refuses a slug that a task folder on disk uses. A slug that only a branch uses is allowed, and the new task gets its own number. To continue a task that exists on a branch, work on that branch; never create the task again.

`new` stops if Git fails, a tree or folder is unreadable, a symbolic link or another checkout lies on the path to `tasks/`, or the worktree folder belongs to a different checkout. It also stops at the empty mount point of an unmounted disk. For a worktree whose folder is missing:

- **Locked:** `new` stops, because the disk may only be unmounted. Lock every worktree on a removable or network disk: `git worktree lock --reason "<disk>" <path>`. Unlock it with `git worktree unlock <path>` before you remove it.
- **Not locked:** `new` warns and scans only the worktree's last commit, so the numbers and slugs of its uncommitted tasks can be reused. Reconnect the disk if the worktree is still needed. Run `git worktree prune` only after confirming that the worktree is gone for good.

In a git repo, `new`, `link-env`, `lint` and `status --all-worktrees` need Git 2.36 or later and stop with an error on an older Git. In a partial clone (a clone with a promisor remote), `new` needs Git 2.45 or later, because older Git fetches missing objects while it reads them.

`new` scans the same repository-relative `<ops-dir>` path in every worktree and branch. To move `<ops-dir>`:

1. Merge every open task branch first, or rebase it onto the commit that moves `<ops-dir>`.
2. Before the next `new`, check that every active task folder is under the new path, in its branch or worktree. Include uncommitted task folders in worktrees, because a rebase does not move them. Move their `out/` evidence with them.

A task branch left in the old layout can lose its number to reuse.

## Worktrees

A git worktree is a second checkout of the same clone, on its own branch, in its own folder.

- **One task per branch.** Create the branch from the updated default branch before the task's first change. A task can have several branches over its life, one per batch of changes, but a branch never holds two tasks.
- **A worktree for parallel work.** A task gets its own worktree when another task or agent session is active in the same clone. With one task at a time, the main checkout works: check that `git status --porcelain` prints nothing, then run `git switch -c ops/<slug> origin/<default>`.
- **Next to the repo.** Put a worktree in a folder next to the repo, not inside it. A worktree inside the repo must have its path ignored by git, and must not be in the index, before anyone stages broadly (`git add -A`). `lint` in that checkout warns about both.
- **The session starts in the worktree.** The agent session that writes the task must start in the worktree. A shell `cd` does not move a running session's working folder or sandbox.
- **Lock a worktree on a removable or network disk** (see Task numbers).

### Start a task in a worktree

```bash
top=$(git rev-parse --show-toplevel) &&
wt="$(dirname "$top")/$(basename "$top")-<slug>" &&   # next to the repo, never inside it
git -C "$top" fetch origin &&
git -C "$top" worktree add -b ops/<slug> "$wt" origin/<default> &&
cd "$wt" &&
tasks.py link-env &&                                  # links the main checkout's env files
tasks.py new <slug> --title "<Title>" ||              # assigns the number
{ echo "STOP: worktree setup failed; read the output above"; false; }
```

Start the agent session in `$wt` only after this block printed no `STOP` and exited with status 0. The branch carries the slug, not the number, because `tasks.py new` assigns the number after the branch exists. When `ops/<slug>` exists already, the task may exist on that branch: resume it with `git worktree add "$wt" ops/<slug>`. Never run `new` to continue an existing task.

### Env files

A new worktree has no `<ops-dir>/.env*` files, because git does not copy ignored files. Run `tasks.py link-env` in the worktree. It links each env file of the main checkout (the first entry of `git worktree list`) that the worktree lacks, and writes nothing else.

- Create and change env files in the main checkout only. A file created in a worktree stays there and is deleted with the worktree.
- After the main checkout gets a new env file, run `tasks.py link-env` again in each worktree that needs it.
- A link shares one writable file. A write through the link changes the main checkout's file, and a credential rotation there reaches every worktree at once. A worktree is not a credential boundary, so helpers keep their exact target checks.
- `link-env` checks each marker against its checkout's Git index before listing env files. It stops if either marker lies inside a submodule or Git ignores it. The main checkout's own `<ops-dir>` holds the sources, even when its path differs from the worktree's.
- `link-env` never replaces an existing file or link, and never reads an env file. It stops in the main checkout and outside Git, when the main checkout is missing or bare, and when Git tracks or does not ignore an env file name, or cannot tell. For a missing ignore rule, run `tasks.py init` as its own change.
- In a linked worktree, `lint` warns about each env file name that is not a link to a usable file of the main checkout, and names the fix. A link must point to the main checkout's entry itself: a link straight to the file that entry points to would miss a later change of that entry.

### Continue after a merge

After an MR of the task is squash-merged, start the next batch of changes on a fresh branch from the updated default branch, for example `ops/<slug>-2`. The task folder and its PLAN.md stay. When commits were made after the merged MR's source head (the branch's last commit when the MR merged), review that range and move only those commits (`git cherry-pick <head>..<old-branch>` on the fresh branch). Never feed the squash-merged commits into a normal rebase: git replays them on top of their own squashed copy. When there are no later commits, the fresh branch is enough.

### Remove a worktree

A merged last MR alone is no reason to remove the worktree. `git worktree remove` deletes the git-ignored `out/` evidence without asking.

Choose the evidence destination before the task's final MR. The usual destination is the main checkout's `<ops-dir>/tasks/NN-slug/out/`. If the user's rules forbid writing there (another session owns the main checkout), the destination is a folder the user chooses outside all worktrees, for example `../<repo>-ops-evidence/<NN-slug>/<run>/`. Record that folder in the Log of this task's PLAN.md as part of the final MR. Do not switch or update the main checkout, and do not edit its files, to make the copy work.

Before `git worktree remove "$wt"`:

1. Check that the worktree has no uncommitted changes and no commits after the source head of its last merged MR.
2. Check that no agent session runs in the worktree.
3. List the evidence: `tasks.py status --all-worktrees` shows the `out/` run count per task. The count is what `status` could list, not proof that all evidence was found.
4. Copy each run folder to the destination. The copy creates only new run folders of this task, never overwrites a run and never follows an unexpected symbolic link at the destination.
5. Compare each copy with its source.
6. Run the checks of steps 1 and 2 again. Remove the worktree only when they still pass and every copy matches. A change in the worktree after step 1, such as a new Log entry, needs its own commit and MR first, and then the checks start over.

Unlock a locked worktree with `git worktree unlock "$wt"` before you remove it. Neither `status` nor `lint` can stop a later `git worktree remove`; these steps protect the evidence.

## Workflow

0. **First use in a repo, and after each change to `assets/lib/`:** Run `tasks.py init`. It overwrites `<ops-dir>/tasks/lib/`, lists changes and adds missing rules for `/<ops-dir>/tasks/*/out/` and `/<ops-dir>/.env*` to the root `.gitignore`. If a nested ignore rule overrides one, resolve the conflict and run `init` again. Run `tasks.py lint --run-tests`, then commit `<ops-dir>/.ops-tasks` and `<ops-dir>/tasks/lib/`. Without a marker, `init` defaults to `ops/.ops-tasks` at the Git root. Outside Git it stops with an error. When the default connection needs an env file, the user creates `<ops-dir>/.env` with its settings and credentials.
1. **New task:** `tasks.py new <slug>`. Fill in TODO.md: the problem and the ideas. Status `open`.
   - Problem, impact, deadline, owners and constraints come from the user; ask when any of them is unclear, do not guess.
   - Ideas come from your knowledge and from documentation, each with its trade-off and, where possible, a link. The user marks an idea **Chosen** or **Rejected**; until then it stays **Open**.
2. **Plan:** collect facts with read-only commands and put them, dated, in PLAN.md, each with its command. A value you could not measure is an open question, not a fact. List the Connections. Write the steps. Set status `planned`.
3. **Run:** for each step, run Before, then Do, then After. Change infrastructure only within the scope the user authorized, and honor any gate a step names. Tick each action when it ran, and the After box when the After check passed; Results and Log entries record only what the commands showed. Set status `in progress`.
4. **Close:** `done` with the date when every active checkbox is ticked; optional steps that were not run move to `## Not used`. `dropped` with the date keeps the unticked history: write the reason in the Log, and never tick a check that did not pass.
5. **Before committing:** run the checks below and fix every error.
6. **MRs (merge requests):** each MR must hold the changes of one task only, from that task's own branch (see Worktrees). When pending changes already cover several tasks, split them: one branch from the default branch and one MR per task. On each branch, run `git add <paths>`, then `git commit -- <paths>`. The `git add` is required, because `git commit -- <paths>` alone skips new files.
   - A generated or captured file goes with the task whose change produced it.
   - Shared code goes with the task that owns that code.
   - A change that belongs to no task gets its own MR.

Commands:

```bash
tasks.py init                 # install or update <ops-dir>/tasks/lib/ (overwrites it)
tasks.py init --dir custom/ops  # first init with a nested operations directory
tasks.py status               # status, deadline, run count, checkbox counts
tasks.py status --all-worktrees  # the same for every worktree of the clone
tasks.py link-env             # in a linked worktree: link the main checkout's env files
tasks.py lint                 # structure, links, secrets, helpers, lib/, env files ignored
tasks.py lint --run-tests     # also run the tests of lib/ and every helper
tasks.py --test               # the tool's own tests
```

`status` shows checkbox counts as counts, not as progress. The TODO.md status line is the status. `status --all-worktrees` lists each worktree on its own, with its branch or detached state; a missing worktree shows as `missing` or `missing (locked: <reason>)`, and a worktree whose tasks cannot be read says so; the tasks of both are unknown, not zero. RUNS is `unreadable` when `out/` cannot be listed. Branches without a worktree do not appear.

`lint` checks the shape, step IDs and After boxes, inline local links, explicit secret patterns, helper headers and shebangs, the presence of `--test`, that a remote helper sources nothing, does not call `with_timeout` and keeps its code in one `{ ... }` block, that `<ops-dir>/tasks/lib/` matches the skill, and that git ignores the env files. It warns when two task folders share a number, about a worktree that is missing or not that worktree, about a worktree inside the current checkout that git tracks or does not ignore, and, in a linked worktree, about env files that are not links to the main checkout's files. It checks the Connections table (one section, columns, an ID in every row, unique IDs, Kind), that a table with a real row has one answered `Managed systems:` line after it, that the IDs in helper `Connection:` headers and `Uses:` lines exist, and that a remote helper's `Runs on: remote:` IDs are in its `Connection:` header. It does not check reference-style links, anchors or external links. It cannot prove that no secret is present, that tests are offline and useful, that an action is authorized, that the `Managed systems:` answer is true, or that a step uses the right target; `--run-tests` runs the tests, and review does the rest.
