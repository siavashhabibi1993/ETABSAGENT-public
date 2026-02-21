# ETABS AI Agent

A natural language interface for ETABS structural engineering software. Describe what you want to do in plain English — the agent translates your intent into precise ETABS COM API calls, executes them against a live model, and returns structured results. Built on top of the [ETABSPY](https://github.com/siavashhabibi1993/ETABSPY-public) library and the Anthropic Claude API.

> **Say:** _"Connect to ETABS, draw a 24×24 area element at the origin, and assign the Default property to it."_
> **Result:** Area element created, confirmed, ready.

---

## The Problem

The ETABS COM API exposes hundreds of methods across dozens of object categories — AreaObj, FrameObj, PointObj, LoadCases, Results, and more. Using it directly requires navigating dense documentation, mapping every parameter type precisely, and writing repetitive boilerplate for every operation. Even experienced engineers spend significant time just figuring out the right function signatures.

The ETABS AI Agent removes that friction entirely. You describe the task. The agent figures out which API methods to call, in what order, with what parameters, and executes them.

---

## AI Pipeline

The agent is built around a **two-stage tool routing architecture** designed to handle the ETABS API's scale — hundreds of functions across many object categories — within the token constraints of a single LLM call.

```
User Prompt
    │
    ▼
┌─────────────────────────────────┐
│  Stage 1 — Router               │
│  Claude + select_tool_category  │
│  (1 tool, minimal token cost)   │
└────────────────┬────────────────┘
                 │  Category selected (e.g. "AreaObj")
                 ▼
┌─────────────────────────────────┐
│  Stage 2 — Execution            │
│  Claude + category tools only   │
│  (core tools + ~20-70 methods)  │
└────────────────┬────────────────┘
                 │  Tool calls resolved
                 ▼
┌─────────────────────────────────┐
│  Generic COM Dispatcher         │
│  Category_Method → SapModel     │
│  .Category.Method(*args)        │
└─────────────────────────────────┘
                 │
                 ▼
           ETABS Model
```

**Why two stages?** Loading all API tools at once would exceed token rate limits. The router stage costs almost nothing and lets Claude declare intent before the full tool set is loaded. Stage 2 then operates with only the relevant subset, keeping every call well within limits regardless of how many total functions are defined.

**Generic COM Dispatcher** — the execution layer requires no per-function handler. Any `Category_Method` tool call is automatically routed:

This means every new function defined in the tool definitions works immediately.

---

## Features

**Natural Language Control** — Describe any ETABS operation in plain English. The agent resolves ambiguity, selects the right method, and handles parameter mapping automatically.

**Two-Stage Tool Routing** — Category-based routing keeps token usage low while giving Claude access to the full API breadth. Scales to hundreds of functions without hitting rate limits.

**Live ETABS Integration** — Connects to a running ETABS instance via COM API and executes operations in real time. Changes appear immediately in the open model.

**Persistent Session State** — The `SapModel` connection persists across tool calls within a conversation. Connect once; all subsequent tools operate on the same live model without reconnecting.

**Multi-Turn Conversation** — Follow-up questions and corrections work naturally within the same session. Ask Claude to adjust something it just created, retrieve what it just set, or chain multiple operations.

**Foundation on ETABSPY** — Core utilities (connection management, unit handling, database table retrieval) are backed by the ETABSPY library, which provides validated, production-tested wrappers around the raw COM interface.

---

## Tech Stack

| Layer             | Technologies                             |
| ----------------- | ---------------------------------------- |
| LLM & Tool Use    | Anthropic Claude API (`claude-opus-4-6`) |
| ETABS Integration | `comtypes`, `pywin32` (COM API)          |
| Core Utilities    | ETABSPY                                  |
| Doc Parsing       | `BeautifulSoup4`, `html.parser`          |
| Tool Definitions  | JSON schemas (auto-generated)            |
| Data Processing   | `pandas`                                 |

---

**Run the agent:**

```python
from agent import run_etabs_agent

run_etabs_agent(
    "Connect to ETABS, check the current units, then tell me how many "
    "area objects are in the model."
)
```

---

## Example Prompts

```
Connect to ETABS and draw a new area element with corners at
(0,0,0), (24,0,0), (24,24,0), (0,24,0). Name it TestWall.
```

```
Connect to ETABS, retrieve the pier forces table, and tell me
how many unique pier labels are in the model.
```

```
Connect to ETABS, check the current units, switch to kip-ft if
they aren't already, then confirm the change.
```

---

## Relationship to ETABSPY

[ETABSPY](https://github.com/siavashhabibi1993/ETABSPY-public) is the companion desktop application — it automates the pier force extraction and S-CONCRETE file generation workflow through a PyQt5 GUI. The ETABS AI Agent is a separate layer built on top of ETABSPY's core utilities, replacing the GUI with a conversational interface and extending reach to the full ETABS COM API surface through automated tool generation.
