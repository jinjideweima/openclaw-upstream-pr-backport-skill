---
name: openclaw-upstream-pr-backport
description: Backport upstream OpenClaw GitHub PRs or commits into a local OpenClaw install before an official release. Use when a user asks to locally add support, fixes, or features that already exist upstream (for example a new model like GPT-5.4), and you need to analyze the PR, apply it against the user's installed version, resolve cherry-pick conflicts, run focused validation, reinstall OpenClaw, restart the gateway, and verify runtime behavior.
---

# OpenClaw Upstream PR Backport

Use this skill to transplant an upstream OpenClaw change into the user's local installation safely and repeatably.

## Follow this workflow

1. **Confirm the local baseline**
   - Run `openclaw status` and `openclaw --version`.
   - Record the local app version, git branch, and commit.
   - Prefer checking out the same commit in a fresh local source clone before applying any upstream patch.

2. **Identify the upstream change precisely**
   - Use `gh pr list/view` or `gh api` to find the exact PR.
   - Prefer the merged PR or merge commit over a speculative open PR when both exist.
   - Capture: PR number, title, merge commit, changed files, stated tests, and any rollout caveats.

3. **Clone source into a safe workspace path**
   - Use a dedicated repo clone under the OpenClaw workspace.
   - Create a new branch from the local baseline commit before backporting.
   - Do not patch random files in the global npm install first; patch source, validate, then install.

4. **Apply the change**
   - Prefer `git cherry-pick <merge-commit>` when the upstream change is already merged.
   - If cherry-pick fails, inspect conflicts file by file.
   - Resolve conflicts by preserving both:
     - the local release's compatibility helpers and provider-resolution logic
     - the upstream feature logic being introduced

5. **Pay extra attention to these OpenClaw hotspots**
   - `src/agents/model-catalog*`
   - `src/agents/model-forward-compat*`
   - `src/agents/pi-embedded-runner/*`
   - `src/auto-reply/thinking*`
   - `src/commands/models/*`
   - `src/commands/openai-codex-model-default*`
   - docs and changelog conflicts are usually easy; runtime/model files are where breakage hides

6. **Install dependencies only after the patch is in place**
   - If `pnpm` is missing, install it first.
   - Run the repo's normal install command.
   - Expect unrelated workspace/package warnings; distinguish them from failures in the backported files.

7. **Run focused validation before broad validation**
   - Start with the exact tests mentioned by the PR.
   - Then run at least one build.
   - For model-related PRs, verify all of these when relevant:
     - model resolution
     - forward-compat behavior
     - model listing
     - auth profile behavior
     - default model selection
     - extra params / thinking support

8. **Install the validated local build into the live environment**
   - Install from the patched local source directory into the global OpenClaw installation.
   - Re-check version and status afterward.

9. **Apply any necessary config updates**
   - For model support, set the intended default model explicitly with `openclaw models set ...`.
   - Re-check `~/.openclaw/openclaw.json` if runtime behavior still looks wrong.

10. **Restart runtime services**
    - Restart the OpenClaw gateway after installation.
    - Re-check `openclaw status` to confirm the running app/gateway now points at the patched branch/commit.

11. **Verify both config-level and runtime-level behavior**
    - `openclaw models list`
    - `openclaw models status --plain`
    - `openclaw status`
    - if needed, test an actual model switch or a minimal runtime action

## Important pitfall

A successful source patch does **not** guarantee the currently running session can switch models immediately.

Common causes:
- the gateway/service is still running the old build
- the current chat session was created under an old model allowlist
- config was updated but the runtime was not restarted

If a patched model still reports "not allowed" or similar:
1. confirm the new identifiers exist in the installed build
2. confirm the default model was written into config
3. restart the gateway
4. if needed, test from a fresh session after restart

## Output format

When doing this work for a user, report in this order:
1. target PR chosen and why
2. local baseline detected
3. patch/apply steps taken
4. conflicts encountered and how they were resolved
5. tests/builds run and pass/fail results
6. install/restart actions taken
7. final verification result
8. remaining caveats

## Read these references when needed

- For the detailed command sequence, read `references/workflow.md`.
- For verification and troubleshooting, read `references/verification.md`.
