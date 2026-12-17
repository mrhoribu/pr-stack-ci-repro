# Missing `pull_request` workflow runs after large stacked-PR pushes: findings so far

**Status:** investigation open. This throwaway repository was used for the reproduction attempts below. It will be deleted later.
**Dates:** incident 2026-12-16; validation and reproduction 2026-12-17. All times are UTC.

## TL;DR

- In [`elanthia-online/dr-scripts`](https://github.com/elanthia-online/dr-scripts), a 35-PR **native GitHub stack** (PRs 8348–8382, stack 8383) was updated with single pushes that rewrote every branch.
  - Each time, GitHub sent a `pull_request.synchronize` webhook for every PR.
  - But GitHub Actions created **no `on: pull_request` run** for 77–91% of those events.
  - It left no failed, skipped, `startup_failure` or cancelled run, and no check suite.
  - This happened 4 times out of 4: 3 times on its own, once reproduced on purpose.
  - Pushes of ≤28 branches, or batches of 5, lost nothing (0 of 224 events).
- An independent re-check confirmed every number in the original report from live GitHub data and from git, with minor corrections (§2).
- **No documented limit explains it.** The stack docs promise CI on every PR in a stack, re-triggered after a rebase. An open issue against the `gh stack` CLI extension, [github/gh-stack#319](https://github.com/github/gh-stack/issues/319), reports the same symptom, and a maintainer acknowledged it.
- **Reproduction in this repo did not lose runs** in 3 native-stack trials (0 of 172 events), even with dr-scripts' real file tree, its commit diffs and its branch ruleset. A 4th trial, with plain PRs, lost 1 event to a genuine merge conflict created by the test setup. It did show three things:
  1. after a 35-branch push, `pull_request` runs start **68–128 s** late, stack or not, while other triggers start in 1–5 s;
  2. native stacks **chain their test-merge commits**;
  3. a PR GitHub considers conflicted loses its run with **exactly the same footprint** as the dr-scripts losses.
- What triggers the loss is still unknown. Untested candidates: an org-owned repo, existing approvals, full commit history, GitHub's server-side **Rebase stack** button, and GitHub load.

---

## 1. The original observation (dr-scripts, 2026-12-16)

Setup:
- The CI workflow, [`ci.yml`](https://github.com/elanthia-online/dr-scripts/blob/main/.github/workflows/ci.yml), runs on `pull_request` (no filters) and on `push` to `main`. It has a per-PR `concurrency` group with `cancel-in-progress`, calls a shared reusable Ruby workflow from another repository, and ends with a required `ci-gate` job. It is the repo's only `pull_request` workflow.
- CodeQL default setup is enabled.

"Events" are `synchronize` webhook deliveries. "Lost" means an event for which no CI run was ever created.

| Push | Kind | Branches (FF / non-FF) | Events | CI runs | **Lost** | PRs with no CI |
|---|---|---|---|---|---|---|
| 03:35 | local `git push` | 35 (1/34) | 67 | 13 | **54** | 23 |
| 03:59 | local | 26 (1/25) | 46 | 46 | 0 | 0 |
| 04:13 | local, empty commits | 6 (6/0) | 10 | 10 | 0 | 0 |
| 18:17 | local | 34 (0/34) | 70 | 6 | **64** | 28 |
| 18:31–18:35 | local, small batches | 28 (28/0) | 45 | 45 | 0 | 0 |
| 19:35 | local, one PR | 1 (1/0) | 1 | 1 | 0 | 0 |
| 20:51 | **GitHub "Rebase stack" button** (server-side) | 35 (0/35) | 35 | 8 | **27** | 27 |
| 21:11–21:15 | batches of ≤5 | 27 (27/0) | 42 | 42 | 0 | 0 |
| E1 21:38 | empty commit on 17 alternate PRs, 1 push | 17 (17/0) | 17 | 17 | 0 | 0 |
| E4 21:45 | empty commit on all 35, 1 push | 35 (35/0) | 69 | 58 | **11** | 0 |
| E5 22:02 | full rewrite, identical trees, 1 push | 35 (0/35) | 67 | 13 | **54** | 22 |
| E6 22:21–22:26 | same rewrite, 7 pushes of 5 | 35 (0/35) | 63 | 63 | 0 | 0 |

- E5's 22 PRs still had zero CI runs hours later.
- CodeQL started on every new head in every push.
- Every lost head has a CodeQL check suite, which is attached to `refs/pull/N/head`, but no Actions CI check suite in any state.
- The stack was merged at 00:38 on 12-17.

## 2. Validation of the original report

Three independent passes:
- live GitHub data: all 532 webhook payloads, runs for all 314 heads, check suites, workflows and the stack timeline;
- a fresh git clone, with an independent scorer and a rerun of the report's own analysis script;
- primary sources: docs, changelog, status page and issue trackers.

**Confirmed:**
- every count in the table above;
- per-PR webhook identity and before/after SHAs;
- no `cancelled` or other run on lost heads;
- no workflow change in any layer and no `[skip ci]` directive (0 of 620 commits);
- file trees unchanged by the experiment pushes;
- PR diffs unchanged by the 20:51 rebase (`patch-id` equal, 35 of 35).

**Corrections to the original report:**
- The 19:35 push was missing from its table. It lost nothing, so loss-free pushes total 0 of 224 events.
- Its rule for duplicate events ("2 deliveries when a PR's head and base move in the same push") has 12 exceptions. One-off triples also occur, and the `gh stack` issue tracker reports the same: [gh-stack#466](https://github.com/github/gh-stack/issues/466), [#628](https://github.com/github/gh-stack/issues/628).
- **E4**, the only fast-forward-only push that lost events, ran during a GitHub incident (21:05:45–21:48:33, "Docker outage", Actions runners). E1 and the 21:11 batches ran in the same window and lost nothing. A fast-forward PR (8348) also lost its run at 03:35, outside any incident.
- **The native stack already existed** before every push that day: PRs added to the stack at 00:46:30, the first push at 03:35. So the dr-scripts data has no non-stack control.
- The report rejected merge conflicts as a cause using local `git merge-tree`. Actions decides by GitHub's own **computed mergeability**, which a background job produces and which can be stale. Local git being clean doesn't show that Actions saw the PR as mergeable.
- Run creation is bimodal: runs appear within 0–7 s or after 65–126 s, with nothing above ~126 s. All lossy pushes sit in the slow mode, but so do some loss-free ones.
- Side finding: `git merge-tree --write-tree --quiet` exits 0 on some conflicted merges where the full run exits 1. This reproduces on git 2.53 and 2.54, and contradicts git's documented exit status.

## 3. Documentation, status page, prior reports

- **No documented cap applies.**
  - "More than 5,000 branches" and "more than three tags" apply only to `push`, `create` and `delete` events ([events that trigger workflows](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows)).
  - [Actions limits](https://docs.github.com/en/actions/reference/limits): 1500 trigger events per 10 s per repository, and 500 queued runs per 10 s. ~70 events per push is far below both.
- **Merge-conflict rule:** "Workflows will not run on `pull_request` activity if the pull request has a merge conflict … workflows with the `pull_request_target` event will run even if the pull request has a merge conflict." A `pull_request` run "runs the workflow file from the merge commit of the pull request".
  - Merge refs "become outdated without warning", and mergeability is computed by "a background job" ([REST pulls](https://docs.github.com/en/rest/pulls/pulls#get-a-pull-request), [git database guide](https://docs.github.com/en/rest/guides/using-the-rest-api-to-interact-with-your-git-database)).
- **Stacked PRs** ([reference](https://docs.github.com/en/pull-requests/reference/stacked-pull-requests)): workflows on `pull_request` run "for every pull request in the stack". After Rebase stack, "CI checks are re-triggered". `gh stack push` sends the whole stack "in a single atomic `git push`". No CI limitation for stacks is documented.
- **Status page:** no incident covers 03:35, 18:17, 20:51 or 22:02. A 2026-12-02 incident confirms the general failure class: "Some push and pull request events expired before Actions could process them and could not be replayed."
- **Prior reports.** These are user reports; none has an explanation from GitHub.
  - [gh-stack#319](https://github.com/github/gh-stack/issues/319), open, acknowledged by a maintainer: stale or missing `refs/pull/N/merge` on stacked PRs silently stops `pull_request` workflows while `pull_request_target` keeps running.
  - [gh-stack#548](https://github.com/github/gh-stack/issues/548): Rebase stack leaves chained or orphaned test-merge refs.
  - [community #201439](https://github.com/orgs/community/discussions/201439): a 22-PR stack stuck at `mergeable: unknown` with no runs.

## 4. Reproduction in this repository

### Setup
- **`ci.yml`** is a byte-for-byte copy of dr-scripts' workflow, including the cross-repo reusable workflow call. Its jobs fail here, but only run *creation* is measured.
- **Two control workflows:**
  - `push-control.yml`, on `push` to every non-`main` branch;
  - `prt-control.yml`, on `pull_request_target`, allowed through a repo Actions policy, since public repos block that trigger by default.
- **CodeQL default setup** is enabled.
- **A webhook with an unreachable target** records every delivery and its payload in GitHub's delivery log.
- **Each trial:**
  - rewrites every branch of a 35-PR chain bottom-up with identical file trees, and pushes once, atomically;
  - polls `refs/pull/*/{head,merge}` passively with `git ls-remote`, never with `GET /pulls`, which would start mergeability jobs;
  - after 10 minutes, scores runs per delivered event.
- Every layer edits a shared line, so a rewritten head **conflicts with its stale base** and merges cleanly onto its new base, as in dr-scripts.

### Trials
| Trial | Setup | Stale-base conflicts | Events | CI runs | **Lost** | `pull_request_target` runs | CI creation delay | Other triggers |
|---|---|---|---|---|---|---|---|---|
| S1 01:41 | native stack (PRs 1–35, stack 36), minimal files | 34/34 | 52 | 52 | **0** | 52 | 70–128 s | 1–5 s |
| S2 01:58 | S1 plus a copy of dr-scripts' `main` ruleset, `CODEOWNERS`, stack 1 commit behind `main` | 34/34 | 61 | 61 | **0** | 61 | 68–125 s | 1–4 s |
| S3 02:21 | native stack (PRs 37–71, stack 72) carrying **dr-scripts' real tree** (713 files) and the **55 commits of its 20:51 stack**, replayed with identical diffs, plus the ruleset | **20/34** (as in dr-scripts) | 59 | 59 | **0** | 59 | 68–126 s | 1–4 s |
| P1 02:33 | PRs 1–35 **unstacked** (plain chained PRs) | 34/34 | 59 | 58 | **1** (see below) | 59 | 68–126 s | 1–5 s |

### What the reproduction shows
1. **The loss did not reproduce** (0 of 172 events in the stack trials). Whatever dr-scripts had that these trials lacked is needed.
2. **The ~2-minute `pull_request` wait reproduces, in stack and plain PRs alike.** In every trial, all of them 35-branch pushes:
   - `pull_request` runs were created 68–128 s after the push;
   - `push`, `pull_request_target` and CodeQL runs started within seconds;
   - in S1, test merges for all 35 PRs had updated by ~18 s, about 50 s before the first CI run.

   dr-scripts' lossy pushes all sat in its 65–126 s slow mode.
3. **Native stacks chain their test merges.** Verified on all 35 PRs of stack 72: stacked PR *N*'s `refs/pull/N/merge` has PR *N−1*'s merge commit as its first parent, so the chain is computed in order. Unstacked PRs merge against their immediate base head. This is a stack-specific path, consistent with gh-stack#548.
4. **P1's single loss is a real conflict, and it looks identical to the dr-scripts losses.**
   - The S3 setup replaced `main`'s tree, which deleted a file that PR 1 modifies. GitHub reports PR 1 as `mergeable: false`, `dirty`, and never refreshed its merge ref.
   - PR 1 got its webhook delivery, CodeQL, `pull_request_target` and push runs, but **no CI run and no CI check suite**, with no failure recorded anywhere.
   - From outside, "dropped by the documented conflict rule" can't be told apart from the dr-scripts loss.

## 5. Working hypothesis (not proven)

1. After a large push, Actions defers `pull_request` run creation by about a minute or more.
2. It then evaluates the PR's test merge and mergeability.
3. If GitHub's mergeability reads "conflicting" at that moment, or isn't ready, the run is dropped silently under the conflict rule. That could happen through stale refs, the chained stack merges, or a recomputation in progress.

This fits:
- the silent footprint;
- the absence of loss on `pull_request_target` (dr-scripts never ran one; it was 231 of 231 here);
- gh-stack#319 and #548;
- the fact that splitting the push into small batches avoids it.

It does not explain why the dr-scripts pushes lost runs and these trials didn't.

## 6. Open questions and next experiments

- **Server-side Rebase stack**, the push type of the 20:51 incident. There's no API for it, so it has to be clicked in the web UI. Test: move `main` forward one commit, click **Rebase stack** on stack 72, and score.
- **An org-owned copy** of this setup, since dr-scripts is org-owned and this repo is user-owned.
- **Existing approvals**: dr-scripts' PRs were all approved, so the dismiss-stale and diff-neutral path was live. You can't approve your own PRs, so this needs a second account.
- **Full commit history** (dr-scripts' history is ~190 MB; this repo has a 15 MB snapshot) and **time of day**: these trials ran 01:41–02:33; dr-scripts lost runs at 03:35, 18:17, 20:51 and 22:02.
- If loss reproduces: alternate stack and plain, 3 repeats each, polling `mergeable` in a separate run.
- **Mitigation idea for affected repos:** a `pull_request_target` *watchdog* that never checks out or runs PR code. It would only flag a new head with no CI run after a few minutes, or re-request it. Untested against the real loss.

## 7. What's in this repository

- **PRs 1–35** (`layer01`–`layer35`): the minimal chain, now unstacked (used in S1, S2, P1). PR 1 conflicts with `main` since S3.
- **PRs 37–71** (`heavy01`–`heavy35`): stack 72, carrying dr-scripts' tree and the 20:51 layer diffs, under a neutral author and messages (used in S3).
- **Workflows** in `.github/workflows/`: `ci.yml` (copy of dr-scripts'), `push-control.yml`, `prt-control.yml`.
- **Repo settings:** a ruleset on `main` copied from dr-scripts; an Actions policy allowing `pull_request_target` for `prt-control.yml` only; a recording webhook to an unreachable host.
- **The rest of `main`'s files** are dr-scripts' tree, copied for S3.

Trial scripts and raw per-trial data (runs, deliveries, ref polls) are kept outside the repo and are available on request.

## 8. How to check the key facts

```bash
R=repos/elanthia-online/dr-scripts
gh api "$R/pulls/8350" --jq .stack                       # native stack membership
gh api "$R/actions/runs?head_sha=<head>" --jq '.workflow_runs[]|[.name,.event,.created_at]|@tsv'
gh api "$R/commits/<head>/check-suites" --jq '.check_suites[]|[.app.slug,.head_branch,.status]|@tsv'
# test-merge chaining in this repo's stack 72:
git fetch origin '+refs/pull/*/merge:refs/m/*'
git log -1 --format=%P refs/m/38   # first parent = refs/m/37 (PR 37's merge commit)
```

---
*Validation and reproduction were done with [Claude Code](https://claude.com/claude-code).*
