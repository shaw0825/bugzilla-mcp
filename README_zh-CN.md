# Bugzilla MCP 服务

[![PyPI](https://img.shields.io/pypi/v/bugzilla-mcp)](https://pypi.org/project/bugzilla-mcp/)
[![Python](https://img.shields.io/pypi/pyversions/bugzilla-mcp)](https://pypi.org/project/bugzilla-mcp/)
[![License](https://img.shields.io/pypi/l/bugzilla-mcp)](https://github.com/SanthoshSiddegowda/bugzilla-mcp/blob/main/LICENSE)
[![Tests](https://github.com/SanthoshSiddegowda/bugzilla-mcp/actions/workflows/tests.yml/badge.svg)](https://github.com/SanthoshSiddegowda/bugzilla-mcp/actions/workflows/tests.yml)

一个 MCP 服务，让 Claude 和其他 AI 助手能够搜索、读取、分类和处理任意 Bugzilla 5.0+ 实例中的 bug。

- **运行在你的机器上**：你的 Bugzilla API 密钥绝不会离开本机。
- **默认只读**：修改 Bugzilla 的工具默认关闭，需手动开启；`update_bug` 支持预演（dry run）。
- **为分类处理而生**：批量读取、历史记录、重复项、分类，以及以图片形式呈现的截图。

📖 **文档：** [bugzilla-mcp.vercel.app](https://bugzilla-mcp.vercel.app/getting-started/installation)

[English](README.md) | 简体中文

## 环境要求

建议先本地部署；也可以使用[托管服务](#托管服务-fastmcp-cloud)免安装试用。

| | 本地（推荐） | 托管 |
|---|---|---|
| Bugzilla | 5.0+，且启用 REST API | 相同，但需能从公网访问 |
| API 密钥 | [从你的 Bugzilla 获取](#api-密钥) | 相同 |
| 本机依赖 | [uv](https://docs.astral.sh/uv/getting-started/installation/) 或 [pipx](#pipx)（Claude Desktop 一键安装无需任何依赖） | 无 |
| MCP 客户端 | 任意支持 stdio 服务的客户端 | 任意支持 HTTP 传输和自定义请求头的客户端 |
| 你的 API 密钥 | 保留在本机 | 经过 `bugzilla.fastmcp.app` 中转 |
| 下载附件 | 支持 | 不支持 |

## 安装

### Claude Desktop：一键安装

1. 从最新版本下载 **[bugzilla-mcp.mcpb](https://github.com/SanthoshSiddegowda/bugzilla-mcp/releases/latest/download/bugzilla-mcp.mcpb)**。
2. 双击它（或打开 **设置 → 扩展** 在此安装）。
3. 输入你的 Bugzilla URL 和 [API 密钥](#api-密钥)。除非你希望 Claude 修改 bug，否则请保持勾选 **只读**。

无需 Python 或终端。Claude Desktop 会将 API 密钥作为密钥存储。

### Claude Code

先安装一次 [uv](https://docs.astral.sh/uv/getting-started/installation/)，然后：

```bash
claude mcp add bugzilla --scope user \
  -e BUGZILLA_URL=https://bugzilla.example.com \
  -e BUGZILLA_API_KEY=your-api-key \
  -- uvx bugzilla-mcp
```

在 `bugzilla-mcp` 后添加 `--allow-writes` 可启用写入工具。用 `claude mcp list` 检查。

### Cursor、VS Code 及其他 MCP 客户端

```json
{
  "mcpServers": {
    "bugzilla": {
      "command": "uvx",
      "args": ["bugzilla-mcp"],
      "env": {
        "BUGZILLA_URL": "https://bugzilla.example.com",
        "BUGZILLA_API_KEY": "your-api-key"
      }
    }
  }
}
```

如果客户端找不到 `uvx`（桌面应用不一定会加载 shell 的 `PATH`），请使用 `which uvx` 得到的完整路径。

### WorkBuddy

在 `~/.workbuddy/mcp.json` 的 `mcpServers` 中添加（凭证通过 `env` 注入，默认只读）：

```json
{
  "mcpServers": {
    "bugzilla": {
      "type": "stdio",
      "command": "uvx",
      "args": ["bugzilla-mcp"],
      "env": {
        "BUGZILLA_URL": "https://bugzilla.example.com",
        "BUGZILLA_API_KEY": "your-api-key",
        "BUGZILLA_READ_ONLY": "true"
      },
      "timeout": 120000
    }
  }
}
```

如果桌面端找不到 `uvx`，把 `command` 换成 `which uvx` 的完整路径。更多方案（本地源码、HTTP 模式）见 [workbuddy.mcp.example.json](workbuddy.mcp.example.json)。新增连接器后需在连接器管理页点「信任/启用」才会生效。

> 企业内网 Bugzilla 若使用自签名/私有 CA，本仓库的补丁会让 httpx 信任操作系统证书库（保持 TLS 校验开启），因此内网证书也能正常工作。

### pipx

[pipx](https://pipx.pypa.io/) 会把 `bugzilla-mcp` 安装到独立环境，并将命令加入你的 `PATH`：

```bash
brew install pipx && pipx ensurepath   # macOS；Linux/Windows 见 pipx 文档
pipx install bugzilla-mcp
bugzilla-mcp --help
```

然后用 `bugzilla-mcp` 作为客户端命令，替代 `uvx bugzilla-mcp`：

```bash
claude mcp add bugzilla --scope user \
  -e BUGZILLA_URL=https://bugzilla.example.com \
  -e BUGZILLA_API_KEY=your-api-key \
  -- bugzilla-mcp
```

如果桌面应用找不到它，使用 `which bugzilla-mcp` 的完整路径（通常是 `~/.local/bin/bugzilla-mcp`）。用 `pipx upgrade bugzilla-mcp` 升级。

需要 Python 3.12+。如果 pipx 报 *"No matching distribution found"*，说明它用的是旧版 Python（macOS 自带 `python3` 是 3.9）：执行 `pipx install --python python3.12 bugzilla-mcp`。

### 配置项

| 设置 | 方式 | 默认值 |
|---|---|---|
| Bugzilla URL | `BUGZILLA_URL` | 必填 |
| API 密钥 | `BUGZILLA_API_KEY`（仅环境变量或 `.env`，绝不要用命令行参数） | 必填 |
| 写入工具 | `--allow-writes` 或 `BUGZILLA_READ_ONLY=false` | 关闭 |
| 移除工具 | `BUGZILLA_DISABLED_TOOLS=update_bug,create_bug` | 无 |
| 请求超时（秒） | `BUGZILLA_TIMEOUT` | 30 |
| 多用户 HTTP 服务 | `bugzilla-mcp --transport http --host 0.0.0.0 --port 8000` | stdio |

全部配置项见[配置文档](https://bugzilla-mcp.vercel.app/getting-started/configuration)。

### API 密钥

在 Bugzilla 的 **首选项 → API Keys** 中创建（`https://your-bugzilla/userprefs.cgi?tab=apikey`）。该密钥拥有与你账号相同的权限，因此使用权限受限的专用账号最安全。

## 工具

共 28 个工具，按用途分组。完整参考：[使用文档](https://bugzilla-mcp.vercel.app/getting-started/usage)。

| 分组 | 工具 |
|---|---|
| 读取 | `bug_info`（默认精简，`full` / `include_fields`）、`bug_comments`、`bug_history`、`bug_dependencies`、`duplicate_chain`、`bug_url`、`server_url` |
| 搜索 | `bugs_quicksearch`、`bugs_advanced_search`、`learn_quicksearch_syntax` |
| 附件 | `bug_attachments`、`get_attachment`（图片以图片形式返回，日志和补丁以文本返回）、`upload_attachment` |
| 批量与分类 | `bugs_info`、`bugs_comments`、`bugs_analysis_context`、`classify_bugs_heuristics`、`analyze_bugs_statistics` |
| 用户与产品 | `get_user`、`search_users`、`list_products`、`get_product_components` |
| 修改（开启写入后才可用） | `update_bug`（支持 `dry_run`）、`create_bug`、`add_comment`、`tag_comment` |
| 仅本地 | `download_attachments`、`download_attachment`（保存到磁盘） |

每个工具都带有 MCP 提示（只读 / 破坏性），因此客户端可以直接执行读取操作，并在修改前进行确认。

## 托管服务（FastMCP Cloud）

无需安装：连接到托管在 FastMCP Cloud 的 **`https://bugzilla.fastmcp.app/mcp`**，并通过请求头发送你的凭证。

| 请求头 | 必填 | 值 |
|---|---|---|
| `api_key` | 是 | 你的 Bugzilla API 密钥 |
| `bugzilla_url` | 是 | 你的 Bugzilla 基础 URL（5.0+） |
| `read_only` | 否 | `false` 启用写入工具（默认 `true`） |

> 你的 API 密钥在发往 Bugzilla 的途中会经过托管服务器。它适合试用；日常使用建议[本地安装](#安装)。

**Claude Code**

```bash
claude mcp add --transport http bugzilla https://bugzilla.fastmcp.app/mcp --scope user \
  --header "api_key: your-api-key" \
  --header "bugzilla_url: https://bugzilla.example.com"
```

**Claude Desktop**（通过 [`mcp-remote`](https://www.npmjs.com/package/mcp-remote)，需要 Node.js）

```json
{
  "mcpServers": {
    "bugzilla": {
      "command": "npx",
      "args": [
        "-y", "mcp-remote", "https://bugzilla.fastmcp.app/mcp",
        "--header", "api_key:your-api-key",
        "--header", "bugzilla_url:https://bugzilla.example.com"
      ]
    }
  }
}
```

**Cursor**（`.cursor/mcp.json`）

```json
{
  "mcpServers": {
    "bugzilla": {
      "url": "https://bugzilla.fastmcp.app/mcp",
      "headers": {
        "api_key": "your-api-key",
        "bugzilla_url": "https://bugzilla.example.com"
      }
    }
  }
}
```

**VS Code**（`.vscode/mcp.json`）

```json
{
  "servers": {
    "bugzilla": {
      "type": "http",
      "url": "https://bugzilla.fastmcp.app/mcp",
      "headers": {
        "api_key": "your-api-key",
        "bugzilla_url": "https://bugzilla.example.com"
      }
    }
  }
}
```

在请求头中加入 `read_only: false`（`mcp-remote` 用 `"--header", "read_only:false"`）即可启用写入工具。更多内容：[托管服务](https://bugzilla-mcp.vercel.app/getting-started/configuration#hosted-server)。

## 安全

- 服务以只读模式启动。仅为确实需要修改 bug 的账号开启写入。
- 使用权限受限的 Bugzilla 专用账号；绝不要使用管理员账号。
- 你的密钥通过 `X-BUGZILLA-API-KEY` 请求头发给 Bugzilla。原生 Bugzilla 5.0/5.2 会忽略该请求头，因此会回退到 `?api_key=`（已废弃；请避免查询字符串出现在 Web 服务器的访问日志中）。

更多内容：[安全文档](https://bugzilla-mcp.vercel.app/getting-started/security)。

## 开发

```bash
git clone https://github.com/SanthoshSiddegowda/bugzilla-mcp.git
cd bugzilla-mcp
uv sync --all-extras
uv run pytest tests
uv run bugzilla-mcp --help
```

贡献者说明见 [CLAUDE.md](https://github.com/SanthoshSiddegowda/bugzilla-mcp/blob/main/CLAUDE.md)。发布 GitHub Release 时会自动发布到 PyPI 并附带 Claude Desktop 扩展。

## 致谢

灵感来自 [Sai Karthik 的 mcp-bugzilla](https://kskarthik.gitlab.io/logs/mcp-server-bugzilla/)。感谢他与 MCP 社区分享成果。在找 openSUSE 的服务？那是另一个项目 [`mcp-bugzilla`](https://github.com/openSUSE/mcp-bugzilla)。

## 许可证

[Apache 2.0](https://github.com/SanthoshSiddegowda/bugzilla-mcp/blob/main/LICENSE)
