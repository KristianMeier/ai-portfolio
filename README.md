# AI Portfolio

Welcome to my portfolio of AI projects.

| # | Project | Repo |
|---|---|---|
| 1 | RAG chatbot with MCP and retrieval evals | [https://github.com/KristianMeier/rag-evals-projekt](https://github.com/KristianMeier/rag-evals-projekt) |
| 2 | Multi-agent pipeline in LangGraph | [https://github.com/KristianMeier/multi-agent-failsafe](https://github.com/KristianMeier/multi-agent-failsafe) |
| 3 | Browser agent | [https://github.com/KristianMeier/browser-agent-loop](https://github.com/KristianMeier/browser-agent-loop) |
| 4 | MCP server from scratch for a legacy database | [https://github.com/KristianMeier/mcp-legacy-bridge](https://github.com/KristianMeier/mcp-legacy-bridge) |
| 5 | Coding agent harness | [https://github.com/KristianMeier/forge-coding-agent](https://github.com/KristianMeier/forge-coding-agent) |
| 6 | LLM gateway | [https://github.com/KristianMeier/relay-llm-gateway](https://github.com/KristianMeier/relay-llm-gateway) |
| 7 | Prompt injection benchmark for agents | [https://github.com/KristianMeier/injectbench-dk](https://github.com/KristianMeier/injectbench-dk) |
| 8 | MCP server for Danish public data | [https://github.com/KristianMeier/danmark-mcp](https://github.com/KristianMeier/danmark-mcp) |

## Projects

### 1. RAG chatbot with MCP and retrieval evals
- Answers questions from ISO 42001 documents and resolved help desk tickets with source citations
- An MCP server is the only path to the data: pgvector search with bge-m3 and full tracing in Postgres
- Retrieval evals on a 60-question golden dataset with a dev/test split: Recall@5, MRR and bootstrap confidence intervals

### 2. Multi-agent pipeline in LangGraph
- Planner, parallel workers and a judge write research reports
- Timeouts, retries, iteration limits and resume from checkpoints
- Failures can be injected on purpose and are shown on an event timeline

### 3. Browser agent
- Reaches a goal written in plain text by navigating real web pages with Playwright
- Compact page observations, loop detection and evidence-checked answers
- Defends against prompt injection with allowed domains and confirmation before risky actions

### 4. MCP server from scratch for a legacy database
- Implements the MCP protocol by hand and is tested with the official SDK as client
- Semantic layer translates a cryptic 2004 schema into business terms
- SQL guard, read-only user, roles, PII masking and an audit log

### 5. Coding agent harness
- Terminal coding agent with file tools, a Docker sandbox and permission modes
- Context compression, sessions and undo
- Built-in benchmark suite with reports, ready to run on SWE-bench

### 6. LLM gateway
- One OpenAI-compatible API in front of several model providers
- Fallback, circuit breaker, caching and smart routing to cheaper models
- Budgets, PII masking and load tests

### 7. Prompt injection benchmark for agents
- Fake environments with email, files and payments, including Danish scenarios
- Tests seven defences against both fixed and adaptive attacks
- Measures the trade-off between security and usefulness

### 8. MCP server for Danish public data
- Gives AI agents access to Statistics Denmark and DMI weather data
- Discover → describe → fetch tools that keep large API results small
- Runs over stdio and HTTP, ready for PyPI, and measured on 40 tasks
