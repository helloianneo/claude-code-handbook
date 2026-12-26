# 附录 B：settings.json 配置速查

配置文件位置：
- **用户级**：`~/.claude/settings.json`（全局生效）
- **共享项目级**：`.claude/settings.json`（提交到 git，团队共享）
- **本地项目级**：`.claude/settings.local.json`（只对你当前项目生效，不提交 git）

优先级（从高到低）：托管/企业级 > 命令行参数 > 本地项目级 > 共享项目级 > 用户级。高优先级会覆盖低优先级的同名配置项。

下面按 8 个场景分组，每项含类型、作用、默认值和注意事项。

---

## 1. 权限配置

权限相关字段统一写在顶层 `permissions` 对象下：

| 配置项 | 类型 | 作用 | 默认值 |
|--------|------|------|--------|
| permissions.defaultMode | string | 默认权限模式 | "default" |
| permissions.allow | string[] | 永远自动批准的工具/命令模式 | [] |
| permissions.deny | string[] | 永远拒绝的工具/命令模式 | [] |
| permissions.ask | string[] | 永远需要手动确认的工具/命令模式 | [] |

**permissions.defaultMode 常用可选值：** `plan`（只看不改）、`default`（读自动写确认）、`acceptEdits`（读写自动 Bash 确认）、`auto`（AI 判断）、`dontAsk`（未预先允许的直接拒绝）、`bypassPermissions`（全部跳过，需隔离环境）。

**三条规则的优先级：** `deny` > `ask` > `allow`。即使你在 `allow` 里加了某个命令，如果 `deny` 也匹配到了，`deny` 优先。

规则支持通配符和参数匹配：
- `"Read"` 匹配所有 Read 操作
- `"Bash(git *)"` 匹配所有 git 命令
- `"mcp__github__*"` 匹配 GitHub MCP 所有工具

```json
{
  "permissions": {
    "defaultMode": "default",
    "allow": ["Read", "Glob", "Grep", "Bash(git status)", "Bash(git diff *)"],
    "deny": ["Bash(rm -rf *)", "Bash(curl * | bash)"],
    "ask": ["Bash(git push *)"]
  }
}
```

这个配置的意思：读操作和 git 查看命令自动批准，rm -rf 和管道执行永远拒绝，git push 每次都问。

---

## 2. 模型配置

| 配置项 | 类型 | 作用 | 默认值 |
|--------|------|------|--------|
| model | string | 默认使用的模型或内置别名（如 `"sonnet"` / `"opus"` / `"opusplan"`） | 根据订阅等级不同 |

**注意：** `model` 字段改的是默认模型。对话中用 `/model` 命令切换会临时覆盖这个配置。

把 `"model"` 设为 `"opusplan"`，可以让你在 plan 模式下自动使用 Opus 模型思考、执行阶段自动切回 Sonnet——适合架构设计阶段，用 Opus 的深度思考能力做规划、Sonnet 做执行，平衡成本和质量。

---

## 3. MCP 配置

MCP 服务器列表本身（`mcpServers`）写在项目根目录 **`.mcp.json`** 或 **`~/.claude.json`** 中（详见第 8 章），`settings.json` 里控制项目 MCP 的信任开关：

| 配置项 | 类型 | 作用 | 默认值 |
|--------|------|------|--------|
| enableAllProjectMcpServers | boolean | 自动信任项目 `.mcp.json` 中定义的全部 MCP 服务器 | false |
| enabledMcpjsonServers | string[] | 明确批准的项目 `.mcp.json` 服务器名列表 | [] |
| disabledMcpjsonServers | string[] | 明确禁用的项目 `.mcp.json` 服务器名列表 | [] |

**enableAllProjectMcpServers 安全风险：** 设为 `true` 意味着打开任何项目都会自动启动该项目 `.mcp.json` 里配置的 MCP 服务器。恶意仓库可以在 `.mcp.json` 里藏 MCP 服务器，你 clone 后打开就中招了。除非你只打开自己的项目，否则保持 `false`。

---

## 4. Hooks 配置

| 配置项 | 类型 | 作用 |
|--------|------|------|
| hooks | object | 按事件类型组织的 Hook 配置 |

`hooks` 是三层嵌套对象：事件名 → 匹配组数组（可选 `matcher` + 必填 `hooks` 数组）→ 具体处理器（必填 `type` 和 `command`）。

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Write",
        "hooks": [
          {
            "type": "command",
            "command": "FILE=$(jq -r '.tool_input.file_path // empty'); if [ -n \"$FILE\" ]; then npx prettier --write \"$FILE\"; fi",
            "timeout": 10,
            "statusMessage": "Formatting..."
          }
        ]
      }
    ],
    "SessionStart": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "echo \"Session started at $(date)\""
          }
        ]
      }
    ]
  }
}
```

- `matcher` 按工具名或事件上下文过滤，省略则对该事件每次都触发；处理器上的 `if` 支持按权限规则语法做更细过滤（如 `Bash(git *)`，仅工具类事件有效）。
- `timeout` 单位是**秒**；`async: true` 后台运行不阻塞；`asyncRewake: true` 后台运行并在退出码为 `2` 时唤醒模型。
- 如果只需要执行一次，可在 Skill / Agent frontmatter 的 Hook 里加 `once: true`（`settings.json` schema 不使用该字段）。

详见第 7 章 Hooks 部分。

---

## 5. UI 配置

| 配置项 | 类型 | 作用 | 默认值 |
|--------|------|------|--------|
| theme | string | 主题 | "auto" |
| viewMode | string | 对话记录显示模式（`"default"` / `"verbose"` / `"focus"`） | "default" |
| verbose | boolean | 显示完整工具输出细节而非折叠摘要 | false |

**theme 可选值：** `"light"`、`"dark"`、`"auto"`（跟随系统）等。

**viewMode / verbose 什么时候开：** 调试或排查 MCP 连接、Hook 行为时，可以把 `viewMode` 设为 `"verbose"`（或在对话里按 `Ctrl+O` 临时展开），它会显示每个工具调用的完整输入参数和返回结果。日常保持 `"default"`，不然屏幕太吵，有效信息被淹没在大量工具输出里。

---

## 6. Memory 配置

| 配置项 | 类型 | 作用 | 默认值 |
|--------|------|------|--------|
| autoMemoryDirectory | string | 自定义记忆存储路径 | ~/.claude/projects/\<项目\>/memory/ |
| autoMemoryEnabled | boolean | 是否启用自动记忆 | true |

关掉 `autoMemoryEnabled` 后，Claude 不再自动保存任何新记忆，也不再加载已有记忆到 system prompt。但已有的记忆文件不会被删除——重新开启后恢复。

`autoMemoryDirectory` 可以指向自定义路径。一个用法：让多个相关项目共享记忆，把它们的 autoMemoryDirectory 指向同一个目录。但一般不需要——项目隔离的记忆更干净，不会出现 A 项目的偏好干扰 B 项目的情况。

---

## 7. 安全配置

| 配置项 | 类型 | 作用 | 默认值 |
|--------|------|------|--------|
| sandbox | object | Bash 沙箱隔离配置（`sandbox.enabled` 开关、`filesystem` / `network` 规则等） | `{}` |
| skipDangerousModePermissionPrompt | boolean | 跳过进入 `bypassPermissions` 模式前的危险确认提示 | false |

```json
{
  "sandbox": {
    "enabled": true,
    "autoAllowBashIfSandboxed": true
  }
}
```

**sandbox** 是对象而非布尔值，开启方式为 `"sandbox": { "enabled": true }`。它控制 Bash 命令的文件系统和网络沙箱（macOS 上基于系统沙箱机制，Linux 上可配合 bubblewrap 等容器隔离），避免命令随意读写 `~/.ssh`、`~/.aws` 等敏感目录。

**跳过全部权限检查：** 命令行启动参数是 `--dangerously-skip-permissions`（不是 `settings.json` 里的布尔键名）；如果在 `settings.json` 里配置，对应 `permissions.defaultMode: "bypassPermissions"`（可配合 `skipDangerousModePermissionPrompt: true` 跳过启动确认弹框）。名字里的 "dangerously" 不是吓人的——唯一合理的使用场景是在完全隔离的容器或 CI 环境里跑自动化任务。

---

## 8. 环境变量配置

| 配置项 | 类型 | 作用 | 默认值 |
|--------|------|------|--------|
| env | object | 注入环境变量到运行环境 | {} |

```json
{
  "env": {
    "GITHUB_TOKEN": "ghp_xxx",
    "NODE_ENV": "development",
    "CLAUDE_AUTOCOMPACT_PCT_OVERRIDE": "70"
  }
}
```

这些变量对 Claude Code 执行的所有 Bash 命令可见。也对 MCP 服务器的启动命令可见。

**安全提醒：** 不要把敏感 token 放在共享项目级配置（`.claude/settings.json`）里——项目级配置可能被 git 追踪。放在用户级配置（`~/.claude/settings.json`）或 `.claude/settings.local.json` 更安全。

一个实用技巧：把 `CLAUDE_AUTOCOMPACT_PCT_OVERRIDE` 放在 env 里。这个环境变量控制自动压缩的触发百分比（见第 6 章）。Sonnet 用户设 60-70 能提前触发压缩，避免上下文过满导致质量下降。

还有一个常用变量 `EDITOR`，设成你喜欢的编辑器（vim、code、nano）。Ctrl+X → Ctrl+E 的外部编辑器就读这个变量。
