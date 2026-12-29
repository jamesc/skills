---
name: review-code
description: Review current branch changes vs main. Use when user types /review-code or asks for a code review of their changes.
model: opus
effort: high
---

# Code Review Workflow

A **three-pass code review** that progressively deepens analysis. Each pass uses a different lens to catch issues the previous pass missed.

**Key Philosophy:** Complete improvements during review rather than deferring to future PRs. If something can be done well in <2 hours, implement it now. The goal is to ship excellent code the first time.

## Invocation

```
/review-code              # Review current branch vs main
/review-code BT-123       # Find PR for Linear issue, checkout, review
/review-code #225         # Checkout PR #225, review
```

**When a Linear issue or PR number is provided:**
1. Find the associated PR: `gh pr list --search "BT-123" --json number,headRefName` (resolves against the current repo automatically; no need to pass `--repo`)
2. Checkout the branch: `gh pr checkout <number>`
3. Proceed with the review

---

## Review Depth

Not every PR needs 3 passes. Auto-scale based on change size and type:

```bash
# Count changed lines (additions + deletions)
git --no-pager diff --shortstat $(git merge-base HEAD origin/main)..HEAD
```

| Change Size | Criteria | Passes | Rationale |
|-------------|----------|--------|-----------|
| **Small** | <50 lines changed, or docs/skills/config only | Pass 1 only | Surface review is sufficient |
| **Medium** | 50-300 lines, touches 1-2 components | Pass 1 + Pass 2 | Cross-component checks needed |
| **Large** | >300 lines, touches 3+ components, or new features | All 3 passes | Full review with adversarial |

**Always run all 3 passes for:**
- Changes touching codegen AND runtime (contract risk)
- New language features (parser + codegen + runtime)
- Changes the user explicitly asks for deep review on
- **Any change touching these security-sensitive components:**

| Component | Files | Risk |
|-----------|-------|------|
| **REPL server** | `beamtalk_repl_server.erl`, `beamtalk_repl.erl` | TCP listener, accepts connections, spawns per-client processes |
| **REPL eval** | `beamtalk_repl_eval.erl` | Compiles & executes user code, file I/O |
| **Workspace persistence** | `beamtalk_workspace_meta.erl` | Reads/writes files from user paths |
| **Atom creation** | `beamtalk_object_class.erl`, `beamtalk_repl_eval.erl` | `list_to_atom` from user input (DoS risk) |
| **File path handling** | `beamtalk_repl_eval.erl`, CLI file loading | Path traversal, unsanitized user paths |
| **Process spawning** | `beamtalk_actor.erl`, `beamtalk_repl.erl` | Resource exhaustion, unbounded process creation |

**The user can override:** `/review-code --deep` forces all 3 passes regardless of size.

---

## Pass 1: Diff Review (correctness, style, DDD)

The fast pass — read the diff line by line, catch surface issues.

### Steps

1. **Identify the base branch**:
   ```bash
   git fetch origin main
   git merge-base HEAD origin/main
   ```

2. **Get the diff and changed files**:
   ```bash
   git --no-pager diff --stat $(git merge-base HEAD origin/main)..HEAD
   git --no-pager diff $(git merge-base HEAD origin/main)..HEAD
   ```

3. **Review each changed file** against the Review Guidelines below.

4. **DDD compliance check**: For each new or renamed module/type/function:
   - Does the name match the ubiquitous language in `docs/beamtalk-ddd-model.md`?
   - Is the bounded context documented in the module header?
   - If a new domain concept is introduced, is it added to the DDD model doc?
   - Are dependency directions correct (core never imports cli/lsp)?
   - **Duplication check**: did this change introduce a second implementation of an existing rule, or an unenforced "keep in sync"/"mirrors" comment? Grep for the same logic elsewhere before accepting a new helper/list/table as novel — "the shared module sits below this one" is not a reason to duplicate; the fix is to move the shared piece down, not copy it up. Any comment claiming two things are kept in sync by hand needs a test that actually enforces it (a shared conformance fixture for a cross-language pair, a golden test, or a direct call instead of a re-implementation) — see `docs/development/architecture-principles.md` § Duplication & the Shared-Leaf-Module Pattern and § Consistency-Test Disposition Rule.

5. **Test coverage check**:
   - Are there new tests needed for these changes?
   - Can I write an E2E test? (check `tests/e2e/cases/*.bt`)
   - Are there edge cases not tested?
   - Did existing tests need updating?

6. **Implement fixes**: For anything that can be done in <2 hours:
   - Fix bugs, edge cases, security issues
   - Add missing tests
   - Improve naming, docs, DDD alignment
   - Update `docs/beamtalk-ddd-model.md` for new domain concepts

7. **Verify tests pass** after any changes — the touched crates only, not the workspace:
   ```bash
   just test-rust-crate <crate>          # for each crate you changed
   just test-stdlib && just test-bunit   # only if stdlib/ or generated code changed
   ```
   Not `just test`: the full suite ran in `/pick-issue` step 14 and CI runs it again on push.

8. **Pass 1 summary**: Report findings using the severity levels (🔴🟡🔵✅).

---

## Pass 2: System Review (cross-repo impact, algorithms, edge cases)

Zoom out from the diff. Think about how these changes interact with the rest of the system.

### Steps

9. **Read surrounding code**: For each changed file, read the **unchanged** code around it. Understand the full module, not just the diff:
   ```bash
   # For each significantly changed file, read the whole thing
   cat <file>
   ```

10. **Cross-component analysis**: Trace the data flow across component boundaries:
    - **Parser → Codegen**: Does the parser produce AST that codegen correctly consumes? Are all new AST variants handled in codegen match arms?
    - **Codegen → Runtime**: Does generated Core Erlang call runtime functions that exist with the right arity? Do state shapes match expectations?
    - **Runtime → REPL**: Do runtime changes appear correctly in REPL output? Are error messages formatted for users?
    - **Semantic → LSP**: Do new semantic analysis features feed into LSP completions/diagnostics?

11. **Edge case analysis**: For each algorithm or logic change, systematically check:
    - **Empty/nil**: What happens with empty collections, nil values, missing keys?
    - **Boundaries**: Integer overflow, atom exhaustion, process limits, string encoding?
    - **Concurrency**: Race conditions between actors? Message ordering assumptions?
    - **Error cascades**: If this fails, does the caller handle it? Does the error reach the user with a helpful message?
    - **State machines**: Are all transitions covered? Can you get stuck in a state?
    - **Reentrancy**: Can this function be called recursively? From a callback? During init?

12. **Contract verification**: Check that implicit contracts between layers are maintained:
    - Generated Core Erlang function signatures match what runtime expects
    - Error records use `#beamtalk_error{}` consistently across codegen and runtime
    - State variable naming conventions are consistent (`State0`, `State1`, etc.)
    - Module naming in codegen matches what runtime resolves

13. **Documentation cross-reference**: Check if changes require updates to:
    - `docs/guide-*.md` (index: `docs/beamtalk-language-features.md`) — language syntax changes
    - `docs/beamtalk-architecture.md` — system design changes
    - `docs/beamtalk-ddd-model.md` — domain model changes
    - `examples/*.bt` — new features need examples
    - `AGENTS.md` — workflow or convention changes

14. **Implement fixes** from Pass 2 findings, re-run CI if changes made.

---

## Pass 3: Adversarial Review (challenge assumptions)

Use a fresh Claude subagent to challenge the design with adversarial eyes. This is a local pre-push supplement: the canonical automated reviewer is the **Claude review bot** (`claude[bot]`), which runs as the `Claude BeamTalk Review` CI check after you push and is gated in `/done`.

### Steps

15. **Launch adversarial model review** using the Agent tool with a fresh, context-free subagent — it hasn't seen the implementation discussion, so it can push back without anchoring on your reasoning. Pass `model: "opus"` explicitly so the reviewer is Opus whatever model wrote the code. If the diff is size S (under about 100 changed lines, one file), skip the subagent: Passes 1 and 2 already ran on Opus and a second Opus read of a small diff rarely finds more:

    Launch via `Agent` with `subagent_type: "general-purpose"` and `model: "opus"`:

    ```
    You are a skeptical senior engineer reviewing a PR. Your job is to find
    issues the original reviewer missed. Be adversarial but constructive.

    Review this diff: <paste diff or key files>

    Focus on:
    1. ASSUMPTIONS: What assumptions is this code making that might not hold?
    2. FUTURE FRAGILITY: What would break this in 6 months?
    3. SCALING: If this codebase 10x'd, would this approach still work?
    4. MISUSE: How could a user or developer misuse this?
    5. TESTING GAPS: What scenarios aren't tested?

    DO NOT comment on: style, formatting, naming conventions, or anything cosmetic.
    ONLY flag issues that could cause bugs, data loss, or significant maintenance burden.
    ```

16. **REPL verification** (for user-facing changes only — skip for infra-only):
    - Start REPL: `beamtalk repl`
    - Load relevant fixtures: `:load examples/counter.bt`
    - Test the specific changes interactively
    - Verify error messages are helpful and actionable
    - Document the REPL session in the summary

17. **Triage findings** from the adversarial review. For each:
    - **Valid and fixable now** → implement the fix
    - **Security issue, can't fix now** → create Linear issue with `Bug` label + urgent priority. **Never drop security findings.**
    - **Valid but out of scope** → fix it here unless it meets a filing condition in step 19
    - **Theoretical, unlikely in practice** → drop it; list it in the summary with a one-line reason, don't file it
    - **Wrong / already handled** → dismiss with explanation

18. **Final check** if any changes were made in Pass 3:
    ```bash
    just test-rust-crate <crate>   # each crate the review changed
    just clippy
    ```
    Not `just ci` or `just test`: the one full local run of this PR was `/pick-issue` step 14,
    and CI runs the whole matrix on every push. Run `just ci-changed` here only if the review
    changed something that run could not have seen (a new crate, build/test configuration,
    the Justfile).

---

## Summary

19. **Fix, drop, or file**: The backlog is being closed down, so a new Linear issue is the last resort. Every valid finding ends in exactly one of three places, tried in this order:

    1. **Fix it in this PR.** This is the default, and it covers every size-S finding in this repo: in code the PR touches, in a neighbouring subsystem, or a pre-existing problem in a file the PR already edits.
    2. **Drop it.** If it isn't worth fixing now and nobody would pick it up in the next cycle (theoretical, cosmetic, speculative hardening), it isn't worth an issue either. List it in the summary with a one-line reason.
    3. **File it**, only when at least one holds:
       - the fix is in another repo;
       - it is size M or larger (more than about half a day);
       - it needs a design decision from the user;
       - it is a security finding you can't fix now.

    Before filing, search Linear for an open issue with the same root cause and add a comment to it instead of opening a new one. Group findings in the same area into one issue. In the summary, give the count of issues filed and the condition each one met; "0 filed" is the expected result for most PRs.

    **Always create an issue for:**
    - 🔴 **Security findings not fixed now** — label `Bug` + `urgent priority`. Never let security issues be silently dropped.
    - 🟡 **Valid concerns deferred** — out-of-scope improvements, performance concerns with evidence, architectural suggestions
    - 🔵 **Adversarial findings worth tracking** — assumptions that could break, scaling concerns, missing test scenarios

    **Don't create issues for:**
    - Theoretical concerns with no plausible trigger
    - Things already handled that the adversarial reviewer missed

    **The bar for "fix it now" is still high** — prefer implementing over deferring. But if you defer, track it.

20. **Final summary**:

```markdown
## Code Review Summary

### Pass 1: Diff Review
- [x] Fixed: [description] (file:line)
- [x] Added: [tests/docs] for [feature]
- ✅ DDD compliance: [status]

### Pass 2: System Review
- [x] Fixed: [cross-component issue]
- [x] Verified: [contract between X and Y]
- ✅ Documentation: [updated/already current]

### Pass 3: Adversarial Review
- [x] Fixed: [assumption that was wrong]
- ⚠️ Noted: [theoretical concern, not acting]
- ✅ REPL verified: [what was tested]

### Issues Created
- 🔴 BT-XXX: [security finding — urgent]
- BT-YYY: [deferred improvement]
- BT-XXX: [only for substantial architectural work]

### Assessment
- **Ready to merge:** Yes/No
- **Strengths:** [key positive aspects]
- **Remaining concerns:** [any blocking issues]
```

---

## Review Guidelines

### Action Decision Matrix

- **Fix now** (anything up to about half a day): bugs, security, missing tests/docs, edge cases, naming, style
- **Drop with a reason**: theoretical or cosmetic findings nobody would schedule
- **Create Linear issue** (only under a step 19 filing condition): architectural changes, scope-expanding features, work in another repo
- **Security findings are NEVER optional.** Can't fix now → Linear issue with `Bug` + urgent priority immediately.
- **When in doubt, implement it.**

### Coding Standards

Follow `CLAUDE.md` Essential Rules, `docs/agents/expanded.md`, and `docs/development/architecture-principles.md`. Key checks:
- DDD compliance: domain terms, bounded context headers, dependency direction (`docs/beamtalk-ddd-model.md`)
- No duplicate implementations: a second copy of an existing rule, or a "keep in sync" comment with no enforcing test (`docs/development/architecture-principles.md` § Duplication & the Shared-Leaf-Module Pattern, § Consistency-Test Disposition Rule)
- Erlang: `#beamtalk_error{}` records, OTP logger, `-spec` declarations, license headers
- Rust: clippy `-D warnings`, no `unwrap()` on user input, `Document`/`docvec!` for codegen
- Beamtalk: verify syntax in codebase before using, implicit returns, `::` annotations

---

## Severity Levels

1. **🔴 Critical** — Fix immediately: bugs, crashes, security, logic errors
2. **🟡 Recommended** — Implement if straightforward: missing tests, unclear names, docs
3. **🔵 Larger** — Size M or larger: architectural changes, major refactoring. File under step 19, after checking Linear for an existing issue
4. **✅ Strengths** — Note what's done well: good coverage, clear code, proper error handling
