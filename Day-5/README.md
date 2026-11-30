# Day 5: Memory and RAG — An Agent That Remembers and Looks Things Up

This folder contains the Day 5 implementation, ChromaDB vector search integration, thread-based conversation memory, and single-agent sign-off evaluation from the AI Agents Workshop (Level 2 — Single Agent, Session 3 of 3) in 24B11CS406_DriveReady_OPC_2026.

---

## Overview

Day 5 equips the tool-using AI Agent with short-term conversation memory (InMemorySaver + thread_id) and Retrieval-Augmented Generation (RAG) via ChromaDB, completing the single-agent architecture before moving to multi-agent workflows.

### Key Topics Covered

1. Three Kinds of Memory: Distinguishing short-term conversation memory (current chat), long-term customer memory (preferences across sessions), and business knowledge (policy/FAQ documents).
2. Conversation Memory with Threads: Replacing manual history lists with LangGraph's InMemorySaver() checkpointer and per-customer thread_id configurations so multiple customer chats never mix.
3. Prompt Efficiency vs. Retrieval: Avoiding high token cost and prompt dilution by retrieving only the top 2–3 relevant facts instead of stuffing all policies into the system prompt.
4. Embeddings & Vector Search (ChromaDB): Representing text meaning numerically and querying a local chromadb.Client() collection (n_results=3) to match semantically similar questions even with different wording.
5. Chunking: Organizing business knowledge into focused, single-idea chunks (one FAQ / fact = one chunk).
6. RAG as an Agent Tool (search_faq): Exposing vector search through a @tool function with clear topic coverage in its docstring and strict grounding rules ("I'll check with the owner." when out of scope).
7. Single-Agent Sign-Off: Verifying brain, system instructions, deterministic tools, thread memory, RAG knowledge, Pydantic validation, and automated regression testing (tests.csv).

---

## Implementations Included

### 1. Main Build: Complete Sweet Crumbs Single Agent

* ChromaDB FAQ Knowledge Base (sweet_crumbs_faq): Loaded 12 bakery policies (delivery radius/fees, UPI/cash payment, cancellation rules, photo cake lead times, regular notice, eggless options, nut allergens, storage, cake messages, candles, bulk discounts, and pickup hours).
* search_faq Retrieval Tool: Queried sweet_crumbs_faq for the top 3 matching policy chunks per customer question.
* Stateful Multi-Thread Agent (InMemorySaver): Combined [get_price, is_open, log_order, search_faq] with checkpointer=InMemorySaver() and tested separate threads ("ravi" and "sravani") to confirm isolated conversation state.
* Independent Regression Suite (tests.csv): Expanded tests.csv to 12 test cases covering pricing, lead times, eggless availability, menu validation, missing pickup dates, zero-quantity rejection, delivery rules, nut allergens, UPI payments, and out-of-scope escalation, running each test on a fresh thread_id.

### 2. "Your 30%" Hands-On Experiments (CodeCraft Studio)

1. Knowledge Base (codecraft_studio_facts): Loaded 18 structured business facts for CodeCraft Studio into ChromaDB (one fact per chunk).
2. Custom RAG Tool (search_studio_faq): Built a @tool function with a topic-complete docstring covering pricing, digital delivery, booking notice, working hours, Sunday closures, discounts, refunds, rescheduling, languages, payment methods, student bundles, and online Google Meet sessions.
3. Stateful Multi-Thread Studio Agent: Integrated search_studio_faq alongside Day 4 tools with InMemorySaver() and tested conversation isolation and follow-up recall across two distinct threads ("thread_vani" and "thread_ravi").
4. Out-of-Scope / Break-It Check: Tested unlisted requests (such as shipping physical USB drives to Antarctica) to verify strict grounding and fallback to "I'll check with the owner."
5. Sign-Off Evaluation (studio_tests.csv): Evaluated the agent across 8 core and edge-case queries on independent threads to verify pass rate (>= 80%).

### 3. Before Day 6 Preparation

* Mapped end-to-end customer request flows (question -> retrieve -> answer and order -> validate -> save -> confirm) in preparation for Day 6 LangGraph multi-step/multi-agent workflows.

---

## Setup & How to Run

1. Open the notebook in Google Colab (task.py).
2. Add GROQ_API_KEY to Colab Secrets and enable Notebook access.
3. Run the Day 5 setup cell to install compatible dependencies and initialize the LLM and Google Sheets:

!pip install -q --upgrade langchain langchain-core langchain-groq groq chromadb gspread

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

4. Run the Sweet Crumbs RAG + Memory cells followed by the "Your 30%" CodeCraft Studio tasks sequentially.
