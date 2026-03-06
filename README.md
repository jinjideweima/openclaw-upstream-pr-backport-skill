# OpenClaw Upstream PR Backport Skill

[简体中文说明 / Chinese README](./README.zh-CN.md)

A reusable OpenClaw skill for **backporting upstream OpenClaw pull requests or commits into a local installation before the next official release**.

This skill was extracted from a real-world workflow that:
- analyzed the upstream GPT-5.4 support PR,
- aligned the local source tree with the installed OpenClaw version,
- cherry-picked the upstream merge commit,
- resolved conflicts,
- ran focused tests and a build,
- reinstalled the patched build globally,
- restarted the gateway,
- verified config-level and runtime-level behavior.

## What this skill helps with

Use this skill when you need to:
- add support for a new upstream model before your local OpenClaw release includes it,
- locally backport a fix or feature already merged upstream,
- validate whether an upstream PR can be safely applied to your current installed version,
- produce a repeatable patch/test/install/restart/verify workflow.

Typical example:
- “OpenClaw upstream already has a PR for GPT-5.4. Analyze it and add local support on top of my current installation.”

## Repository contents

```text
openclaw-upstream-pr-backport/
  SKILL.md
  references/
    workflow.md
    verification.md
```

## Skill highlights

The skill teaches an agent to:
1. detect the local OpenClaw baseline,
2. identify the exact upstream PR/merge commit,
3. clone source into a safe workspace path,
4. cherry-pick the upstream change,
5. resolve conflicts carefully,
6. run focused tests before broad validation,
7. install the patched build into the live environment,
8. restart the gateway,
9. verify both config-level and runtime-level behavior,
10. report caveats clearly.

## How to use

### Option A: Copy into your OpenClaw workspace

Copy the `openclaw-upstream-pr-backport/` folder into your OpenClaw skills directory.

Example:

```bash
mkdir -p ~/.openclaw/workspace/skills
cp -R openclaw-upstream-pr-backport ~/.openclaw/workspace/skills/
```

Then ask your agent something like:

```text
Analyze the upstream OpenClaw PR for feature X, backport it to my local installation, run validation, reinstall, restart, and verify.
```

### Option B: Track this repository directly

```bash
git clone https://github.com/<your-account>/openclaw-upstream-pr-backport-skill.git
```

Then copy or sync the skill folder into your OpenClaw workspace.

## Why this exists

OpenClaw moves fast. Sometimes the upstream fix already exists, but the installed release on a machine has not caught up yet. This skill captures a practical, tested workflow for closing that gap without patching blindly.

## Notes

- This repo contains the skill folder and public documentation.
- It intentionally keeps the actual skill concise and operational.
- It does **not** assume every upstream PR can be backported cleanly; validation is part of the workflow.

## Suggested future improvements

- publish as a packaged `.skill` artifact,
- add helper scripts for repeated backport flows,
- add support for generating a rollback plan automatically.
