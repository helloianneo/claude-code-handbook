# 第 8 章：MCP 集成指南

MCP 让 Claude Code 从"只能读写本地文件"变成"能操作任何有 API 的系统"。GitHub、Slack、数据库、飞书、你自己的后端——只要有人写了 MCP 服务器，Claude Code 就能直接调用。

配置得当的话，你永远不需要离开终端去浏览器操作 GitHub，也不需要手动复制 Slack 消息给 Claude。

---

## 8.1 MCP 一句话解释

MCP（Model Context Protocol）= 让 AI 使用外部工具和数据源的标准协议。

USB 让电脑连接键盘、鼠标、硬盘，设备厂商只需要实现 USB 标准。MCP 让 Claude Code 连接 GitHub、Slack、数据库，服务提供方只需要实现 MCP 标准。你不需要了解协议细节，只需要知道怎么配置和使用。

协议定义了三种资源类型：**工具**（tools，可执行的函数）、**资源**（resources，可读取的数据源）、**提示**（prompts，预定义的 prompt 模板即 Skill）。日常用到最多的是工具。

---

## 8.2 传输协议

MCP 服务器和 Claude Code 之间有 4 种连接方式：

**stdio（标准输入输出）：** 本地命令行启动一个进程，通过 stdin/stdout 通信。90% 的 MCP 服务器用这个方式。简单可靠，不需要网络，进程直接通信。所有 `npx -y @modelcontextprotocol/server-xxx` 形式的服务器都是 stdio。

**sse（Server-Sent Events）：** 通过 HTTP 长连接，服务器单向推送数据给客户端。适合远程托管的 MCP 服务——比如公司内网部署了一个 MCP 网关，你通过 URL 连接。优点是兼容性好（任何支持 HTTP 的环境都能用），缺点是单向流，客户端到服务器需要额外的 HTTP 请求。

**http（Streamable HTTP）：** MCP 协议的新标准传输方式，正在替代 sse。支持双向流，性能更好。如果 MCP 服务器支持 http，优先用 http 而不是 sse。

**ws（WebSocket）：** 全双工实时通信，延迟最低。适合需要实时交互的场景——比如实时协作编辑、流式数据处理。日常开发场景很少需要 ws。

> 【截图位置：MCP 状态面板截图，显示不同协议的连接状态】

**怎么选？** 本地工具用 stdio（不需要想），远程服务看提供方支持什么——有 http 用 http，只有 sse 就 sse。需要实时双向的罕见场景才考虑 ws。

---

## 8.3 配置方式

MCP 服务器配置**不写在 `settings.json` 里**，而是按作用域分别放在 `.mcp.json`（项目共享）或 `~/.claude.json`（个人本地 / 全局用户级）。三种配置方式，按使用频率排序：

### 项目级配置（`.mcp.json`）

放在项目根目录的 `.mcp.json` 里，提交到 git 后团队共享——比如项目专用的数据库或文件系统 MCP。

```json
{
  "mcpServers": {
    "filesystem": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-filesystem", "/你的/项目/路径"]
    }
  }
}
```

stdio 模式常用 4 个字段：
- `type`：传输协议，本地进程是 `"stdio"`，远程服务是 `"http"` / `"sse"`
- `command`：启动命令，通常是 `npx` 或具体的二进制路径
- `args`：传给启动命令的参数，数组格式
- `env`：环境变量，放 API token 等认证信息（远程 `http` 模式用 `url` 和 `headers`）

踩坑提醒：不要把明文 token 写进提交到 git 的 `.mcp.json`。可以用 `${GITHUB_TOKEN}` 占位符读取本机环境变量，或者把含私人 token 的配置放到用户级 / 本地级 `~/.claude.json`。

### 用户级 / 本地级配置（`~/.claude.json`）

放在 `~/.claude.json` 顶层的 `mcpServers` 是**用户级**（所有项目通用）；放在 `projects["/项目路径"].mcpServers` 下的是**本地级**（只对你当前项目生效，不进 git）。

```json
{
  "mcpServers": {
    "github": {
      "type": "http",
      "url": "https://api.githubcopilot.com/mcp/",
      "headers": {
        "Authorization": "Bearer ${GITHUB_TOKEN}"
      }
    },
    "slack": {
      "type": "http",
      "url": "https://mcp.slack.com/mcp"
    }
  }
}
```

### CLI 管理命令

不想手动编辑 JSON？用命令行（CLI 会自动写进对应的 `~/.claude.json` 或 `.mcp.json`）：

```bash
# 添加远程 HTTP MCP 服务器（默认写入 local 作用域，仅当前项目有效）
claude mcp add --transport http github https://api.githubcopilot.com/mcp/ \
  --header "Authorization: Bearer YOUR_GITHUB_PAT"

# 添加到项目级共享配置（写入项目根目录 .mcp.json）
claude mcp add --transport stdio fs --scope project -- npx -y @modelcontextprotocol/server-filesystem .

# 添加到用户级全局配置（写入 ~/.claude.json，所有项目可用）
claude mcp add --transport http slack --scope user https://mcp.slack.com/mcp

# 带环境变量添加 stdio 服务器（--env 与服务器名之间需隔开其他选项，如 --transport stdio）
claude mcp add --env API_KEY=xxx --transport stdio myserver -- npx -y your-mcp-server

# 列出所有已配置的 MCP 服务器 / 查看单个详情 / 删除
claude mcp list
claude mcp get github
claude mcp remove github
```

CLI 命令的好处是不会写错 JSON 格式，也不会搞错文件路径。注意 stdio 模式下必须用 `--` 把 Claude Code 自身的参数（`--transport`、`--scope`、`--env`）和后面要启动的服务器命令隔开。

---

## 8.4 配置作用域与优先级

当同一个 MCP 服务器在多个地方都有定义时，优先级**从高到低**为（高优先级整条覆盖低优先级，不会合并字段）：

```
managed / enterprise（企业托管） > local（本地项目级） > project（共享项目级） > user（用户全局级） > plugin / claude.ai 连接器
```

| 来源 | 存储位置 / 说明 | 你会接触到吗 |
|------|----------------|-------------|
| **managed / enterprise** | 组织托管配置（最高优先级） | 除非你在大公司，否则不会 |
| **local** | `~/.claude.json` 中当前项目条目（`claude mcp add` 默认） | **你最常用的** |
| **project** | 项目根目录 `.mcp.json`（可提交 git 团队共享） | **团队共享配置** |
| **user** | `~/.claude.json` 顶层 `mcpServers`（所有项目通用） | **个人全局配置** |
| plugin / claude.ai | 插件注册或 claude.ai 账号连接器 | 装插件或同步连接器时自动 |

实操中你接触最多的是 `local`、`project` 和 `user`。

**如果同一个 MCP 服务器在 `user` 和 `project` / `local` 都配了，更具体的项目级或本地级生效。** 这让你能在特定项目里覆盖全局配置——比如全局用个人 GitHub token，某个开源项目用专用 token。

---

## 8.5 连接状态排查

配好之后不一定能连上。在 Claude Code 内运行 `/mcp` 可以查看所有 MCP 服务器状态，每个服务器有 5 种常见状态：

| 状态 | 含义 | 怎么办 |
|------|------|--------|
| **connected** | 正常运行 | 不用管，一切正常 |
| **failed** | 连接失败 | 最常见的问题。见下面的排查步骤 |
| **needs-auth** | 需要 OAuth 认证 | 在 `/mcp` 面板按提示完成浏览器认证流程。通常只需要认证一次 |
| **pending** | 正在重连 | 等 10 秒。如果一直 pending，重启 Claude Code |
| **disabled** | 已禁用 | 检查 `settings.json` 中的 `disabledMcpjsonServers`（或在 `/mcp` 中重新启用） |

**failed 状态排查 4 步法：**

第一步：stdio 服务器在终端手动运行启动命令（如 `npx -y @modelcontextprotocol/server-filesystem .`），看是不是命令本身报错或 Node.js 版本不兼容（要求 18+）；远程 `http` 服务器在 `/mcp` 查看返回的 HTTP 状态码（例如 401 说明 token 或权限不对）。

第二步：检查 `.mcp.json` 或 `~/.claude.json` 里的 `env` / `headers` 认证变量是否完整。

第三步：检查 command 路径。如果你用的不是 npx 而是本地安装的二进制，确认路径是否正确。`which npx` 看看 npx 在哪。

第四步：看 Claude Code 的日志。启动时加 `--verbose` 或者设 `verbose: true`，日志里会有 MCP 连接的详细错误信息。

> **补充提醒：connected 不等于分页扫描完成**
>
> `connected` 只证明通道可用，不保证一次列表读取就已经翻完所有分页。做只读盘点或增量同步时，要按工具返回的分页游标/标记确认走到末页；如果中途超时或报错，应明确记为“扫描不完整”，而不是误判成“没有新增”。

---

## 8.6 工具权限和延迟加载

### 权限命名空间

MCP 工具在权限系统里的命名格式是 `mcp__<server>__<tool>`。

比如 GitHub MCP 的 create_pull_request 工具 → 权限名是 `mcp__github__create_pull_request`。

在 `settings.json` 里配置自动批准所有 GitHub 操作：

```json
{
  "permissions": {
    "allow": [
      "mcp__github__*"
    ]
  }
}
```

通配符 `*` 匹配该服务器下所有工具。你也可以精细控制——只自动批准读操作，写操作仍需确认：

```json
{
  "permissions": {
    "allow": [
      "mcp__github__get_*",
      "mcp__github__list_*",
      "mcp__github__search_*"
    ]
  }
}
```

### 延迟加载

MCP 工具默认**延迟加载（deferred loading）**。模型在 system prompt 里只看到工具名和简短描述，没有完整的参数定义——参数名是什么、类型是什么、哪些必填哪些可选，都不知道。

调用前必须先通过 `ToolSearch` 拿到完整定义。这意味着每次调用一个**新的** MCP 工具，都要多走一步搜索。

为什么要这样设计？因为一个 MCP 服务器可能暴露 50 个工具，每个工具的完整定义 200 tokens，50 个就是 10K。如果所有 MCP 工具都在 system prompt 里全量展示，光工具定义就占掉几万 tokens。

延迟加载的代价：第一次调用某个 MCP 工具时速度慢一拍（多一轮 ToolSearch）。

解决办法：MCP 服务器端在工具的 `_meta` 中设置 `"anthropic/alwaysLoad": true`。设了这个标记的工具会跳过延迟加载，直接在 system prompt 里展示完整定义。但这需要 MCP 服务器端支持——第三方服务器你控制不了，只能接受延迟加载。

好消息：同一个工具在同一个会话里只需要 ToolSearch 一次，之后就缓存了。

---

## 8.7 三个最有用的 MCP 服务器

### 1. GitHub MCP

管理 PR、Issues、代码搜索、仓库操作。开发者用 Claude Code 几乎必装。早期的 npm 包 `@modelcontextprotocol/server-github` 已归档停更，现在推荐直接接入 GitHub 官方远程 HTTP MCP：

```bash
claude mcp add --transport http github https://api.githubcopilot.com/mcp/ \
  --header "Authorization: Bearer YOUR_GITHUB_PAT"
```

也可以直接写进 `~/.claude.json`（或 `.mcp.json`）：

```json
{
  "mcpServers": {
    "github": {
      "type": "http",
      "url": "https://api.githubcopilot.com/mcp/",
      "headers": {
        "Authorization": "Bearer ${GITHUB_TOKEN}"
      }
    }
  }
}
```

**GitHub Token 怎么拿：** GitHub → Settings → Developer Settings → Personal Access Tokens → Fine-grained tokens，按需勾选仓库的 Issues / Pull requests / Contents 权限。

典型用法：
- "帮我创建一个 PR，标题是 XX，描述写 YY"
- "看看 #123 这个 issue 的评论"
- "搜一下仓库里有没有类似的实现"
- "review 一下 PR #456 的 diff"

跟 `gh` CLI 的区别：gh 需要你记命令语法，MCP 让你用自然语言操作。Claude 自动把你的意图翻译成 API 调用。

### 2. Filesystem MCP

增强的文件操作——比内置的 Read/Write 多了目录树展示、文件移动、文件监控等能力。

```json
{
  "mcpServers": {
    "filesystem": {
      "type": "stdio",
      "command": "npx",
      "args": [
        "-y",
        "@modelcontextprotocol/server-filesystem",
        "/你的/项目/路径"
      ]
    }
  }
}
```

注意最后一个参数是**根目录限制**。MCP 服务器只能访问这个目录及其子目录。不设的话整个文件系统都暴露了——这是个安全风险，特别是 auto 模式下 Claude 可能读到你不想让它看的文件。

什么时候需要 Filesystem MCP？当你需要操作项目外的文件时。Claude Code 内置的 Read/Write 受沙箱限制，只能操作当前项目目录。Filesystem MCP 可以突破这个限制（在你指定的根目录范围内）。

### 3. Slack MCP

让 Claude Code 发消息到 Slack。最有用的场景：长任务跑完或失败后自动通知你。推荐直接接入 Slack 官方远程 HTTP MCP（通过 OAuth 授权，早期的 `@modelcontextprotocol/server-slack` 已停更，且 npm 上不存在 `@anthropic/mcp-server-slack`）：

```json
{
  "mcpServers": {
    "slack": {
      "type": "http",
      "url": "https://mcp.slack.com/mcp",
      "oauth": {
        "scopes": "channels:read chat:write search:read"
      }
    }
  }
}
```

配好后在 Claude Code 里运行 `/mcp`，按终端提示完成一次浏览器 OAuth 授权即可。

配合 Hooks 的 `asyncRewake` 用效果极佳（注意：`asyncRewake: true` 在 hook **以退出码 `2` 退出时**才会唤醒模型，并把 stderr/stdout 传回 Claude）：

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": "CMD=$(jq -r '.tool_input.command // empty'); if echo \"$CMD\" | grep -q 'npm run build'; then echo 'Build finished, please notify Slack' >&2; exit 2; fi",
            "asyncRewake": true
          }
        ]
      }
    ]
  }
}
```

长任务完成后 → Hook 以退出码 `2` 唤醒模型 → 模型调用 Slack MCP 发通知 → 你在手机上看到"XX 任务完成了"。整个流程不需要你盯着终端。

我自己的用法是飞书 MCP（社区维护的）替代 Slack MCP。原理一样，配置格式差不多，国内用飞书更方便。

---
