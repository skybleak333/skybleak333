# Andrei Fedoseev

Senior PHP and Laravel engineer based in Valencia, Spain. I build backends for AI agents, with a focus on tracing answers to their sources and keeping queued work consistent through retries.

## Try my projects

**[Memory Policy Audit 0.10](https://github.com/skybleak333/memory-policy-audit/releases/tag/v0.10.0)** checks which policy text and citations reach an AI agent. The PDF example shows the 14-day rule the agent receives beside page 2 of the original, and marks the seven-day rule as superseded.

[Run the PDF example](https://skybleak333.github.io/memory-policy-audit/?example=pdf#local-audit) · [Verify the decision and PDF](https://skybleak333.github.io/memory-policy-audit/?verify=pdf#verify-decision) · [Compare a PDF reprint](https://skybleak333.github.io/memory-policy-audit/?compare=pdf-reprint#compare-decisions) · [Run the nine evaluation cases](https://skybleak333.github.io/memory-policy-audit/#evaluation) · [Open Agentic Web catalog](https://github.com/cognizant-ai-labs/agentic-web/blob/main/docs/agentic_websites.md#agentic-websites)

[![The approved 14-day return policy beside page 2 of the PDF. The seven-day rule is marked superseded.](assets/memory-policy-audit-pdf.png)](https://skybleak333.github.io/memory-policy-audit/?example=pdf#local-audit)

- **[hindsight-php 0.19.2](https://github.com/skybleak333/hindsight-php/releases/tag/v0.19.2)** gives Laravel, Symfony and Neuron agents long-term memory. Queued writes reuse their operation ID after a lost response; uploads release file handles after each attempt. The PHP example uploads a manual, cites the return rule on page 2 and detects a replacement at the same URL by checking SHA-256. [Run the PDF example](https://github.com/skybleak333/hindsight-php#upload-a-pdf-and-cite-a-page) · [Test with a fake bank](https://github.com/skybleak333/hindsight-php#test-code-that-uses-knowledge-banks) · [Hindsight Integrations Hub](https://hindsight.vectorize.io/integrations)
- **[laravel-queue-lab 0.10](https://github.com/skybleak333/laravel-queue-lab/releases/tag/v0.10.0)** reproduces failures around AI agents with real Laravel processes and HTTP uploads. The lab shows how one approval can run a tool twice when a lock expires. A stable operation key keeps a single receipt even after a crash. The lab also checks how retained HTTP requests exhaust upload file handles. [Upload resource exhaustion](https://github.com/skybleak333/laravel-queue-lab#experiment-12-a-long-lived-uploader-keeps-request-history) · [Duplicate tool approvals](https://github.com/skybleak333/laravel-queue-lab#experiment-11-two-requests-for-one-tool-approval) · [Worker crash](https://github.com/skybleak333/laravel-queue-lab#experiment-9-an-agent-memory-append-after-a-lost-hindsight-response) · [Duplicate dispatch](https://github.com/skybleak333/laravel-queue-lab#experiment-10-two-jobs-for-one-memory-event) · [Invoice outbox and AI failover](https://github.com/skybleak333/laravel-queue-lab#experiment-7-an-invoice-outbox-through-a-worker-crash-and-failover)

## Merged contributions

- **Hindsight** kept my fix and regression tests for restore retries that could delete a replacement bank, and for embedding migrations that mixed vectors from two models. I also co-authored a fix for duplicate facts. [Restore retries](https://github.com/hindsightai/hindsight/pull/7084) · [Embedding migration](https://github.com/vectorize-io/hindsight/pull/6509) · [Duplicate facts](https://github.com/vectorize-io/hindsight/commit/7c54d7cba6ec7a50078fae8669c55c424d0363d1)
- **OpenAI PHP** reads streamed responses whose JSON spans several SSE data fields. I also added parsed vector-store file text, context compaction and request-scoped tracing headers. [Streaming](https://github.com/openai-php/client/pull/870) · [Parsed file text](https://github.com/openai-php/client/pull/865) · [Compaction](https://github.com/openai-php/client/pull/845) · [Tracing](https://github.com/openai-php/client/pull/864)
- **MCP PHP SDK** reads stdio messages larger than the pipe buffer, so tools can receive large arguments. [PR #707](https://github.com/modelcontextprotocol/php-sdk/pull/707)
- **Bunny** lets RabbitMQ consumers open channels again after a failed reconnect. The fix followed a confirmed production hang. [PR #237](https://github.com/jakubkulhan/bunny/pull/237)
- **Symfony AI** scopes store deletion to its own Neo4j nodes, Milvus collection, cache item or S3 index. Weaviate batch failures now reach the caller. [Store isolation](https://github.com/symfony/ai/pull/2897) · [Batch errors](https://github.com/symfony/ai/pull/2921)
- **Symfony** keeps prefetched PostgreSQL jobs reserved and preserves empty first data lines in SSE streams. [Messenger](https://github.com/symfony/symfony/pull/67993) · [HttpClient SSE](https://github.com/symfony/symfony/pull/68131)

[More contributions](https://github.com/skybleak333/skybleak333/blob/main/CONTRIBUTIONS.md) · [LinkedIn](https://www.linkedin.com/in/andrey-fedoseev-skybleak/)
