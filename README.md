# AI Portfolio

Welcome to my porfolio of AI projects.

| # | Project | Repo |
|---|---|---|
| 1 | RAG system with evaluation and re-ranking | [https://github.com/KristianMeier/rag-hybrid-rerank](https://github.com/KristianMeier/rag-hybrid-rerank) |
| 2 | Multi-agent pipeline# AI Portfolio

Welcome to my portfolio of AI projects.

| # | Project | Repo |
|---|---|---|
| 1 | RAG chatbot with MCP and retrieval evals | [https://github.com/KristianMeier/rag-evals-projekt](https://github.com/KristianMeier/rag-evals-projekt) |
| 2 | Multi-agent pipeline in LangGraph | [https://github.com/KristianMeier/multi-agent-failsafe](https://github.com/KristianMeier/multi-agent-failsafe) |
| 3 | Browser agent | [https://github.com/KristianMeier/browser-agent-loop](https://github.com/KristianMeier/browser-agent-loop) |
| 4 | MCP server from scratch for a legacy database | [https://github.com/KristianMeier/mcp-legacy-bridge](https://github.com/KristianMeier/mcp-legacy-bridge) |
| 5 | LoRA vs. prompt on one narrow task | [https://github.com/KristianMeier/lora-vs-prompt](https://github.com/KristianMeier/lora-vs-prompt) |
| 6 | Coding agent harness | [https://github.com/KristianMeier/forge-coding-agent](https://github.com/KristianMeier/forge-coding-agent) |
| 7 | LLM gateway | [https://github.com/KristianMeier/relay-llm-gateway](https://github.com/KristianMeier/relay-llm-gateway) |
| 8 | Fine-tuning a small model for Danish | [https://github.com/KristianMeier/danish-triage-finetune](https://github.com/KristianMeier/danish-triage-finetune) |
| 9 | Prompt injection benchmark for agents | [https://github.com/KristianMeier/injectbench-dk](https://github.com/KristianMeier/injectbench-dk) |
| 10 | MCP server for Danish public data | [https://github.com/KristianMeier/danmark-mcp](https://github.com/KristianMeier/danmark-mcp) |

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

### 5. LoRA vs. prompt on one narrow task
- Fine-tunes a small model for text-to-SQL with LoRA
- Compares it fairly with the strongest possible prompt
- Shows where LoRA wins (cost, speed) and where it loses (new question types, schema changes)

### 6. Coding agent harness
- Terminal coding agent with file tools, a Docker sandbox and permission modes
- Context compression, sessions and undo
- Benchmarked on SWE-bench Lite with experiments on design choices

### 7. LLM gateway
- One OpenAI-compatible API in front of several model providers
- Fallback, circuit breaker, caching and smart routing to cheaper models
- Budgets, PII masking and load and chaos tests

### 8. Fine-tuning a small model for Danish
- Classifies Danish customer emails and extracts fields as JSON
- Distillation from Claude, learning curve, DPO and quantisation
- Compares quality, speed and price with Claude

### 9. Prompt injection benchmark for agents
- Fake environments with email, files and payments, including Danish scenarios
- Tests seven defences against both fixed and adaptive attacks
- Measures the trade-off between security and usefulness

### 10. MCP server for Danish public data
- Gives AI agents access to Statistics Denmark, DMI weather data and address data
- Discover → describe → fetch tools that keep large API results small
- Hosted remote server, published as a package and measured on 40 tasksin LangGraph | [https://github.com/KristianMeier/multi-agent-failsafe](https://github.com/KristianMeier/multi-agent-failsafe) |
| 3 | Browser agent | [https://github.com/KristianMeier/browser-agent-loop](https://github.com/KristianMeier/browser-agent-loop) |
| 4 | Eval suite with a golden dataset | [https://github.com/KristianMeier/golden-eval-suite](https://github.com/KristianMeier/golden-eval-suite) |
| 5 | MCP server from scratch for a legacy database | [https://github.com/KristianMeier/mcp-legacy-bridge](https://github.com/KristianMeier/mcp-legacy-bridge) |
| 6 | LoRA vs. prompt on one narrow task | [https://github.com/KristianMeier/lora-vs-prompt](https://github.com/KristianMeier/lora-vs-prompt) |
| 7 | Coding agent harness | [https://github.com/KristianMeier/forge-coding-agent](https://github.com/KristianMeier/forge-coding-agent) |
| 8 | Eval framework | [https://github.com/KristianMeier/evalkit](https://github.com/KristianMeier/evalkit) |
| 9 | LLM gateway | [https://github.com/KristianMeier/relay-llm-gateway](https://github.com/KristianMeier/relay-llm-gateway) |
| 10 | Fine-tuning a small model for Danish | [https://github.com/KristianMeier/danish-triage-finetune](https://github.com/KristianMeier/danish-triage-finetune) |
| 11 | Prompt injection benchmark for agents | [https://github.com/KristianMeier/injectbench-dk](https://github.com/KristianMeier/injectbench-dk) |
| 12 | Long-term memory for agents | [https://github.com/KristianMeier/mneme-memory](https://github.com/KristianMeier/mneme-memory) |
| 13 | MCP server for Danish public data | [https://github.com/KristianMeier/danmark-mcp](https://github.com/KristianMeier/danmark-mcp) |

## Projects

### 1. RAG system with evaluation and re-ranking
- Answers questions from a document set with source citations
- Hybrid search (vectors + BM25) and a cross-encoder re-ranker
- Measured with Recall@5, MRR and faithfulness

### 2. Multi-agent pipeline in LangGraph
- Planner, parallel workers and a judge write research reports
- Timeouts, retries, iteration limits and resume from checkpoints
- Failures can be injected on purpose and are shown on an event timeline

### 3. Browser agent
- Reaches a goal written in plain text by navigating real web pages with Playwright
- Compact page observations, loop detection and evidence-checked answers
- Defends against prompt injection with allowed domains and confirmation before risky actions

### 4. Eval suite with a golden dataset
- Happy paths, edge cases, adversarial prompts and real production failures
- Coverage matrix, human review of generated cases and a calibrated AI judge
- Runs in CI and blocks changes that break critical tests

### 5. MCP server from scratch for a legacy database
- Implements the MCP protocol by hand and is tested with the official SDK as client
- Semantic layer translates a cryptic 2004 schema into business terms
- SQL guard, read-only user, roles, PII masking and an audit log

### 6. LoRA vs. prompt on one narrow task
- Fine-tunes a small model for text-to-SQL with LoRA
- Compares it fairly with the strongest possible prompt
- Shows where LoRA wins (cost, speed) and where it loses (new question types, schema changes)

### 7. Coding agent harness
- Terminal coding agent with file tools, a Docker sandbox and permission modes
- Context compression, sessions and undo
- Benchmarked on SWE-bench Lite with experiments on design choices

### 8. Eval framework
- Python library and CLI for testing prompts, models and LLM systems
- Bootstrap confidence intervals and regression checks in GitHub Actions
- Dashboard, judge calibration and online evaluation of production traces

### 9. LLM gateway
- One OpenAI-compatible API in front of several model providers
- Fallback, circuit breaker, caching and smart routing to cheaper models
- Budgets, PII masking and load and chaos tests

### 10. Fine-tuning a small model for Danish
- Classifies Danish customer emails and extracts fields as JSON
- Distillation from Claude, learning curve, DPO and quantisation
- Compares quality, speed and price with Claude

### 11. Prompt injection benchmark for agents
- Fake environments with email, files and payments, including Danish scenarios
- Tests seven defences against both fixed and adaptive attacks
- Measures the trade-off between security and usefulness

### 12. Long-term memory for agents
- Stores, updates, forgets and retrieves memories across sessions
- Handles conflicts and defends against memory poisoning
- Available as an MCP server and evaluated against existing memory systems

### 13. MCP server for Danish public data
- Gives AI agents access to Statistics Denmark, DMI weather data and address data
- Discover → describe → fetch tools that keep large API results small
- Hosted remote server, published as a package and measured on 40 tasks
