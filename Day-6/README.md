# Agentic AI – Day 6: Workflows, Planning & LangGraph

### Project: Sweet Crumbs Home Bakery – Intelligent Workflow System 🍰

## Project Overview

Day 6 of my Agentic AI learning journey focuses on designing and implementing structured AI workflows using LangGraph and LLM-powered agents.

As part of this practical implementation, I developed an intelligent workflow system for **Sweet Crumbs Home Bakery** that analyzes customer messages, identifies their intent, and routes them to the appropriate processing workflow.

The system supports three main categories:

- **FAQ:** Handles questions about delivery, pricing, opening hours, and bakery policies.
- **Order:** Handles cake booking requests and order processing.
- **Other:** Responds to greetings and unrelated messages.

This project demonstrates how multiple AI components, specialized agents, and Python tools can work together through a structured, stateful workflow.

## Learning Objectives

- Understand the difference between AI workflows and autonomous AI agents.
- Learn the fundamentals of AI planning and task decomposition.
- Implement intent classification using structured LLM output.
- Understand state management in LangGraph.
- Create workflow nodes and edges.
- Implement conditional routing based on customer intent.
- Integrate specialized AI agents and tools into a workflow.
- Visualize and monitor graph execution.
- Build and test multi-branch AI applications.

## Technologies and Tools Used

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| Google Colab | Development environment |
| Groq API | LLM inference |
| LangChain | LLM integration and agent development |
| LangGraph | Workflow orchestration and state management |
| Pydantic | Structured output and data validation |
| ChromaDB | FAQ knowledge retrieval |
| TypedDict | Workflow state definition |
| Mermaid | Workflow visualization |

## Project: Sweet Crumbs Intelligent Workflow System

Developed a structured AI workflow that processes customer messages and selects the appropriate response path based on the detected intent.

The system uses an LLM-based classification component followed by conditional routing to specialized workflow nodes.

### Key Features

- Automatically classifies customer messages.
- Routes FAQ queries to a specialized FAQ agent.
- Routes order requests to an order-processing agent.
- Handles greetings and unrelated messages separately.
- Integrates custom bakery tools.
- Maintains workflow state during execution.
- Supports graph visualization and execution monitoring.
- Uses structured output for reliable intent classification.

## Workflow Architecture

The application follows a graph-based execution model using LangGraph.

### Workflow Execution Steps

1. **Start:** Receives a customer message.
2. **Classify Intent:** Uses an LLM to identify the customer's intent.
3. **Conditional Routing:** Selects the appropriate workflow branch.
4. **FAQ Node:** Retrieves relevant bakery information and generates an answer.
5. **Order Node:** Uses pricing and order-management tools to process the booking request.
6. **Other Node:** Generates a predefined response for greetings or unrelated messages.
7. **End:** Returns the final response to the customer.

## Workflow Diagram

<CodeBlock language="mermaid" id="58261">flowchart TD
    A([START]) --> B[Classify Customer Intent]
    B --> C{Conditional Routing}
    C -->|FAQ| D[FAQ Agent]
    C -->|Order| E[Order Agent]
    C -->|Other| F[Other Response Node]
    D --> G[Generate FAQ Answer]
    E --> H[Process Order]
    F --> I[Generate Direct Reply]
    G --> J([END])
    H --> J
    I --> J</CodeBlock>

## Key Concepts Implemented

### 1. Intent Classification

Implemented LLM-based intent classification using Pydantic structured output.

The classifier identifies customer messages and assigns one of the following intents:

- `faq`
- `order`
- `other`

Structured output helps ensure that the classification result follows a predefined format and can be used reliably by the workflow.

### 2. State Management

Created a `BakeryState` using Python's `TypedDict` to manage information throughout the workflow.

The state contains:

- Customer message
- Detected intent
- Generated reply

The workflow nodes read and update this shared state as the graph executes.

### 3. LangGraph Nodes

Implemented separate functions for different workflow operations.

The main nodes include:

- Intent classification node
- FAQ processing node
- Order processing node
- Other-message handling node

Each node performs a specific task and returns the required state updates.

This modular structure makes the workflow easier to understand, maintain, and extend.

### 4. Conditional Routing

Implemented conditional edges to determine the next node based on the classified intent.

The routing logic directs customer messages to the appropriate processing branch.

For example:

- FAQ questions are routed to the FAQ agent.
- Cake booking requests are routed to the order agent.
- Greetings and unrelated messages are routed to the other-response node.

This approach avoids sending every customer message through the same processing logic.

### 5. AI Agents and Tool Integration

Integrated specialized bakery agents with custom Python tools.

#### FAQ Agent

Uses the following tools:

- `search_faq()` – Retrieves relevant bakery information from the FAQ knowledge base.
- `get_price()` – Calculates product prices.
- `is_open()` – Checks bakery opening hours.

#### Order Agent

Uses the following tools:

- `get_price()` – Calculates the total order cost.
- `log_order()` – Records confirmed customer orders.

This implementation demonstrates how specialized agents can use different tools depending on the task they are responsible for.

### 6. Graph Visualization and Streaming

Visualized the LangGraph workflow using Mermaid diagrams.

Also explored LangGraph streaming updates to monitor workflow execution and observe how individual nodes process customer messages.

This helped me understand the sequence of operations, conditional transitions, and state updates during graph execution.

## Testing and Results

Tested the workflow using different customer messages to verify intent classification and conditional routing.

| Customer Message | Detected Intent | Expected Result |
|---|---|---|
| Do you deliver to my area? | FAQ | Delivery information retrieved |
| Book 2 eggless plum cakes for 24 Dec | Order | Order processed and saved |
| Good morning! | Other | Greeting response generated |
| Is the plum cake nut-free? | FAQ | FAQ agent handles the question |

### Testing Summary

All three workflow branches were successfully tested:

- FAQ branch
- Order branch
- Other branch

The tests demonstrated that the workflow could classify customer messages and route them to the appropriate processing nodes.

## Key Learning Outcomes

Through this practical implementation, I gained hands-on experience in:

- Designing structured AI workflows.
- Understanding workflow-based and agent-based architectures.
- Using LangGraph for stateful execution.
- Implementing intent classification with structured LLM output.
- Creating nodes, edges, and conditional routing.
- Integrating specialized AI agents with custom tools.
- Managing workflow state using `TypedDict`.
- Visualizing graph-based execution.
- Monitoring and debugging multi-branch AI applications.

This practical helped me understand how LangGraph can transform a simple LLM application into a structured workflow capable of handling multiple types of customer requests.

## Future Improvements

- Add human approval before final order confirmation.
- Introduce persistent conversation memory.
- Improve FAQ retrieval accuracy.
- Implement order-status tracking.
- Add customer-specific conversation threads.
- Build a user-friendly chatbot interface.
- Add retry mechanisms and error-handling nodes.
- Expand the workflow with additional business operations.

## How to Run

### Step 1: Open the Notebook

Open the Day 6 notebook in Google Colab.

### Step 2: Install Dependencies

Install the required Python packages used in the implementation.

### Step 3: Configure the API Key

Add your `GROQ_API_KEY` securely using Google Colab Secrets.

### Step 4: Execute the Notebook

Run the notebook cells in the correct order to initialize the LLM, tools, agents, and workflow graph.

### Step 5: Test the Workflow

Submit different customer messages related to bakery FAQs, cake orders, greetings, and unrelated queries.

### Step 6: Observe the Execution

Inspect the detected intent, selected workflow branch, tool calls, and generated response.

**Security Note:** Never upload API keys, credentials, or authentication tokens to GitHub. Use secure secret-management methods.

## Task Status

**Completed Successfully**

The Day 6 practical implementation was completed, covering intent classification, LangGraph state management, conditional routing, specialized AI agents, tool integration, and workflow visualization.

## Learning Journey

- Day 1: Understanding LLMs and Making Your First API Call
- Day 2: Prompts, Memory & Python for AI Agents
- Day 3: Building an AI Customer Support Assistant
- Day 4: Tools, Structured Output & Google Sheets Integration
- Day 5: Memory & Retrieval-Augmented Generation (RAG)
- Day 6: Workflows, Planning & LangGraph

This practical represents the sixth step in my **Drive Ready – AI Agents | One Person Company (OPC) 2026** learning journey.

I will continue exploring Generative AI, LangGraph, workflow orchestration, planning, tool integration, and real-world AI agent development through daily hands-on projects.

## Project Information

| Field | Details |
|---|---|
| Project | Sweet Crumbs Home Bakery – Intelligent Workflow System |
| Workshop | Agentic AI – Day 6 |
| Topic | Workflows, Planning and LangGraph |
| Environment | Google Colab |

## Author

**Muvvala Ratna Sundara Balaji**

B.Tech – Computer Science and Engineering