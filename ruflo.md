---
name: ruflo
description: Enterprise AI orchestration for Claude Code — deploys 100+ specialized agents in coordinated swarms with self-learning, RuVector intelligence, multi-LLM failover, and fault-tolerant consensus (Raft/BFT/Gossip).
risk: safe
source: community
date_added: 2026-04-01
author: ruvnet
tags:
- orchestration
- multi-agent
- swarms
- agents
- self-learning
- llm-failover
- claude-code
tools:
- claude-code
- npx
---

# Ruflo — Enterprise AI Orchestration Platform

## Overview

Ruflo (formerly Claude Flow, v3.5) transforms Claude Code into a powerful multi-agent development platform. It deploys 100+ specialized agents in coordinated swarms with self-learning capabilities, fault-tolerant consensus, and enterprise-grade security.

## When to Use This Skill

- When you need to orchestrate multiple specialized agents working together
- When you want self-learning agent routing that improves over time
- When you need multi-LLM failover (Claude / GPT / Gemini / Ollama)
- When running coordinated agent swarms (hierarchical, mesh, ring, star topologies)
- When you need RuVector intelligence (HNSW vector search, SONA self-optimization)
- When you want WASM-powered Agent Booster for sub-millisecond simple transforms

## Key Capabilities

- **100+ Specialized Agents** — coders, testers, reviewers, architects, security auditors, etc.
- **Coordinated Swarms** — unlimited agents simultaneously with consensus algorithms
- **Self-Learning** — stores successful patterns, routes similar tasks to best agents
- **Multi-LLM Support** — Claude, GPT, Gemini, Cohere, Ollama with automatic failover
- **RuVector Intelligence** — HNSW vector memory, SONA optimization, Flash Attention
- **Agent Booster (WASM)** — 352x faster for simple transforms, <1ms latency
- **Token Optimizer** — 30-50% API cost reduction via compression and caching
- **MCP Integration** — native integration with Claude Code via Model Context Protocol
- **Enterprise Security** — prompt injection protection, path traversal prevention

## Commands

```bash
# Check version
npx ruflo@latest --version

# Initialize with guided setup
npx ruflo@latest init --wizard

# Check RuVector intelligence status
npx ruflo@latest hooks intelligence --status

# Full install with MCP + diagnostics
curl -fsSL https://cdn.jsdelivr.net/gh/ruvnet/ruflo@main/scripts/install.sh | bash -s -- --full
```

## Architecture

```
User → Ruflo (CLI/MCP) → Router → Swarm → Agents → Memory → LLM Providers
                       ↑                          ↓
                       └──── Learning Loop ←──────┘
```

## Prerequisites

- Node.js 20+
- npm 9+ (or pnpm/bun)
- Claude Code installed

## Resources

- GitHub: https://github.com/ruvnet/ruflo
- npm: https://www.npmjs.com/package/ruflo
- Version: 3.5.48
