---
name: resolve-pr
description: Address PR review comments systematically. Use when user types /resolve-pr or asks to fix/address PR feedback, review comments, or requested changes.
argument-hint: "[PR number or BT-number]"
model: sonnet
allowed-tools: Bash, Read, Write, Edit, Grep, Glob, Agent
---

# PR Resolve Workflow

When activated, execute this workflow to systematically address all PR review comments:

## Steps

1. **Determine Issue ID**: resolve in priority order — (1) current branch name matching `BT-{number}-*`, (2) git worktree directory name matching `BT-{number}`, (3) ask the user. (This is its own resolution order, not `pick-issue`'s step 1 — that skill additionally falls back to a Linear backlog query, which doesn't apply here since `/resolve-pr` always operates on an existing PR's branch.)

2. **Enumerate ALL unresolved threads — never declare "no comments" without evidence**:

   Fetch from all three sources and print a numbered list of everything found:

   **Review threads** (code-level, from the Claude review bot, which posts as `github-actions[bot]`): Use the GitHub MCP `pull_request_read` tool with method `get_review_comments`. Capture `threadId` (node ID, e.g. `PRRT_kwDO…`), `isResolved`/`isOutdated`, and the **severity tag** the body starts with (`🛑 **Blocker**`, `💡 **Suggestion**`, `🔹 **Nit**`) for each. The Claude review bot posts findings here as inline threads (always `COMMENTED` — non-blocking, so judge by `isResolved`, never by review state).

   **General PR comments** (conversation-level): Use method `get_comments`.

   **Bot reviews explicitly**: Also fetch reviews from the Claude review bot:
   ```bash
   gh api repos/{owner}/{repo}/pulls/{pr}/reviews --jq '.[] | select(.user.login | test("claude|github-actions"; "i")) | {id, state, user: .user.login}'
   ```

   **RULE:** You MUST show the raw count from each source before saying there is nothing to do. "0 threads, 0 general comments, 0 bot reviews" is the only acceptable "nothing to do" output.

3. **Analyze and plan — triage by severity first**: For each review comment:
   - Understand what the reviewer is asking for
   - **🛑 Blocker, a human reviewer's ask, or any finding that is a real bug in this PR's code:** needs a code fix (or a reply with why not and a resolve). These are the only threads that justify a push.
   - **💡 Suggestion / 🔹 Nit:** the plainly-correct ones (and any that correctly cites a `CLAUDE.md` / guidelines rule) are fixed together in the PR's **one cleanup push**. The bot re-reviews every push and answers with fresh Suggestions and Nits, so a push per finding never converges and each costs a ~30 min CI run plus a review round; one batched push fixes the small things without starting that loop. Check whether it is spent:
     ```bash
     git log origin/main..HEAD --oneline --grep='^chore: review cleanup'
     ```
     - **No output (not spent):** mark every plainly-correct Suggestion and Nit `cleanup`. They all go into a single commit with the subject `chore: review cleanup BT-{number}` (the check depends on that subject), separate from any Blocker fix commit, and are pushed once in step 9.
     - **Any output (spent):** mark them `reply-only`. They get a one-line reply and a resolve, with no code change, unless a push is happening anyway for a Blocker or a CI fix, in which case they ride along.
     - Either way, a valid one of size M or larger becomes a follow-up Linear issue (reply with the link), and one that is wrong, cosmetic or not worth its code stays as is with the reason in the reply.
   - Create a todo list with all items to address, marking each `push` (code change), `cleanup`, or `reply-only`
   - **If every item is `reply-only`, skip steps 4–9** and go straight to step 10.

4. **Run tests first** for the crates the review touches (not the workspace):
   ```bash
   just test-rust-crate <crate>
   ```

5. **Write tests for behavioral changes**: For code fixes that change logic or behavior:
   - Write a failing test that demonstrates the bug or missing behavior
   - Run the test to confirm it fails as expected
   - This ensures the fix is verifiable and prevents regressions
   
   **Skip tests for:** Naming changes, documentation updates, style/formatting fixes, comment improvements — these don't need TDD.

6. **Address each comment**: For each item in the plan:
   - Make the necessary code changes to make the test pass
   - Run tests after each significant change to catch regressions early
   - Fix valid findings in this PR by default; the backlog is being closed down, so a new Linear issue is the last resort. Any size-S finding in this repo is fixed here, including one in a neighbouring subsystem or a pre-existing problem in a file the PR already edits. A finding that isn't worth fixing now and that nobody would schedule is dropped with a one-line reply, not filed. Create a follow-up Linear issue only when the fix is in another repo, is size M or larger (more than about half a day), needs a design decision from the user, or is a security finding you can't fix now. If you do file:
     - Search Linear for an open issue with the same root cause first, and add to it instead of opening a duplicate
     - Create the Linear issue with full context
     - Add a TODO comment in the code referencing the issue number
   - Mark the todo item complete

7. **Final check** after all changes:
   ```bash
   just test-rust-crate <crate>   # each crate this round changed
   just clippy
   ```
   Not `just ci`: the full local suite ran once in `/pick-issue` step 14 and CI runs the
   whole matrix on this push. Use `just ci-changed` (the path-gated run, never plain
   `just ci`) only when this round changed build or test configuration, the Justfile, or
   added a crate.

8. **Commit changes**: Stage and commit with a descriptive message (using issue ID from step 1). Commit `cleanup` items separately as `chore: review cleanup BT-{number}`:
   ```bash
   git add -A
   git commit -m "fix: address PR review comments BT-{number}

   - Summary of each fix
   - Reference any Linear issues created"
   ```

9. **Push changes**:
   ```bash
   git push
   ```

   **If the pre-push hook fails** (it runs full CI), decide based on *where* the failure is:
   - **In code this change touches** → stop and fix it; do not bypass.
   - **Clearly unrelated / environmental** (toolchain or OTP-version mismatch, or a failure in already-merged code this branch didn't touch — confirm it passes on `main`) → re-push with `git push --no-verify`, **state the exact reason in the report**, and offer to file a follow-up issue for the broken hook/toolchain.

   When in doubt, treat it as related and fix it — only bypass when you can name why the failure is not yours.

10. **Reply to each comment**: For every review comment that was addressed, add a reply explaining what was done:
   ```bash
   gh api repos/{owner}/{repo}/pulls/{pr}/comments/{comment_id}/replies -f body="<explanation of fix, commit hash, any Linear issues created>"
   ```
   Include:
    - Commit hash where the fix was made
    - Brief description of the change
    - Links to any Linear issues created for follow-up work

11. **Resolve review threads**: After replying, resolve each addressed review thread using the GraphQL API:
    ```bash
    gh api graphql -f query='mutation { resolveReviewThread(input: {threadId: "<thread_node_id>"}) { thread { isResolved } } }'
    ```
    The thread node ID (e.g., `PRRT_kwDO...`) is available from the `get_review_comments` response in step 2. Resolve a thread only once its fix has been committed and pushed, or once your reply states why no change is made (a Suggestion or Nit that stays as is, is pre-existing, or is tracked in a follow-up issue).

12. **Final verification pass** — re-fetch all threads after pushing and confirm completeness:
    ```bash
    # Re-fetch review threads and count any still unresolved (judge by isResolved — the
    # Claude review bot's reviews are always COMMENTED, so CHANGES_REQUESTED would miss them)
    gh api graphql -f query='{ repository(owner:"{owner}", name:"{repo}") {
      pullRequest(number: {pr}) { reviewThreads(first:100) { nodes { isResolved } } } } }' \
      --jq '[.data.repository.pullRequest.reviewThreads.nodes[] | select(.isResolved | not)] | length'
    ```
    Also re-run the GitHub MCP `get_review_comments` to confirm `isResolved: true` on every thread addressed.

    **Do not proceed to step 13 until every thread is verified resolved or explicitly acknowledged as a known skip (e.g. outdated).**

13. **Report summary**: Provide a summary table of all comments and how they were resolved, with thread IDs and commit hashes.

14. **Auto-chain to done**: If all review comments have been successfully resolved (no failures, no pending issues), automatically activate the `done` skill:
    - Inform the user that all PR comments have been addressed
    - Activate the `done` skill without waiting for user confirmation
    - The `done` skill's bot-review gate (step 12) will re-verify that no unresolved Claude review bot findings remain before reporting success. If something was missed here, the gate will halt there.

    If there are any issues or manual steps needed, report them and wait for user input instead.

## Unrelated or flaky CI failures

A red CI check on the PR is **not** automatically a review item. Before treating one as a bug to fix:

1. **Is it explained by the review feedback?** If no review comment points at it and it's not in code you just changed, it's likely pre-existing or flaky — don't start "fixing" it blind.
2. **Reproduce locally** (`just test`, or the specific failing suite). If it passes locally, the failure is environmental or flaky.
3. **Re-run the failed job once** on the unchanged commit to test for flakiness:
   ```bash
   gh run rerun <run-id> --failed
   ```
   If the re-run goes green, it was flaky — note it in the report and move on. If it fails the same way again, treat it as real and investigate.

Don't loop on re-runs: one re-run decides it. A real failure in code outside this PR's scope is fixed here if the fix is size S. If it is larger, add it to an existing Linear issue with the same root cause, and file a new one only if none exists.
