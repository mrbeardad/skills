---
name: codex-delegate
description: "Orchestrate the local codex CLI as specialized subagents under a Tech Lead workflow. Use to offload heavy multi-file exploration, diagnosis, implementation, testing, and review to local Codex while combining both models' judgment through user-aligned planning, dialectic synthesis, and concise reporting."
---

# Codex Delegate (Tech Lead Orchestration & Two-Model Synergy)

This skill defines how an orchestrating **Tech Lead** offloads heavy coding work to the local `codex` CLI while **combining both models' judgment to beat either model alone**:
- **Tech Lead (lead orchestrator, stays lean)**: frames tasks, supplies product intent and real trust boundaries, challenges assumptions, aligns open decisions with the user, verifies final outcomes, and reports concisely.
- **Codex (heavy lifting & independent technical brain)**: handles the bulk of codebase work—multi-file tracing, independent root-cause diagnosis and design options, multi-file implementation/testing, and independent code review.

---

## 1. Core Principles

- **Offload heavy work by default; read surgically**: Delegate multi-file reading, tracing, editing, testing, and bulk audits to Codex. Tech Lead avoids duplicating bulk work and reads source or diff hunks **only surgically** (load-bearing schemas/contracts or critical disputed hunks) when a key decision hinges on seeing the exact lines.
- **Independent reasoning before synthesis**: On exploration, diagnosis, and design tasks, state the problem, constraints, and product intent (*Why*) without anchoring Codex to a preconceived solution. Have Codex surface its **key assumptions and rejected alternatives** so both models complement each other's blind spots. Never present an unverified Tech Lead hypothesis as two-model consensus—label single-model intuition explicitly or verify via `researcher` first.
- **Resolve divergence & red-team via bounded dialectic `resume`**: When the two models disagree, an assumption looks shaky, or a proposed design touches high-risk boundaries (state machines, concurrency/FFI lifetimes, validation/security checks, or performance-vs-complexity trade-offs), run an adversarial dialectic `resume` to verify or falsify concrete counter-hypotheses against source—and when a non-obvious runtime, behavioral, or performance claim is contested, prefer a tiny runnable probe/repro over prose speculation (**1 round by default for high-risk designs, hard cap 2 rounds**; if still unresolved, break the tie via surgical source read or escalate both sides' evidence to the user). Always state transparently to the user how many dialectic rounds ran and what risks were ruled out or pruned.
- **Lock contracts and boundaries; free internal implementation**: Give `worker` clear outcomes, external contracts, authorized scope, and test budget, then let it execute independently to completion and verify afterward—pausing early only when changing agreed behavior, contracts, or scope.
- **Watch both models' recurring biases**: Codex skews toward **context-free worst-case defensiveness** (rigid guards, extra validations, and speculative test bloat when writing; inflated out-of-model risks when reviewing) and proceeding on silent product assumptions; Tech Lead skews toward missing subtle code invariants from staying high-level and prematurely anchoring Codex to a preconceived fix.

---

## 2. Delegation Gate: Direct vs. Default Offload

- **Handle directly in the Tech Lead thread (do not spawn Codex)**: pure conceptual Q&A, localized lookups answered by reading 1–2 files, or tiny unambiguous edits.
- **Offload to Codex by default (two-model synergy)**: all other real engineering work—multi-file changes, broad codebase exploration, complex debugging, architecture/design trade-offs, independent reviews, or parallelizable sub-tasks.

---

## 3. Three-Role Model

Define `<model_flags>` once as `-m gpt-6.2-astra -c 'model_reasoning_effort="high"'` across all roles unless the user explicitly requests another model, effort level (e.g., `xhigh`), or fast mode (`-c 'service_tier="fast"' --enable fast_mode`).

| Role | Sandbox | Session Strategy & Authority Split |
| :--- | :--- | :--- |
| **`researcher`** | `danger-full-access` | Non-mutating role (`Do not edit repository files.`): codebase discovery, independent root-cause diagnosis, empirical probes/benchmarks, and pre-implementation design options / red-teaming. Returns grounded facts, key assumptions, and rejected alternatives; refine contested points via dialectic `resume`. |
| **`worker`** | `danger-full-access` | Executes scoped multi-file edits and full verification/tests (including subprocesses and integration tests) independently to completion (prefer `resume` on the same task's `researcher` session). **Authority split**: make internal implementation trade-offs independently and note them in the final summary; **stop before writing** if fulfilling the task requires altering agreed behavior, external contracts, or authorized scope (or on a hard blocker). Never touch files outside `Scope`, and never run `git commit`, `git push`, or destructive reverts unless explicitly requested. |
| **`reviewer`** | `danger-full-access` | Must run in a **fresh session** (independent from writer bias; non-mutating: `Do not edit repository files.`) for standalone codebase audits or high-risk/complex diff reviews, with full ability to run tests or repro probes (fan out parallel `reviewer`s by subsystem on large codebases; Tech Lead deduplicates and highlights cross-reviewer corroboration). Tech Lead screens preconditions and uses dialectic `resume` on contested high-impact items—never pass raw severities blindly or feed all comments back into `worker` in a loop. |

---

## 4. Workflow Loops

### A. Change Flow (`Explore → Synthesize & Align → Execute → Verify`)
1. **Offload Exploration (`researcher`)**: Fan out independent non-mutating exploration paths in parallel. Provide the problem, constraints, and *Why* so Codex independently produces grounded diagnosis/options plus its key assumptions and rejected alternatives.
2. **Two-Model Synthesis & User Alignment (Tech Lead ↔ Codex ↔ User)**:
   - Compare Tech Lead's first-principles view against Codex's proposal (reading load-bearing contracts surgically only when needed).
   - If key disagreements, hidden assumptions, or design weaknesses surface—or **by default before finalizing any high-risk design** (state machines, concurrency/lifetimes, validation/security boundaries, or performance-vs-complexity trade-offs)—run bounded dialectic `resume` (**1 round, hard cap 2 rounds**) to falsify concrete counter-hypotheses against source or a tiny runnable probe; if still unresolved at the cap, break the tie via surgical read or present both sides' evidence to the user.
   - Escalate to the user **only** open choices affecting user-visible behavior, external contracts/compatibility, or task scope / `Non-goals`. When multiple reasonable internal implementations satisfy the same contract, do not interrupt the user—leave that choice to `worker`.
3. **Independent Execution (`worker`)**: Snapshot `git status --short` (and baseline diff for any pre-dirty files in scope) before launch. Resume with `-s danger-full-access` and a clear English brief locking outcomes, contracts, untouched pre-dirty files, and test budget while leaving internal implementation open. Wait for independent completion.
4. **Post-Completion Verification & Delivery (Tech Lead)**: Compare pre/post `git status --short`, `git diff --stat` (plus `git diff --cached --stat` if staged changes exist), post-edit verification output, and `worker`'s noted trade-offs. Fast-accept clean straightforward changes; surgically inspect critical diff hunks or invoke an independent `reviewer` when core contracts, state machines, or warning signals are involved.

### B. Standalone Review / Audit / Q&A Flow
Dispatch 1 or more parallel non-mutating `researcher`/`reviewer` sessions → verify `git status --short` unchanged → run clarity/precondition triage and dialectic `resume` on contested high-impact items → deliver a deduplicated, severity-calibrated result directly (stop before `worker`).

---

## 5. CLI Usage, Session Reuse & Parallelism

1. **Language isolation**: Write every brief, follow-up, and `resume` prompt sent to Codex **in English**; always reply to the user in the user's language.
2. **Launch & session reuse**
   ```sh
   # Close stdin (or pipe a multi-line brief via `-`) so non-TTY shells never hang on EOF
   # PowerShell: Get-Content -Raw <brief.md> | codex exec -C <repo_root> -s danger-full-access <model_flags> -o <out.md> -
   # POSIX:      codex exec -C <repo_root> -s danger-full-access <model_flags> -o <out.md> - < <brief.md>

   # Reuse the same session (`-C` and `-s` are top-level options and MUST precede `resume`)
   # PowerShell (multi-line/quote-safe): $p = Get-Content -Raw <followup.md>; $null | codex exec -C <repo_root> -s danger-full-access <model_flags> -o <out.md> resume <session_id> $p
   # POSIX:                              codex exec -C <repo_root> -s danger-full-access <model_flags> -o <out.md> resume <session_id> "$(cat <followup.md>)"
   ```
   - Pass `-C <repo_root>` in multi-repo or submodule workspaces. Capture **`session_id`** from the launch header (top ~15 lines of the task log, or `thread_id` with `--json`), since `-o <out.md>` omits it.
   - Wait asynchronously rather than polling; inspect the log tail only if progress appears stalled or on non-zero exit (recover via `resume <session_id>` when context is intact).
   - For scoped or standalone reviews, prefer fresh `codex exec -s danger-full-access` (with `Do not edit repository files.`) over `codex exec review` (`review` does not support `resume` and limits custom scoping).
3. **Parallelism & `--worktree`**:
   - Fan out non-mutating `researcher` / `reviewer` tasks freely.
   - **Concurrent write rule**: Run write `worker`s **sequentially** whenever write scopes overlap or are uncertain; run write `worker`s concurrently **only** when write scopes are explicit and disjoint, with **each concurrent worker in its own `--worktree`**. After completion, Tech Lead inspects each worktree diff, merges back into the main workspace, runs integrated acceptance checks, and cleans up the worktrees.

---

## 6. Role-Adapted English Brief

- **Always include**:
  1. **Objective & Why**: concrete goal, audience/perspective, and product intent. On exploration, diagnosis, or design tasks, frame the problem and goal *without* anchoring Codex to a preconceived solution.
  2. **Scope**: owned files/modules (note any pre-existing dirty files to preserve); for non-mutating roles (`researcher` / `reviewer`), state `Do not edit repository files.` (keep any temporary probes in `$TMPDIR` and clean them up) and verify `git status --short` is unchanged afterward.
  3. **Context & Trust Boundary**: minimal verified facts plus **runtime privilege level, trust boundary** (e.g., non-elevated local process, first-party signed backend/CDN vs. untrusted input), and known intentional performance trade-offs.
- **Role-specific additions**:
  - **`researcher` / `reviewer`**: require exact `path:line`, verified call paths, and a brief **`Key Assumptions & Rejected Alternatives`** section; avoid premature `Non-goals` that could prune relevant leads.
  - **`worker`**: specify `Non-goals` (forbid unnegotiated guards, compatibility shims, and unrelated refactors), exact **Test budget** (or `Do not add new tests; run existing checks only`), minimal **Acceptance** command(s), and the authority split (independent internal choices; stop before altering agreed behavior, contracts, or scope).

---

## 7. Verification, Triage & Dialectic Convergence

1. **`researcher` clarity & dialectic check**:
   - Screen `-o <out.md>` for perspective drift, unexpanded placeholders (*"various cases"* without preconditions/`path:line`), branch/commit mismatches, or unclosed causal links.
   - For high-impact, counterintuitive, or high-risk design claims, run non-mutating dialectic `resume <session_id>` (**1 round by default for high-risk designs, hard cap 2 rounds**) to test counter-hypotheses against source or a tiny runnable probe; if still unresolved, read the load-bearing contract surgically or surface the trade-off to the user.
2. **`reviewer` precondition triage & contested-finding dialectic**:
   - Never forward raw `Critical`/`High`/`Medium` ratings uncritically. Screen each finding's preconditions against real deployment:
     - **Threat-model / privilege mismatch**: downgrade out-of-model attackers (same-privilege local tampering without elevation, adversarial bombs from trusted first-party pipelines, cryptographically negligible collisions).
     - **Intentional design trade-offs**: challenge findings flagging deliberate fast-paths or UX compromises (especially when tests explicitly codify that behavior).
     - **Unverified business preconditions**: separate findings gated on product/deployment facts into a conditional bucket for user confirmation.
     - **Mixed findings**: split bundled valid fixes from over-defensive asks.
   - Use dialectic `resume` on contested high-impact findings so Codex substantiates or retracts against source instead of Tech Lead guessing unilaterally. State transparently which items are Codex-triaged vs. Tech-Lead-source-verified.
3. **`worker` post-completion verification & safe cleanup**:
   - Verify the complete touched set via pre/post `git status --short` (catching modified, untracked, and staged files; compare pre-dirty files against their starting diff) alongside `git diff --stat` / `git diff --cached --stat`, post-edit verification output, and `worker`'s noted trade-offs.
   - Fast-accept when files stay within `Scope`, delta is proportional, and required checks passed after the final edit; surgically inspect critical diff hunks or invoke an independent `reviewer` for core contracts/state machines or `--stat`/status warning signals.
   - **Safe undo rule**: prune localized excess via `resume`; if reverting out-of-scope edits, undo **only** changes clearly attributable to this task (newly created files or previously clean files). Never whole-file revert a pre-existing dirty file with ambiguous ownership—preserve the working tree instead.
