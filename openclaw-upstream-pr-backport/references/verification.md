# Verification and Troubleshooting

## Minimum verification checklist

After installation, verify all of the following:

- `openclaw status` shows the expected branch/commit
- the running gateway app is no longer the old build
- the intended model/feature can be set in config
- the feature appears in listing/status output when applicable
- focused tests passed
- build passed

## Model-specific checks

For model support backports, check:

### Config level

```bash
openclaw models set <provider/model>
openclaw models status --plain
```

Also inspect:

```bash
cat ~/.openclaw/openclaw.json
```

Look for:
- `agents.defaults.model.primary`
- model aliases / configured models
- auth profile compatibility with the provider path (`openai` vs `openai-codex`)

### Installed build level

Search the installed build for the new identifiers:

```bash
grep -Rin "gpt-5\.4\|your-model-id" /opt/homebrew/lib/node_modules/openclaw/dist | head -n 40
```

If the identifier is absent from `dist`, the install step did not actually deploy the patched build.

### Runtime level

```bash
openclaw status
```

Confirm:
- current branch/commit
- gateway app version/path
- default model shown by the running app

## Common failure modes

### 1. "Model is not allowed"

Possible reasons:
- current session was created before the patch
- gateway was not restarted
- running service is still old
- config updated but the tool/session allowlist did not refresh

Fix order:
1. verify `dist` contains the model id
2. verify config contains the model id
3. restart gateway
4. retry from a fresh session if needed

### 2. `models list` still does not show the model

Possible reasons:
- the PR only added forward-compat, not full catalog exposure
- the installation did not update the global build
- the active provider/auth path differs from what the PR supports

Check whether the model is:
- present in catalog
- supported via forward-compat only
- tied to `openai` or `openai-codex`

### 3. Tests fail in unrelated areas

Do not confuse unrelated repo breakage with the backport itself.

Separate failures into:
- directly relevant to changed files
- known unrelated repo issues

If focused tests pass and unrelated failures are pre-existing, report that clearly.

### 4. Gateway shows old app version after install

The service may still be running the previous process.

Try:

```bash
openclaw gateway restart
openclaw status
```

If still stale, inspect service state and logs before claiming success.

## Reporting template

Use this structure in user-facing summaries:

- **Chosen upstream PR/commit**
- **Local baseline**
- **Patch result**
- **Conflict resolution**
- **Validation**
- **Install + restart**
- **Final runtime verification**
- **Open caveats**
