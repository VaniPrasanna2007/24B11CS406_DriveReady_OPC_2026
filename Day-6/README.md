# Day 6: Workflows, Planning and LangGraph

This folder contains the Day 6 implementation, LangGraph state machine routing, Mermaid graph visualization, and multi-branch execution streams from the AI Agents Workshop (Level 3 — Multi-Agent, Session 1 of 3) in `24B11CS406_DriveReady_OPC_2026`.

---

## Overview

Day 6 introduces deterministic workflow orchestration using LangGraph—combining fixed routing steps on the outside with focused, single-purpose AI agents inside each branch.

### Key Topics Covered

1. Workflows vs. Agents: Separating predictable, code-controlled paths (workflows) from runtime model tool selection (agents), following the pattern of a workflow outside and focused agents inside.
2. Planning Techniques: Comparing Chain-of-Thought (step-by-step reasoning in one reply), ReAct (think-act-observe tool loop), and Plan-and-Execute (full checklist before execution).
3. Plain-Python Router: Classifying intent once with `with_structured_output` (`Literal` categories) and branching with `if/elif/else`.
4. LangGraph State (`TypedDict`): Defining a shared state dictionary where each node reads the state and returns only the keys it updates.
5. Nodes, Edges & Conditional Edges: Building `StateGraph` pipelines (`START` -> `classify` -> conditional routing -> specialist nodes -> `END`) and compiling with `builder.compile()`.
6. Graph Visualization & Streaming: Rendering workflow diagrams via `draw_mermaid_png()` and inspecting step-by-step state updates via `graph.stream(..., stream_mode="updates")`.

---

## Implementations Included

### 1. Main Build: Sweet Crumbs Router Graph

* State & Intent Classifier (`BakeryState`, `Intent`): Classifies customer messages into `order`, `faq`, or `other` using `llm.with_structured_output(Intent)`.
* Focused Specialist Agents:
* `faq_agent`: Equipped with `[search_faq, get_price, is_open]` to answer pricing, hours, and policy questions without order-logging tools.
* `order_agent`: Equipped with `[get_price, log_order]` to validate details and record confirmed cake orders to Google Sheets.
* `other`: Deterministic greeting/fallback node.


* Streamed Validation: Verified routing and node updates across delivery inquiries, eggless plum cake bookings, greetings, and nut-allergen queries.

### 2. "Your 50%" Hands-On Experiments (`CodeCraft Studio`)

1. Workflow Diagram Design: Sketched the end-to-end decision flow (`START -> classify -> route -> order / inquiry / other -> END`) before coding.
2. Shared State (`StudioState`): Defined a `TypedDict` tracking `message`, `intent`, and `reply`.
3. LangGraph Router (`studio_graph`): Built `StudioIntent` (`Literal["order", "inquiry", "other"]`) and wired `classify`, `inquiry` (`lookup_price`, `check_availability`), `order` (`lookup_price`, `check_availability`, `log_studio_order`), and `other` nodes using `add_conditional_edges`.
4. Graph Visualization: Rendered the compiled `studio_graph` Mermaid diagram in Colab and verified all nodes and conditional arrows against the paper design.
5. Branch Testing: Streamed real test queries across all three branches (`inquiry`, `order`, and `other`) to confirm accurate intent classification and tool execution.

### 3. Before Day 7 Preparation

* Prepared local Python and VS Code environment for offline lab work and identified business steps requiring owner approval (human-in-the-loop checkpoints).

---

## Setup & How to Run

1. Open `task.py` in Google Colab.
2. Ensure `GROQ_API_KEY` is configured in Colab Secrets and run the setup cell:

!pip install -q --upgrade langchain langchain-core langchain-groq langgraph chromadb gspread

import os
from google.colab import userdata, auth
import gspread
from google.auth import default
from langchain_groq import ChatGroq

os.environ["GROQ_API_KEY"] = userdata.get("GROQ_API_KEY")
llm = ChatGroq(model="openai/gpt-oss-20b", temperature=0.2, max_retries=3)

auth.authenticate_user()
creds, _ = default()
gc = gspread.authorize(creds)

3. Run the Sweet Crumbs LangGraph router cells followed by the CodeCraft Studio workflow cells (`Tasks 1–5`) sequentially.
