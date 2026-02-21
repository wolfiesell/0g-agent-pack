# 0G Agent Pack

This repository provides a **structured capability pack** that enables agentic AI systems to develop correctly on **0G Labs**.

It is designed to be installed or loaded by developer tooling (CLI, IDE, agent runtime) to supplement an AI agent with:
- Curated 0G-specific knowledge
- Explicit developer workflows
- Tool and CLI schemas
- Failure diagnostics
- Behavioral constraints

This is **not training** and **not fine-tuning**. It is runtime capability injection.

## What this enables
When this pack is active, an AI agent can:
- Deploy and interact with smart contracts on 0G Chain
- Read and write data using 0G Storage
- Use 0G Compute for inference and fine-tuning
- Debug common 0G-specific failures
- Avoid incorrect Ethereum assumptions

## Intended usage
Typical flow:
1. A CLI or application asks the user whether to enable agent support for 0G
2. If enabled, this repository is fetched
3. The agent runtime registers `manifest.yaml`
4. The agent follows `agent-policy.txt` and uses the workflows, tools, and failure mappings

## Repository structure
- `knowledge/` – Core concepts, invariants, and architecture
- `workflows/` – Step-by-step developer tasks
- `tools/` – Tool and CLI schemas agents can call
- `failures/` – Error → cause → fix mappings
- `examples/` – Reference implementations

This pack is intentionally explicit and workflow-driven to support agentic reasoning.
