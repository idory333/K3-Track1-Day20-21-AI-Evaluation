# Tracing Link — LangSmith

- **Platform:** LangSmith (smith.langchain.com)
- **Project Name:** `ai-evaluation`
- **Tracing status:** Đã tích hợp qua `tracing.py` và `.env` (`LANGSMITH_API_KEY`, `LANGSMITH_PROJECT=ai-evaluation`).
- **Nội dung trace:** Log toàn bộ 25 lượt chạy của tutor (`tutor-run`: input, slide context, retrieved docs, tool calls, latency, tokens, output) và các lượt chạy của judge (`judge-run`: scenario_id, judge_model, verdict, rationale, latency, tokens).
