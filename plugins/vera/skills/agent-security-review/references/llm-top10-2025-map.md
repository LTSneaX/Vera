# OWASP Top 10 for LLM Applications 2025: static review map

Re-pin the version when you use this; the list and the MCP specification are updated.

| ID | Risk | What to check statically |
|---|---|---|
| LLM01 | Prompt injection | every path where untrusted text reaches a model or a tool; delimiters and role separation present |
| LLM02 | Sensitive information disclosure | secrets or personal data in prompts, memory, RAG stores, logs; redaction present |
| LLM03 | Supply chain | skills, plugins, MCP servers and models: provenance, pinned versions, `allowed-tools` scope (CWE-829) |
| LLM04 | Data and model poisoning | write paths into memory, knowledge or retrieval stores; retrieval source allowlist |
| LLM05 | Improper output handling | downstream code that executes or renders model output without validation |
| LLM06 | Excessive agency | tool and credential scope; approval gates on destructive or outbound actions |
| LLM07 | System prompt leakage | secrets or internal details in system prompts; output filters |
| LLM08 | Vector and embedding weaknesses | untrusted content labeled in the RAG pipeline; per-tenant access control on the store |
| LLM09 | Misinformation | high-stakes outputs carry verification or citation |
| LLM10 | Unbounded consumption | step, time, token and cost limits on loops; rate limits and timeouts on tools |
