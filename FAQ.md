# FAQ

## 这是什么项目？

Mitta 是一个 RAG + Agent 智能助理，后端 FastAPI + LangGraph，前端 Vue 3 CDN。线上：[www.mittaai.xyz](https://www.mittaai.xyz)。

## 为什么前端不用构建工具？

个人项目，Vue 3 CDN + 手写 app.js 足够，没有 SFC / package.json / 构建链，改完刷新即生效。代价是复杂工程化能力（树摇、按需引入）没有，但这个规模不需要。

## 为什么选 ChromaDB 不选 Milvus？

服务器只有 1.6G 内存，Milvus 起步就要 2G+。Chroma 嵌入式零部署，通过 VectorStore Protocol 抽象，以后换 Milvus 不改业务代码。

## 为什么不用 LangChain AgentExecutor？

黑盒循环，工具调用次数和循环不可控，难加熔断。LangGraph 图式状态机，条件边和子图都显式，工具循环代码层硬熔断。

## RAGAS 为什么不进 CI？

RAGAS 五指标要 LLM 打分，分钟级 + 抖动大，进 CI 既慢又不稳定。本地跑，结果归档做版本间对比。CI 只跑纯函数 pytest。

## 语义缓存怎么避免误命中？

LSH 第一级粗筛后，第二级必须过 bge-reranker 阈值校验。只靠向量余弦会把"怎么部署"和"怎么回滚"判成一条，rerank 阈值是命中判据。

## 工具死循环怎么处理？

不靠提示词（LLM 不听话）。llm_node 计数同一工具重复调用次数，超上限或连续重复调用时代码层剥空 `AIMessage.tool_calls`，强制退出 ReAct 回环。

## 多人用安全吗？

- JWT 双 token + jti 轮换，登出即时失效
- 限流 Redis ZSET 滑动窗口
- MCP 配置 JSON 注册 + 命令白名单 + 包名校验
- 文件上传 magic bytes 校验
- 前端 LLM 输出 DOMPurify 消毒
- 容器非 root，端口绑 127.0.0.1

详见 `docs/SECURITY_INPUT_CHECKLIST.md`。

## 1.6G 内存服务器能跑吗？

可以。用 ChromaDB（嵌入式），不要起 Milvus。Redis 和 PostgreSQL 都是轻量的，docker-compose 一套能跑。

## 怎么加新 MCP Server？

改 `resources/config/mcp_servers.json`，加 JSON 条目，重启即可。不需要改代码。
