# Bakery Multi-Agent AI System

A supervisor-based AI workflow for managing bakery marketing, customer support, sales and order operations using Groq, LangChain, LangGraph and Pydantic.

## Overview

The supervisor combines deterministic business rules with LLM-based routing to select the appropriate specialist agent. Shared state tracks the customer message, completed tasks, order details, approval and final response.

## Features

- Intelligent routing between marketing, sales and operations.
- Structured supervisor decisions using Pydantic.
- Rule-based termination to avoid unnecessary LLM calls.
- Shared workflow state using TypedDict.
- Decision logging for debugging and monitoring.
- Human-in-the-loop order approval as an intended operations workflow.

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Application logic |
| Groq API | LLM inference |
| LangChain | Model integration and structured output |
| LangGraph | Agent orchestration and state management |
| Pydantic | Decision schema and validation |
| Google Colab | Notebook execution |

## Architecture

```mermaid
flowchart TD
    A[User request] --> B[Supervisor]
    B -->|marketing| C[Marketing]
    B -->|sales| D[Sales]
    B -->|operations| E[Operations]
    C --> B
    D --> B
    E --> B
    B -->|FINISH| F[Final response]
```

This diagram describes the intended complete graph. The supplied supervisor code implements routing; specialist nodes and graph edges must be defined separately.

## Agent Responsibilities

| Agent | Responsibility |
|---|---|
| Supervisor | Select the next agent or finish the workflow |
| Marketing | Draft advertisements and promotional content |
| Sales | Answer customer questions and prepare orders |
| Operations | Handle prepared orders and approval before confirmation |

## Installation

In Google Colab, run:

```python
%pip install -q langchain-groq langgraph pydantic typing-extensions
```

Add a secret named `GROQ_API_KEY` in the Colab Secrets panel and enable notebook access. Never commit your API key to GitHub.

```python
import os
from google.colab import userdata
from langchain_groq import ChatGroq

os.environ['GROQ_API_KEY'] = userdata.get('GROQ_API_KEY')
llm = ChatGroq(model='openai/gpt-oss-20b', temperature=0)
```

Use a model available to your Groq account.

## Shared State

```python
from typing import Literal
from typing_extensions import TypedDict

class TeamState(TypedDict, total=False):
    message: str
    done: list[str]
    order: dict
    approved: bool
    reply: str
    next: Literal['marketing', 'sales', 'operations', 'FINISH']
```

## Structured Decision

```python
from pydantic import BaseModel, Field

class Decision(BaseModel):
    next: Literal['marketing', 'sales', 'operations', 'FINISH']
    reason: str = Field(description='One short reason')

decider = llm.with_structured_output(Decision)
```

## How the Supervisor Works

1. Read completed tasks from the shared state.
2. Finish if an approval decision exists, including a rejection.
3. Finish if marketing has completed its task.
4. Finish if sales has completed its task without creating an order.
5. Otherwise, send the message and workflow summary to the LLM with `SUPERVISOR_PROMPT`.
6. Validate the returned decision and log its reason.
7. Return the next agent name for conditional routing.

## Example Requests

| Request | Expected routing |
|---|---|
| Write a Christmas cake advertisement | Marketing → FINISH |
| What is the price of a cupcake? | Sales → FINISH |
| I want two chocolate cakes | Sales → Operations → FINISH |

These are intended examples, not verified execution results. Actual replies depend on the specialist implementations, menu data and approval decision.

## Execution Order

1. Install dependencies and import libraries.
2. Configure the Groq API key and initialize `llm`.
3. Define `TeamState` and `SUPERVISOR_PROMPT`.
4. Define `Decision`, `decider` and `supervisor()`.
5. Implement marketing, sales and operations nodes.
6. Build the LangGraph state graph and conditional edges; map `FINISH` to `END`.
7. Configure checkpointing if using approval interrupts.
8. Compile and test the workflow.

## Concepts Demonstrated

- **LLM:** Interprets natural-language requests.
- **Agent orchestration:** Coordinates specialist workflow nodes.
- **Structured output:** Restricts the model response to a validated schema.
- **Conditional routing:** Selects the next workflow node dynamically.
- **Human-in-the-loop:** Allows an owner to approve or reject orders when implemented in operations.
- **Hybrid decision-making:** Uses code rules for known conditions and AI for judgment.

## Limitations and Future Enhancements

- The supervisor alone does not implement specialist agents, persistence or approval interrupts.
- Enforce valid order transitions and approval in code rather than relying only on the prompt.
- Add loop limits, error handling and tests for incorrect routing.
- Add persistent storage, inventory integration and a user-friendly dashboard.
- Add retrieval from verified bakery FAQs and menu data for accurate customer responses.

## Conclusion

This project demonstrates how a supervisor can coordinate a bakery multi-agent system using structured LLM decisions and deterministic business rules, providing a foundation for an extensible business automation workflow.
