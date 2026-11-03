# Performance and Observability

ClubLadders uses a Next.js frontend, FastAPI backend, PostgreSQL, and Redis. This page separates reported measurements from implemented instrumentation.

## Historical Frontend Measurements

The earlier case study recorded a desktop Real Experience Score of 99, LCP of 1.92 seconds, INP of 64 milliseconds, and CLS of 0 during its first tracked week. The exact reporting window and sample size are not established here. These are historical observations, not current benchmarks or evidence of improvement from the newer features.

## Assistant Observability

The development handoff describes request measurements including a UUID correlation ID, timestamp, tool names, retrieval distances, model/tool call counts, token use, latency, and success/failure information. Admin views support investigation and filtering, with 14-day request-log retention.

Ordinary request logs exclude question/answer text and user identity. Conversation history is stored separately. Local evaluation artifacts may contain answers for manual scoring and therefore have different data contents.

## Operational Tradeoffs

Tournament spectator views poll every 12 seconds; organizer boards poll every 10 seconds and refresh immediately after local mutations. This provides periodic updates without claiming WebSocket or SSE delivery.

Assistant call limits, bounded retrieval context, history windows, and usage quotas constrain work per interaction. They do not establish a fixed total token budget or a measured reduction in cost or latency. MCP documentation-search fallback budgets are independent, rather than one strict universal spend cap.

No measured backend latency improvement, infrastructure savings, model accuracy improvement, or load-test result was supplied for these changes. The logistic-regression training code reports ROC-AUC and log loss, but no achieved values are claimed here.
