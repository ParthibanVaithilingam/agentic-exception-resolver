# Agentic Exception Resolver

**Multi-agent system that resolves business-document exceptions — auto-resolve, human review, or escalate — with every decision explained, cited and logged.**

> 🚧 Building in public, Jan–Mar 2027. Follow progress in the [roadmap](#roadmap) and on [LinkedIn](https://www.linkedin.com/in/parthibanvaithilingam/).

## The problem

Operations teams process thousands of invoices, claims and applications. Classic automation (RPA + OCR) handles the happy path well, but the **exceptions** — a missing PO, an amount over a vendor limit, a policy that needs interpreting — still land in a human queue. In real deployments these exceptions are where most of the manual effort goes.

This project shows how LLM agents can take on that exception work **safely**: they decide only when business rules pass and confidence is high, cite the policy they relied on, and route everything else to a person.

## How it works

```
UiPath / Maestro ──► FastAPI + guardrails ──► Extractor agent
                                                   │
                     Supervisor ◄── Policy agent ◄── Validator agent
                         │              │                │
                         │        Policy vector store   rules-mcp server
                         ▼
        Auto-resolve  |  Human review (Action Center)  |  Escalate
```

| Component | Role |
| --- | --- |
| Extractor agent | Reads the document into a typed schema (Claude, structured output) |
| Validator agent | Checks business rules through a custom **MCP server** |
| Policy agent | Retrieves the relevant policy clause (**RAG**, with citations) |
| Supervisor agent | Decides the route and records a reason and confidence score |
| Guardrails | Prompt-injection checks on document text, PII masking, schema validation |
| Evals | Gold-labelled synthetic dataset; extraction, routing and citation accuracy run in CI |
| UiPath bridge | A UiPath process sends documents in and creates Action Center tasks for review |

## Stack

Python 3.12 · LangGraph · Claude (Anthropic API) · MCP Python SDK · pgvector · FastAPI · Langfuse · Docker · Azure Container Apps · UiPath

## Results

Evaluation results will be published here once the eval suite runs (target: week 5). All numbers will come from the gold-labelled synthetic dataset in `data/gold/`.

## Roadmap

- [ ] Week 1 — Synthetic documents (200, 15 exception types) and a single extraction agent
- [ ] Week 2 — `rules-mcp` server for business rules
- [ ] Week 3 — Multi-agent graph in LangGraph with human-in-the-loop
- [ ] Week 4 — RAG over policy documents with citations
- [ ] Week 5 — Evaluation suite in CI
- [ ] Week 6 — Guardrails, attack test set, tracing
- [ ] Week 7 — Azure deployment and UiPath bridge
- [ ] Week 8 — v1.0, demo video, design write-up

## Repository layout

```
docs/adr/            design decisions
data/                synthetic documents, gold labels, policies
src/resolver/        agents, graph, RAG, guardrails, API
mcp/rules_server/    business-rules MCP server
evals/               evaluation harness and attack set
ui/                  human-review queue
uipath/              UiPath project calling the API
infra/               Docker and Azure deployment
```

## Data and privacy

All documents, vendors and policies in this repository are **synthetic**. No client data or client code is included.

## Author

**Parthiban Vaithilingam** — AI & Automation Architect, Bengaluru. 9+ years in enterprise automation; 7 AI agents in production.
[LinkedIn](https://www.linkedin.com/in/parthibanvaithilingam/)

## License

MIT
