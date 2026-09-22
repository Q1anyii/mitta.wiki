# MCP 工具集成

## 设计

第三方 MCP Server **免改代码接入**：在 `resources/config/mcp_servers.json` 里加 JSON 条目即可，不需要动 Python 代码。

```json
{
  "name": "filesystem",
  "command": ["npx", "-y", "@modelcontextprotocol/server-filesystem", "/data"],
  "transport": "stdio"
}
```

## 内置 8 台 Server

| Server | 职责 |
|---|---|
| filesystem | 文件读写 |
| mittatools | 本地工具集（Bing 搜索 / fetch_url / git / 文件搜索） |
| context7 | 文档检索 |
| sqlite | SQLite 数据库查询 |
| dbhub | 通用数据库查询 |
| memory | 持久记忆 |
| sequential-thinking | 推理链 |
| time | 时间工具 |

## 用户自定义 MCP

除内置 8 台外，用户可在设置页添加自己的 MCP Server：

- **存储**：配置存 PostgreSQL，按用户隔离，互不影响
- **热重载**：保存后调 `/api/mcp/reload` 即时生效，不用重启
- **传输**：支持 `stdio`（本地子进程）和 `sse`（远程 HTTP）两种
- **第一方常驻 / 第三方懒加载**：内置 server 启动时即连，用户自定义 server 首次调用工具时才连，省冷启动时间

## 安全校验（接入前置）

所有外部 MCP 配置在加载时过四层校验：

1. **命令白名单**：只允许 `npx` / `uvx` / 已知 Python 可执行文件，拦截 `sh -c`、`bash -c`、`--eval` 等危险 flag
2. **包名校验**：npm/PyPI 包名必须在允许列表
3. **敏感变量拦截**：env 中含 `SECRET` / `TOKEN` / `KEY` 时拦截
4. **SSE 白名单**：sse transport 只允许内网/HTTPS 目标，防 SSRF

## 工具装配

工具召回 = **规则层 + 语义层并集**：
- 规则层：tags 命中
- 语义层：工具描述向量索引
- 语义层异常自动降级规则层并熔断

## 结果处理

- **长度截断**：工具返回结果按字符数截断，防止撑爆上下文
- **异常兜底**：工具调用失败返回结构化错误，不让 LLM 看到裸 traceback
- **循环硬熔断**：llm_node 计数同一工具重复调用次数，超上限或连续重复调用时直接剥空 `AIMessage.tool_calls`（代码层，不靠提示词）

## 端点鉴权

`/mcp` 端点单独 JWT 鉴权中间件（`mcp_auth_middleware.py`），不裸奔。
