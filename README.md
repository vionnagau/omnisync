# OmniSync: Agentic Orchestration & Memory Systems
A comprehensive suite of agentic design patterns built using the **Google ADK** and **Gemini 2.5 Flash**. This project demonstrates advanced LLM workflows including parallel execution, task delegation, and persistent context retention.

## 🚀 Key Features
- **Sequential & Parallel Agents:** Orchestrated linear and concurrent task execution patterns for complex research workflows.
- **Agentic Delegation (Agent-as-Tool):** Implemented a root coordinator agent that manages specialized specialist agents for modular task handling.
- **Persistent Memory:** Integrated **SQLite-based session management** to ensure cross-session context retention and user preference tracking.
- **Self-Correcting Logic:** Built-in validation loops where agents autonomously refine outputs based on defined constraints.

## 📁 Repository Structure
- `b1_sequential_agent/`: Logic for step-by-step task processing.
- `b2_parallel_agent/`: Framework for executing multiple agent tasks simultaneously to reduce latency.
- `e_agent_as_tool/`: Implementation of multi-agent delegation and tool-calling patterns.
- `f_agent_with_memory/`: The core memory system utilizing **SQLite** for stateful AI interactions.

## 🛠️ Tech Stack
**Language:** Python  
**AI Framework:** Google ADK  
**LLM:** Gemini 2.5 Flash  
**Database:** SQLite  
**Infrastructure:** Architected for Google Cloud Run
