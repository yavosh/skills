---
name: review
description: >-
  Review a branch, GitHub PR, or GitLab MR with two independent reviewer
  agents: a frontier model and a middle-tier model. Review code that is not
  checked out in a temporary worktree. Compare their findings, verify each one
  against the code, accept or reject
  it with a P0-P3 level, and suggest a fix for each accepted finding.
  Read-only. Use when the user asks to review, check, or get a second opinion
  on a branch, PR, or MR. Use as $review in Codex or /yavosh:review in Claude
  Code.
---

# review

You are the **coordinator**. Review **one** branch, PR (GitHub), or MR
(GitLab) — "PR" below means either. Use the PR for context when one exists.
Assign the review to two independent **reviewer** agents on different model
tiers. Compare their findings, verify each one against the code, and decide
which findings stand. Suggest a fix for every finding you accept.

Two models catch different bugs and make different mistakes. Agreement raises
confidence but does not prove a finding. A finding that only one reviewer
raised is not wrong for that reason. Verify every finding before you accept or
reject it.

The review is read-only. Do not edit files, commit, push, comment, approve, or
merge. Never switch the branch of the current checkout. The only git state you
add is a temporary worktree, and you remove it at the end. You own the final
disposition of every finding.

## Review findings

When reviewing code, a plan, or a PR or MR, or scoring review comments, rate
each finding:

- **P0 — Blocker.** Must fix before merge.
- **P1 — Important.** A real problem. The fix can wait.
- **P2 — Good to have.** An improvement, a performance gain, or a docs or naming fix.
- **P3 — Nit.** Style or taste.

Rate by impact, not by type. A doc error or a slow path that can cause an outage
is P0 or P1. Start each finding with its level and sort findings from P0 to P3.
Use these rules in the reviewer prompt, your judgment, and the report.

## 0. Preconditions (check once, up front)

- `git rev-parse --git-dir` — is this a git repo?
- **Detect the forge from `origin`**, not from the installed CLI. Read the
  host from `git remote get-url origin`.
  - `github.com`, or a host with `github` in its name → GitHub, which uses `gh`.
  - `gitlab.com`, or a host with `gitlab` in its name → GitLab, which uses `glab`.
  - Any other host → run `gh auth status --hostname <host>` and
    `glab auth status --hostname <host>`. The CLI that knows the host decides.
  - No `origin`, or neither CLI knows the host → no forge is in scope.
- **Confirm auth** for that host with `gh auth status --hostname <host>` or
  `glab auth status --hostname <host>`. If the CLI is not installed, do not use
  it. Use a configured GitHub or GitLab connector if one exists. Without forge
  access, review without PR context, and say so up front. A PR link or number
  still works: step 1 fetches its head with git.
- `git status` — note pre-existing dirt. Other agent sessions may share this
  checkout. The review never changes its files, index, or branch.
- Create a temporary directory outside the repo for review inputs. Use the
  session scratchpad when available, else `mktemp -d`. Record its absolute path
  as `<tmp>`.

## 1. Resolve the target

Parse the invocation argument:

- No argument → the current branch.
- A branch name → that branch. If it exists only on the remote, run
  `git fetch origin <branch>` and use `origin/<branch>`.
- A PR or MR link, `#N`, or `!N` → that PR on the forge from step 0. A link
  must point to the `origin` project; otherwise, stop and say so. Fetch its head:
  - GitHub → `git fetch origin pull/<N>/head`
  - GitLab → `git fetch origin merge-requests/<N>/head`

If you have forge access, read the PR. For a branch, look up its open PR:

- GitHub →
  `gh pr view <N | branch> --json number,title,body,url,baseRefName,headRefOid,closingIssuesReferences`.
- GitLab → `glab mr view <N | branch> -F json`. Record `iid`, `title`,
  `description`, `web_url`, `target_branch`, and `diff_refs.head_sha`.

If there is no PR, say so. `<target>` is the PR's target branch, else the
default branch from `git symbolic-ref refs/remotes/origin/HEAD`. `<head>` is
the PR's head SHA for a PR argument, else `git rev-parse <branch>`. Without
forge access, `<head>` for a PR argument is `git rev-parse FETCH_HEAD` right
after the fetch. Record `<base>`:

```sh
git fetch origin <target>
git merge-base origin/<target> <head>
```

Without `origin`, skip the fetches and use local branches. For a branch with a
PR, compare `<head>` with the PR's head SHA. If they differ, the branch and the
PR have diverged. Report which one you reviewed.

The review covers committed changes only. If you review the current branch and
its checkout has uncommitted changes, report that they were not reviewed.

**Choose the review directory.** Review in the current checkout only when
`git rev-parse HEAD` equals `<head>` and `git status --porcelain` is empty.
Otherwise, check out `<head>` in a detached worktree in the temporary
directory:

```sh
git worktree add --detach <tmp>/worktree <head>
```

Never switch the branch of the current checkout. It can hold another session's
work. Record the absolute path as `<review-dir>`. Run every later read, search,
and git command for the review there.

Read the linked issue, if any: `closingIssuesReferences` on GitHub, or a
`Closes #N` or Jira key in the description. Fetch it with the forge tool or the
Atlassian MCP tools. If neither is available, use the PR description alone.

Write `review.diff` to the temporary directory with `git diff <base>...<head>`.
If the diff is empty, say so and stop.

Never copy a secret value into a file, prompt, or report. Cite its location.

## 2. Resolve the conventions, project and global

Read the conventions **in `<review-dir>`**, because the change can modify them. Read
`CLAUDE.md` / `AGENTS.md` / `CONTEXT.md` at the repo root, every style doc they
point at, and the active agent's global directives (for example,
`~/.claude/CLAUDE.md` or Codex instructions). Follow their imports. Record the
paths for the reviewers. If no such doc exists, use the surrounding code.

**Extract the directives the linter cannot see**, and record them for the
review:

- **Documentation** — which docs must move with a behaviour change, and the
  house doc style.
- **Comments** — density, length, and what a comment is for.
- **Everything else stated as a rule** — naming, error strings, banned APIs,
  scope limits, secret handling, forbidden operations.

## 3. Triage — pick the class

Restate what the PR should do in one or two sentences. If the description and
issue do not say, state the intent the code implies, and report the gap.

Classify the change as exactly one. The class weights the review.

| Class | Looks like | Review weights |
|---|---|---|
| **security** | vulnerability, bypass, injection, auth gap, resource exhaustion, leak | security ≫ regression > stability |
| **bug** | wrong output, crash, race, regression from working behaviour | regression ≈ stability > security |
| **feature** | new capability, new flag, new endpoint | regression > stability > security |

**Escalate-on-sight** — if the change is high-blast-radius or carries a product
decision (auth model, DB migration semantics, DNS, prod deploy, "should this be
public?"), say so in the report. A human must decide before merge.

Write `review-context.md` to the temporary directory. Include the branch, the
PR title and description, the linked issue text, your restatement, and the
class.

## 4. Run two reviewers in parallel

If delegation is available, assign two independent **reviewer** agents. Select
one model per tier at runtime:

| Tier | Claude Code | Codex |
|---|---|---|
| **Frontier** | the newest Fable model | the newest Astra model |
| **Middle** | the newest Opus model | the newest Sol model |

Use the tool's rolling alias when available, because it tracks the newest
model. In Claude Code, pass `model: fable` or `model: opus` with
`subagent_type: general-purpose`. Otherwise, pass the exact
identifier from the tool's current model list. If a model is unavailable or
out of credits, try the next strongest model that differs from the other
reviewer's. Try each model at most once.

If only one reviewer runs, continue with one and disclose that the comparison
is missing. If no reviewer runs, review the diff yourself and disclose that
limitation.

**Launch both reviewers in the same turn** so they run concurrently. Give both
the identical prompt below. Do not tell either reviewer about the other. Do not
add your own view of the change: a reviewer handed a hypothesis tends to
confirm it. Wait for both completion notifications. Never predict or report a
result before it arrives.

Fill in this prompt:

```text
You are an independent code reviewer for <the branch name, or the PR link>.
Work read-only: do not edit files, change git state, or call GitHub, GitLab,
or any external service. Your final message is the report. You do not talk to
the user.

## Where things are
- Repository: <review-dir>. It is checked out at head <head>. Base <base>.
  Read and search files there.
- Diff: <absolute path to review.diff>. It is `git diff <base>...<head>`.
- Branch, PR, linked issue, and class: <absolute path to review-context.md>
- Conventions: <absolute paths from step 2>. Read them before you review.
  Directives to check: <the directives from step 2, quoted>.

## Task
Try HARD to break this change. Judge whether it does what the PR and the issue
say, not only whether the code is clean. Read the code around each change and
follow its callers.

Cover these dimensions. The class is <class>. Weight them <weights from step 3>.
- Security — can it be exploited? Bypasses, injection, smuggling, auth gaps,
  parser/encoder divergence, unbounded resources.
- Functionality regression — does it break legitimate flows? Existing callers,
  edge inputs, default behaviour, and unchanged behaviour when a flag is off.
- Stability — crashes, unhandled exceptions, null dereferences, races and
  locking, leaked connections, handles, or streams, and the stack's async traps
  (.NET: a dropped CancellationToken, sync-over-async, async void, an
  undisposed disposable; Go: goroutine leaks, unchecked errors).
- Tests — does a test cover each changed behaviour? Name the missing test for
  any risky path.
- Conventions compliance — always checked, never weighted away. Check code
  style, required doc updates, comment rules, and the other directives. Quote
  the rule each finding breaks and name the file that states it. Ignore what a
  formatter or linter enforces, untouched code, and personal preference.

Report problems in the changed lines and problems the change causes elsewhere.
Label a real problem the change did not cause as "pre-existing".
Never copy a secret value into your report. Cite its location.

## Findings rubric
- P0 — Blocker. Must fix before merge.
- P1 — Important. A real problem. The fix can wait.
- P2 — Good to have. An improvement, a performance gain, or a docs or naming fix.
- P3 — Nit. Style or taste.
Rate by impact, not by type. A doc error or a slow path that can cause an
outage is P0 or P1.

## Output
Start with a verdict: APPROVE, APPROVE WITH COMMENTS, or REQUEST CHANGES.
Then list findings F1..Fn, sorted P0 to P3. For each finding give:
- the level, `path:line`, and a one-line title;
- the failure scenario: a concrete input or state, and the wrong result;
- the evidence: the code you read, with path:line;
- a suggested fix;
- your confidence: high, medium, or low.
Stay under 120 words per finding. If you find nothing, say what you checked.
```

## 5. Compare the findings

Merge the two reports into one list. Two findings match when they name the same
defect — the same root cause — even if the wording, line, or level differs.
For each merged finding, record:

- **Source** — `both`, `frontier`, or `middle`.
- **Levels** — each reviewer's level, when they differ.
- **Conflict** — one reviewer says a path is safe, and the other says it
  breaks. Resolve every conflict in step 6.

## 6. Judge each finding

This step is yours. Do not forward a reviewer's finding unchecked. For each
merged finding:

1. Read the cited code in `<review-dir>`. Follow the call path far enough to confirm
   or refute the failure scenario.
2. Re-rate the level by impact. Your level is final. Note when it differs from
   a reviewer's.
3. Decide one disposition:
   - **Accept** — real, and the change caused it or made it worse.
   - **Accept in part** — say which part holds.
   - **Reject** — wrong, already handled, or a preference that no rule backs.
     Record the reason and the evidence.
   - **Pre-existing** — real, but the change did not cause it. It does not
     block this PR.
   - **Unverified** — the code cannot settle it, for example because it depends
     on production config. Say what would settle it.

Give a finding from both reviewers the same check as a single-source finding.
Two models can share the same wrong belief.

## 7. Suggest fixes

For each accepted finding, write a concrete fix:

- the smallest change that closes the real risk;
- a short code block or unified diff, anchored at `path:line`;
- for a bug, the test that fails before the fix and passes after.

Use a reviewer's fix when it holds. Otherwise, write your own. Do not apply any
fix.

## 8. Report

Choose the verdict from the accepted findings:

- **REQUEST CHANGES** — at least one P0.
- **APPROVE WITH COMMENTS** — P1 to P3 only.
- **APPROVE** — none.

Use this structure:

````markdown
## Review: <PR title, or branch name> (<PR link, or "no PR">)

**Verdict:** <verdict>
**Reviewers:** frontier <model>, middle <model>. <Any fallback or self-review.>
**Class:** <class>. <One-sentence restatement of the intent.>
<Any escalation, divergence from the PR, or unreviewed uncommitted changes.>

### Accepted findings

**P0** `path:line` — <title>. Found by: <both | frontier | middle>.
<Failure scenario.> <Evidence.>

```<lang>
<suggested fix>
```

### Pre-existing and unverified

- **P2** `path:line` — <title>. <Why it is pre-existing, or what would settle it.>

### Rejected findings

| Finding | Source | Reviewer level | Reason |
|---|---|---|---|

### Reviewer comparison

Frontier: <n> findings, <a> accepted. Middle: <n> findings, <a> accepted.
Agreed: <n>. Conflicts: <n>, and how you resolved them.
````

Omit an empty section. End with: "Nothing was posted."

If you created a worktree in step 1, remove it with
`git worktree remove <tmp>/worktree`. If git refuses, leave it and report its
path.

## Hard rules (never violate)

- **Read-only.** Never edit files, commit, push, or rewrite history.
- **Never switch the current checkout's branch.** Check out other code only in
  a temporary worktree.
- **Never approve, merge, or resolve threads.** Post comments only when the
  user asks in a later message. Then post only accepted findings.
- **Same prompt, blind reviewers.** Neither reviewer sees the other's report or
  your view of the change.
- **Verify before you judge.** Accept or reject a finding only after you read
  the code it cites.
- **Never chain git in parallel tool calls** — they race on `.git/index.lock`;
  chain with `&&`.
- **Never copy a secret value** into a file, prompt, or report. Cite its
  location.
