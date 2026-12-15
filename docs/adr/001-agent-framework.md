# ADR 001: Agent orchestration framework

- Status: Proposed
- Date: 2026-12-15

## Context

The resolver needs several cooperating agents, shared state per document, retries,
and a pause point where a human can review before the flow continues.

## Options

1. **LangGraph** — explicit graph of nodes and edges, built-in state, checkpoints and
   human-interrupt support; widely asked for in agentic job postings.
2. **Claude Agent SDK** — strong tool-use loop and MCP support; less explicit control
   over multi-step routing.
3. **Plain Python + Anthropic API** — full control, more code to own.

## Decision

To be confirmed in week 3. Starting assumption: LangGraph for orchestration, Claude as
the model, MCP for business-rule tools.

## Consequences

To be written once the decision is confirmed.
