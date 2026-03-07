# ETABS AI Agent

**Control ETABS with plain English.**

Describe what you want to do — draw elements, assign properties, retrieve results, switch units — and the agent handles the rest. No API documentation. No parameter mapping. No boilerplate.

> _"Connect to ETABS, draw a 24×24 area element at the origin, and assign the Default property to it."_

---

## Demo

![Agent conversation UI](resources/ui_chat.PNG)

---

## What It Does

The ETABS AI Agent is a conversational interface that translates natural language instructions into live ETABS COM API calls. It connects directly to a running ETABS instance on your machine and executes operations in real time.

You can:

- Create and modify area, frame, and point objects
- Assign section properties, load patterns, and boundary conditions
- Query model data — pier forces, joint coordinates, section assignments
- Switch units, check model state, chain multi-step workflows
- Follow up, correct, and iterate — all within the same session

### Persistent Sessions

The ETABS connection is established once and persists for the entire conversation. Every subsequent operation runs against the same live model without reconnecting — no state is lost between turns.

### Contextual Multi-Turn Conversations

The agent maintains full conversation history throughout the session. This means you can ask follow-up questions that reference previous results, drill into something the agent just returned, or build on earlier operations naturally — exactly as you would in a conversation with a colleague.

> _"How many of those pier labels have forces above 100 kips?"_
> _"Now switch to kip-ft and re-run that query."_
> _"Assign the same property to all the elements you just created."_

Each response is informed by everything that came before it in the session.

---

## How It Works

The agent uses Claude to interpret your intent and select the appropriate ETABS API method. A two-stage routing system keeps token usage efficient: Claude first identifies the relevant API category, then executes the specific method — giving it access to the full ETABS API surface without overloading a single call.

Operations are dispatched directly to the ETABS COM interface and results are returned immediately. Changes appear live in the open model.

---

## Pipeline

```
User Prompt
    │
    ▼
┌─────────────────────────────┐
│  Stage 1 — Intent Routing   │
│  LLM classifies task scope  │
└──────────────┬──────────────┘
               │
               ▼
┌─────────────────────────────┐
│  Stage 2 — Execution        │
│  LLM selects & calls tools  │
└──────────────┬──────────────┘
               │
               ▼
┌─────────────────────────────┐
│  COM Dispatcher             │
│  Routes to ETABS API        │
└──────────────┬──────────────┘
               │
               ▼
          ETABS Model
```

---

## Example Prompts

```
Connect to ETABS and draw a new area element with corners at
(0,0,0), (24,0,0), (24,24,0), (0,24,0). Name it TestWall.
```

```
Connect to ETABS, check the current units, switch to kip-ft if
they aren't already, then confirm the change.
```

```
Connect to ETABS, retrieve the pier forces table, and tell me
how many unique pier labels are in the model.
```

---

## Built On

- [Anthropic Claude API](https://www.anthropic.com) — natural language understanding and tool use
- [ETABSPY](https://github.com/siavashyj/etabspy) — core ETABS connection utilities
- `comtypes` / `pywin32` — Windows COM interface to ETABS

---

## Related

[ETABSPY](https://github.com/siavashyj/etabspy) — the companion desktop application for automated pier force extraction and S-CONCRETE file generation, built on the same core utilities.

---

## License

MIT