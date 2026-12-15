# Customer Triage Agent
---
A multi-agent customer support system for an ecommerce store.It supports query from customer helping in tracking orders, payment or billing issues or delivery related issues and escalates what it should not handle itself.


## What it does

| Customer says | Handled by | What happens |
|---|---|---|
| "What did I order?", "Where is ORD-48213?", "When will it arrive?" | Order Details agent | Reads the order and tracking data and answers |
| "Cancel my order", "I was charged twice" | Payment & Billing agent | Cancels the order, or cancels the duplicate payment |
| "It arrived broken", "Wrong item", "Something is missing", "Never arrived" | Delivery Issue agent | Checks the claim against the order and tracking data, then escalates when needed |
| Fraud, legal threats, injury, "I want a human", refunds, invoices, failed payments, anything unclear | Escalation | A ticket is created and the customer gets the ticket ID |

---

## How it works: orchestration

Each customer message is **one run** of a LangGraph graph:

```mermaid
flowchart TD
    U[Customer message] --> R{Router}
    R -->|order_details| O[Order Details agent]
    R -->|payment_billing| P[Payment & Billing agent]
    R -->|delivery_issue| D[Delivery Issue agent]
    R -->|escalation| E[Escalation node: creates ticket]
    O -->|agent failed, no ticket| E
    P -->|agent failed, no ticket| E
    D -->|agent failed, no ticket| E
    O --> F[Finalize]
    P --> F
    D --> F
    E --> F
    F --> X([Reply to customer, end of run])
```

One run is: **router, calls a agent, agent replys and sends to human if needed or ends.** The conversation continues across messages because the graph saves shared state under a `thread_id`.

### The router (`routing.py`)

The router only decides. It calls no business tools and never answers the customer. It works in two stages.

**Stage 1: severity rules (no LLM).** Plain pattern checks run first. If a message matches, it goes straight to escalation and the model is never called, so a message cannot talk its way past these rules:

- fraud or scam
- unauthorised charge
- chargeback or payment dispute
- account takeover
- legal threat
- safety or injury
- customer asking for a human

**Stage 2: LLM classifier.** If no rule fires, the model returns a structured decision: `reason`, `route`, `confidence`. It also sees the last 6 chat messages and the previous route, so short follow-ups ("the shoes", just an order ID, "yes") continue where the conversation was.

The router sends a message to **escalation** when any of these happen:

| Cause | `source` recorded |
|---|---|
| A severity rule matched | `severity_rule` |
| The model chose escalation (severe or unclear) | `model` |
| Confidence is below the threshold (0.5, adjustable) | `low_confidence` |
| The model output could not be parsed | `parse_error` |
| The model call failed | `api_error` |

The decision's `source` is stored on the ticket so a human can see why the case arrived.

### Common behaviour of every agent

- **Stateless.** Each agent has the same `run(query, history, order_id)` method. It does not remember anything; the graph passes in the history and the order ID and saves what comes back.
- **Same return shape:** `{"reply": ..., "order_id": ..., "escalation": ...}`. `escalation` is `None` for a normal answer.
- **Order ID first.** Every agent needs an order ID. It is read from the message (`ORD-48213`, `ord 48213`, `ORD12345`, or a bare 5+ digit number) or taken from the saved conversation. If there is none, the agent asks for it without calling the model.
- **Tool loop.** The model may request tools; the agent runs them, returns the results to the model, and repeats for at most 3 rounds. A tool that raises an error is caught and reported back to the model, so one bad call cannot crash the run.
- **Failure means escalation.** If the model uses up its rounds, or an agent raises an error, the case is escalated to a human instead of failing silently.

---

## The agents

### Order Details (`orderDetails.py`)

Answers factual questions about an order.

| Tool | Reads | Returns |
|---|---|---|
| `fetch_order_details` | `orders.json` | Order date, products (name, quantity, unit price), amount paid, currency, expected delivery date |
| `fetch_delivery_info` | `delivery_info.json`, `orders.json` | Latest status and location, next stop, expected date, full tracking history (oldest first) |

Amounts are stored in cents and shown to the customer in dollars. If an order has no tracking events yet, the reply says so and gives the expected delivery date. This agent only looks up information; complaints and payment actions are outside its scope.

### Payment & Billing (`paymentBilling.py`)

Handles exactly two things.

| Tool | What it does |
|---|---|
| `cancel_order` | Marks every successful payment on the order as `cancelled` |
| `duplicate_order` | If an order has two or more successful payments, keeps the earliest and cancels the rest |

Anything else payment-related (failed payments, refund status, invoices, discounts, changing a payment method) is deliberately **not** handled here. The router sends those to escalation, and the agent says it can only help with cancellations and duplicate payments if one reaches it by mistake.

### Delivery Issue (`deliveryIssue.py`)

Handles delivery problems. Every tool first verifies that the order exists in `orders.json`.

| Tool | Situation | Behaviour |
|---|---|---|
| `track_order` | Not delivered / where is it | Reports in-transit, out for delivery, or delivered (and where it was delivered) |
| `report_wrong_product` | Wrong item received | Compares what the customer received with what was ordered; **escalates** if a received item matches nothing in the order |
| `report_broken_product` | Item arrived broken | Verifies the named item is in the order, then **escalates** |
| `report_missing_item` | Item missing | Verifies the named item is in the order, then **escalates** |

**How products are matched.** The customer's words are compared with `product_name` in the order.
For broken, missing and wrong-product cases the agent calls the matching tool regardless of tracking status, and the current delivery status is attached to the ticket as context.

### Escalation Human 

The path to a person.There are two ways into escalation, and both produce the same ticket:

1. **Router-level:** a severe, unclear, low-confidence or failed-to-route message goes to the Escalation node, which creates the ticket.
2. **Agent-level:**
   - A delivery tool that escalates creates its own ticket on the spot, so the ticket ID is in the tool result and the agent can tell the customer. The graph then adds the customer message and conversation to that same ticket and does not create a second one.
   - If an agent crashes or runs out of tool rounds with no ticket, the Escalation node creates one.

If even the ticket cannot be written, the customer receives a generic "could not be completed, please contact support" message, and nothing loops.

The customer's reply always contains the ticket ID and makes **no promise** about refunds, replacements or time frames.

---

## Why routing architecture?

The system could have been one agent holding every tool, or a group of agents handing work back and forth. A **router in front of specialist agents, with a single hop**, was chosen for these reasons.

1. **Smaller jobs are done more accurately.** Each agent has its own short prompt and only two to four tools. A model choosing among 10 tools in one long prompt makes more wrong choices than one choosing among 2 to 4.
2. **Least privilege limits the damage of a mistake.** Only the Payment agent can change payments; the Order Details agent is read-only. If the router sends a message to the wrong agent, that agent simply does not have the tools to do harm.
3. **Severe cases are caught by rules, not by luck.** Fraud, legal and safety messages never depend on a model's judgement. Escalation is a real route in the graph, not an afterthought.
4. **Predictable cost and speed.** One classification call plus one agent call (at most 3 tool rounds). There is no agent-to-agent chatter, so a run cannot loop or grow unpredictably.
5. **Easy to test and extend.** Each agent can be tested alone, and the router can be tested with a set of labelled messages. A new capability is a new route and a new node, with no change to the existing agents.
6. **Every decision can be explained.** Each run records the route, the reason, the confidence and where the decision came from, so a misroute can be traced.

**Trade-offs, stated plainly:**

- The router is a single point of failure: a misroute sends the customer to the wrong specialist. This is reduced by the confidence threshold, the conversation context, and escalation as the fallback for anything unclear.
- It adds one small model call per message.

Rejected alternatives: **one agent with all tools** (long prompt, more tool confusion, write tools exposed to every request); **agents that hand off to each other** (more calls, risk of loops, harder to bound cost and behaviour); **keyword-only routing** (too brittle for natural language, which is why keywords are used only for the severe cases).

---

## Shared state and conversations

The graph keeps these fields for each conversation (`SupportState` in `supportGraph.py`):

| Field | Purpose |
|---|---|
| `query` | The customer's newest message (the only input) |
| `messages` | Finished turns: customer text and replies |
| `order_id` | The last order ID seen; a new ID in a message replaces it |
| `route`, `decision` | The route chosen for this message and the router's reason, confidence and source |
| `last_route` | The last agent used (not updated by escalation), so follow-ups continue |
| `reply`, `escalation`, `ticket_id` | What the customer is told, and any hand-off or ticket |

A `thread_id` identifies one customer conversation. Different threads are fully separate. After an escalation, the next message in the thread is routed like any other new message.

---

## Guardrails
To make agentic system safe have built guardrails for both input and output validations.
Haiku 4.5 is used for LLM as judge to detect if input or output are in context and there is no malcicious attacks

| Layers | What it Catches | Method |
|---|---|---|
| `Regex patterns` | Known injection phrases ("ignore previous instructions") | Programmable method |
| `PII scan` | Detect and mask PII information |  Programmable method |
| `LLM screen (Haiku)` |Novel attacks, subtle manipulation, harmful intent | LLM as judge method |
| `Out of Context` | Input is not out of context |  LLM as judge method |
| `Output content check` | Policy violations, leaked internals |  LLM as judge method |

Since this code is self written, although Nemo guardrails can be also used to add more defense mechanism methods.
Subsitute code for nemo guardrails is also addded, which can be switched in supportstate.py by just calling method input_check and output_check. 

## Project layout and data files

```
agents/
├── api.py                FastAPI endpoints
├── supportGraph.py       State, graph, and SupportSystem wrapper
├── routing.py            Router: severity rules + LLM classifier
├── orderDetails.py       Order Details agent
├── paymentBilling.py     Payment & Billing agent
├── deliveryIssue.py      Delivery Issue agent
├── escalationHuman.py    Dummy ticket store + Escalation agent
├── data/
│   ├── orders.json
│   ├── delivery_info.json
│   ├── payment.json
│   └── tickets.json      (created automatically)
├── guardrails/
│   ├── guard.py
│   ├── nemoGuard.py
│   ├── guardrail_config
|                       ├── actions.py
│                       ├── config.yml
│                       ├── prompts.yml
│                       ├── rails.co
│   
└── logs/                 
```


## Future work
- **Observaility layer** Langfuse will be used to add observability tracking routing behaviour, tool calling , token cost , agent accuracy and building evaluation framework to rate ai agent performance.
