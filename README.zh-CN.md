# OpenClaw 上游 PR 回灌 Skill

[English README](./README.md)

这是一个可复用的 OpenClaw Skill，用来在**官方下个版本发布之前，把 OpenClaw 上游仓库中的 PR / commit 回灌到本地安装环境**。

这个 Skill 提炼自一次真实操作流程，当时实际完成了：
- 分析 OpenClaw 上游 GPT-5.4 支持 PR，
- 对齐本机已安装 OpenClaw 的版本基线，
- cherry-pick 上游 merge commit，
- 处理冲突，
- 跑定向测试与 build，
- 将补丁版重新安装到全局 OpenClaw，
- 重启 gateway，
- 校验配置层与运行时层是否真正生效。

## 这个 Skill 适合解决什么问题

当你需要下面这些能力时，就适合使用它：
- 上游已经支持某个新模型，但你本地 OpenClaw 版本还没跟上；
- 上游某个 bugfix / feature 已经合并，你想提前在本地回灌；
- 你想判断某个上游 PR 能不能安全地打到当前本机安装版本上；
- 你希望把“分析 PR → 打补丁 → 测试 → 安装 → 重启 → 验证”的流程标准化、可复用。

典型场景：
- “OpenClaw GitHub 上已经有 GPT-5.4 支持的 PR，你去分析它，并在我当前本机安装版本基础上补进去。”

## 仓库结构

```text
openclaw-upstream-pr-backport/
  SKILL.md
  references/
    workflow.md
    verification.md
```

## Skill 的核心能力

这个 Skill 会指导代理按顺序完成：
1. 检测本机 OpenClaw 基线版本；
2. 确认准确的上游 PR / merge commit；
3. 在安全目录中克隆源码；
4. 应用上游补丁；
5. 谨慎解决冲突；
6. 先跑定向验证，再跑更宽的验证；
7. 把补丁版安装到真实运行环境；
8. 重启 gateway；
9. 同时验证配置层和运行时层；
10. 清晰输出风险点与残留 caveat。

## 使用方法

### 方式 A：复制到你的 OpenClaw workspace

把 `openclaw-upstream-pr-backport/` 整个目录复制到你的 OpenClaw skills 目录。

示例：

```bash
mkdir -p ~/.openclaw/workspace/skills
cp -R openclaw-upstream-pr-backport ~/.openclaw/workspace/skills/
```

然后你可以这样对代理说：

```text
分析 OpenClaw 上游关于某功能的 PR，把它回灌到我本地安装环境，跑验证，重新安装，重启并确认是否生效。
```

### 方式 B：直接跟踪这个 GitHub 仓库

```bash
git clone https://github.com/<你的账号>/openclaw-upstream-pr-backport-skill.git
```

然后把 Skill 目录同步到你的 OpenClaw workspace。

## 为什么要做这个 Skill

OpenClaw 迭代很快。很多时候，上游仓库已经有修复或新能力，但你机器上跑的正式版本还没发布到位。这个 Skill 的意义，就是把一套真实验证过的“本地回灌流程”沉淀下来，避免盲目硬改。

## 说明

- 这个仓库包含 Skill 本体和对外公开说明文档；
- Skill 本体保持尽量精炼、偏执行导向；
- 它**不会默认假设**所有上游 PR 都能无冲突回灌，验证本身就是流程的一部分。

## 后续可增强方向

- 增加打包后的 `.skill` 产物；
- 增加自动化辅助脚本，减少重复命令；
- 增加自动生成回滚方案的能力。
