# Resume Packaging - HouseInsight Agent

## One-line Pitch

An autonomous LangGraph-based agent that analyzes second-hand housing CSV datasets through a safe, traceable, and tool-constrained workflow.

## English Resume Bullets

- Built an autonomous data-analysis agent with LangGraph and LangChain, enabling high-level user goals to be decomposed into traceable planning, tool execution, observation, and replanning steps.
- Designed a Pydantic-validated tool execution framework for CSV profiling, pandas-based computation, filtering, search, and aggregation, avoiding unsafe arbitrary code execution by LLMs.
- Implemented a rule-first observation mechanism for deterministic tasks, reducing redundant LLM calls while keeping flexible LLM planning for complex analysis scenarios.
- Developed FastAPI endpoints, WebSocket event streaming, and a React/Vite frontend to support interactive analysis sessions and execution trace visualization.
- Added mock LLM mode, pytest coverage, and CI-friendly validation so the system can be tested without model API keys.

## Short Project Description

HouseInsight Agent is a production-oriented autonomous data analysis agent for housing CSV datasets. Unlike script-based analysis tools, it uses a LangGraph state machine to plan, execute, observe, and replan through validated tools. The system balances LLM flexibility with deterministic guardrails, making the workflow safer, cheaper, and easier to test.

