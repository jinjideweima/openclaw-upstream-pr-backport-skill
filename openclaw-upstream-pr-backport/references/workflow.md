# Workflow Reference

## Recommended command sequence

### 1. Detect local state

```bash
openclaw status
openclaw --version
```

Record at least:
- app version
- running branch
- running commit
- gateway app version

### 2. Find the upstream PR

```bash
gh pr list --repo openclaw/openclaw --search "<keyword>" --state all --limit 20
gh pr view <number> --repo openclaw/openclaw --json number,title,state,body,files,mergeCommit,url
```

Prefer a merged PR when available.

### 3. Clone and align source

```bash
git clone https://github.com/openclaw/openclaw.git <workspace-path>/openclaw-src
cd <workspace-path>/openclaw-src
git checkout <local-baseline-commit>
git checkout -b feat/<short-backport-name>
```

### 4. Apply upstream patch

```bash
git cherry-pick <merge-commit>
```

If conflicts happen:
- inspect `git status`
- open the conflicting files
- resolve carefully
- continue with:

```bash
git add <resolved-files>
git cherry-pick --continue
```

### 5. Install repo dependencies

If `pnpm` is unavailable:

```bash
npm install -g pnpm
```

Then:

```bash
pnpm install --frozen-lockfile
```

### 6. Run focused tests

Use the PR's own test list first. For model work, typical targets are:

```bash
pnpm vitest run \
  src/agents/model-compat.test.ts \
  src/agents/pi-embedded-runner/model.forward-compat.test.ts \
  src/agents/pi-embedded-runner/model.test.ts \
  src/agents/model-auth.profiles.test.ts \
  src/commands/models/list.list-command.forward-compat.test.ts \
  src/agents/pi-embedded-runner-extraparams.test.ts \
  src/commands/openai-model-default.test.ts
```

Then run:

```bash
pnpm build
```

### 7. Install the patched build globally

```bash
npm install -g <absolute-path-to-openclaw-src>
```

### 8. Apply config and restart

Example for a model backport:

```bash
openclaw models set openai-codex/gpt-5.4
openclaw gateway restart
```

### 9. Verify

```bash
openclaw status
openclaw models list
openclaw models status --plain
```

## Conflict-resolution advice

### Changelog conflicts
Usually safe to keep both entries.

### Runtime/model conflicts
Be careful with:
- helper imports added upstream
- newly extracted helper functions
- provider override logic
- forward-compat resolver order
- auth/profile handling

If an upstream helper function disappears during conflict resolution, restore the full file from the upstream commit and then re-check whether local-only logic still needs to be reapplied.

## Commit hygiene

After manual conflict resolution, keep a local branch so the backport remains reproducible:

```bash
git log --oneline -n 3
git status --short
```
