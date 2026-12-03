# Bakery Order Management Agent

An AI-powered bakery order management workflow built using LangGraph, LangChain, Groq and Pydantic. It extracts customer orders from natural language, calculates the total price, requests human approval and saves approved orders to a CSV file.

## Features

- Natural-language order extraction using an LLM
- Structured order validation using Pydantic
- Automatic price calculation
- Human-in-the-loop owner approval
- Conditional routing for approval or rejection
- In-memory workflow checkpointing
- CSV storage for confirmed orders

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| LangChain | LLM integration and structured output |
| Groq API | Model inference |
| LangGraph | Workflow orchestration |
| Pydantic | Order schema and validation |
| CSV | Confirmed order storage |
| Google Colab | Development environment |

## Workflow

```mermaid
flowchart TD
    A[Customer message] --> B[Sales and Support]
    B --> C[Extract order and calculate total]
    C --> D{Owner approval}
    D -->|Yes| E[Operations: save order]
    D -->|No| F[Decline order]
    E --> G[Customer reply]
    F --> G
```

The sales node extracts the customer name, item, quantity, pickup date and eggless preference. The owner approval node pauses execution using `interrupt()`. Once the owner responds, conditional routing sends the workflow to operations or decline. Only approved orders are saved.

## Sample Menu

| Item | Price (INR) |
|---|---:|
| Plum cake | 500 |
| Chocolate cake | 600 |
| Cupcake | 80 |

These are demonstration prices and can be changed in `tools.py`.

## Project Structure

```text
bakery-order-agent/
├── bakery_agent.ipynb   # Main workflow notebook (suggested name)
├── tools.py             # LLM, menu and CSV saving function
├── orders.csv           # Generated after an approved order
└── README.md            # Project documentation
```

## Installation and Setup

1. Open the notebook in Google Colab.
2. Install the dependencies:

```python
%pip install -q langchain langchain-groq langgraph pydantic python-dotenv
```

3. Create an API key at [Groq Console](https://console.groq.com/keys).
4. Add a Colab secret named `GROQ_API_KEY` and enable notebook access.
5. Load the key before importing `tools.py`:

```python
import os
from google.colab import userdata

os.environ['GROQ_API_KEY'] = userdata.get('GROQ_API_KEY')
```

6. Run the cell that creates `tools.py`, then run the main workflow cell. The example uses `openai/gpt-oss-20b`; select a model available to your Groq account that supports structured output.

## Running the Agent

```python
from langgraph.types import Command

config = {'configurable': {'thread_id': 'order-1'}}
result = graph.invoke({
    'message': 'I am Ravi. I want 2 eggless chocolate cakes for December 5.'
}, config=config)
print(result)

if result.get('__interrupt__'):
    decision = input('Approve this order? (yes/no): ')
    result = graph.invoke(Command(resume=decision), config=config)

print(result['reply'])
```

Use a unique thread ID for each new order and the same ID when resuming that order.

## Example Output

Customer message: `I am Ravi. I want 2 eggless chocolate cakes for December 5.`

Owner approval: `yes`

```text
Confirmed, Ravi! 2 x chocolate cake for December 5, Rs 1200.
```

If the owner declines:

```text
Sorry, we can't confirm this order right now. The owner will contact you shortly.
```

## Key Concepts Demonstrated

- **LLM:** Extracts information from natural-language customer messages.
- **Structured output:** Converts model responses into a Pydantic order schema.
- **Orchestration:** LangGraph coordinates the sales, approval, operations and decline nodes.
- **Human-in-the-loop:** The owner must approve an order before it is saved.
- **Checkpointing:** InMemorySaver preserves workflow state while awaiting approval.
- **Tool execution:** The `save_order()` function writes confirmed orders to CSV.

## Limitations and Future Enhancements

- In-memory checkpoints and local Colab files are not durable across runtime resets.
- Missing or ambiguous order details need a clarification workflow.
- Inventory checks, pickup availability, payment processing and notifications are not implemented.
- Future improvements include database storage, an owner dashboard, authentication and duplicate-order prevention.
- Keep API keys private and never commit them to GitHub.

## Conclusion

This project demonstrates an AI-assisted business workflow that combines natural-language understanding, structured data, conditional execution and human approval to manage bakery orders.
