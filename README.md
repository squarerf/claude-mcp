# Claude MCP 配置

Claude Code 的 MCP（Model Context Protocol）服务器配置集合。

## 使用方式

将 `.mcp.json` 复制到 `~/.claude/` 目录下，重启 Claude Code 即可生效。

```bash
# 复制配置文件
cp .mcp.json ~/.claude/.mcp.json

# 或创建符号链接（推荐，方便同步更新）
# Windows (管理员 PowerShell)
New-Item -ItemType SymbolicLink -Path "$env:USERPROFILE\.claude\.mcp.json" -Target "E:\path\to\claude-mcp\.mcp.json"

# Linux/Mac
ln -s /path/to/claude-mcp/.mcp.json ~/.claude/.mcp.json
```

---

## 已安装 MCP 服务器

### 网络与搜索

#### `fetch` — 网页抓取

- **包名**：`@mokei/mcp-fetch`
- **功能**：抓取网页内容，支持 HTML 转 Markdown
- **场景**：获取网页信息、API 文档、在线资源

#### `brave-search` — Brave 搜索

- **包名**：`@modelcontextprotocol/server-brave-search`
- **功能**：使用 Brave Search API 进行网页搜索
- **配置**：需要设置 `BRAVE_API_KEY` 环境变量
- **获取 API Key**：https://brave.com/search/api/
- **场景**：实时搜索、获取最新信息

#### `semantic-scholar` — 学术文献搜索

- **包名**：`aira-semanticscholar`
- **功能**：搜索学术论文、获取引用信息
- **API**：Semantic Scholar API（免费）
- **场景**：学术研究、文献检索、引用验证

#### `doi-check` — DOI 验证

- **包名**：`@iflow-mcp/tfscharff-doi-mcp`
- **功能**：验证 DOI 是否有效、获取论文元数据
- **场景**：学术引用验证、论文信息获取

---

### 系统工具

#### `memory` — 持久化记忆

- **包名**：`@modelcontextprotocol/server-memory`
- **功能**：跨会话持久化存储信息
- **场景**：记住用户偏好、项目上下文、重要信息

#### `git` — Git 操作

- **包名**：`@cyanheads/git-mcp-server`
- **功能**：Git 仓库操作（提交、分支、差异等）
- **场景**：版本控制、代码管理

#### `screenshot` — Windows 截图

- **包名**：`mcp-windows-screenshot`
- **功能**：Windows 系统截图
- **场景**：UI 验证、bug 报告、屏幕捕获

#### `sequential-thinking` — 顺序思维

- **包名**：`@modelcontextprotocol/server-sequential-thinking`
- **功能**：结构化思维链，逐步推理
- **场景**：复杂问题分析、多步骤推理、决策制定

---

## 配置说明

### 环境变量

部分 MCP 需要配置环境变量：

```json
{
  "mcpServers": {
    "brave-search": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-brave-search"],
      "env": {
        "BRAVE_API_KEY": "your-api-key-here"
      }
    }
  }
}
```

### 自定义 MCP

添加新的 MCP 服务器：

```json
{
  "mcpServers": {
    "my-mcp": {
      "command": "npx",
      "args": ["-y", "my-mcp-package"],
      "env": {
        "API_KEY": "optional-key"
      }
    }
  }
}
```

---

## 常用 MCP 资源

| 类别 | MCP | 说明 |
|------|-----|------|
| 搜索 | brave-search | 网页搜索 |
| 学术 | semantic-scholar | 学术论文 |
| 学术 | doi-check | DOI 验证 |
| 网络 | fetch | 网页抓取 |
| 记忆 | memory | 持久化存储 |
| 版本控制 | git | Git 操作 |
| 系统 | screenshot | 截图 |
| 思维 | sequential-thinking | 结构化推理 |

## 相关链接

- [MCP 官方文档](https://modelcontextprotocol.io/)
- [MCP 服务器列表](https://github.com/modelcontextprotocol/servers)
- [Claude Code 文档](https://docs.anthropic.com/en/docs/claude-code)

## 许可

MIT License
