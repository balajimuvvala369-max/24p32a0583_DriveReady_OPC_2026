# Agentic AI – Day 4: Tools, Structured Output & Google Sheets Integration

### Project: Sweet Crumbs – AI Bakery Order Assistant 🍰

## Project Overview

Day 4 of my Agentic AI learning journey focuses on building an AI-powered bakery order assistant using Python, LangChain, and the Groq API.

As part of this practical implementation, I developed **Sweet Crumbs**, a conversational AI assistant that helps customers check bakery prices, view opening hours, and place cake orders.

The project demonstrates how AI agents can use custom Python tools, generate structured outputs, validate customer information, and interact with external applications such as Google Sheets to store confirmed orders.

This practical introduced me to the concept of tool-based AI agents and how they can perform real-world tasks beyond generating text responses.

## Project Objectives

- Build an AI agent with custom Python tools.
- Implement structured output using Pydantic.
- Validate customer order information.
- Integrate Python with Google Sheets.
- Automatically store confirmed customer orders.
- Understand agent tool calls and execution traces.
- Explore how LLMs interact with external applications.

## Technologies and Tools Used

| Category | Technology |
|---|---|
| Programming Language | Python |
| Development Environment | Google Colab |
| LLM API Provider | Groq |
| LLM Framework | LangChain |
| Data Validation | Pydantic |
| Spreadsheet Integration | Google Sheets |
| Python Library | gspread |

## Project: Sweet Crumbs AI Bakery Order Assistant

Developed a conversational AI assistant for a fictional home bakery named **Sweet Crumbs Home Bakery**.

The assistant helps customers obtain bakery information and place orders through natural language conversations.

### Key Features

- Checks bakery product prices.
- Calculates the total cost based on product quantity.
- Provides bakery opening hours.
- Validates customer order details.
- Extracts structured information from customer messages.
- Stores confirmed orders in Google Sheets.
- Maintains conversation history for contextual responses.
- Uses custom tools to perform specific business operations.

## Bakery Menu

| Product | Price |
|---|---:|
| Plum Cake | ₹500 |
| Chocolate Cake | ₹650 |
| Cupcake | ₹80 |

Eggless versions are available for all cakes.

## Key Implementations

### 1. Custom Tool Development

Created custom Python tools using LangChain's `@tool` decorator.

These tools allow the AI agent to perform specific operations instead of relying entirely on generated responses.

#### `get_price()`

Calculates the total price of a bakery product based on the menu price and requested quantity.

#### `is_open()`

Checks whether the bakery is open according to its predefined business hours.

#### `log_order()`

Stores validated and confirmed customer orders in a Google spreadsheet.

### 2. Structured Output Using Pydantic

Implemented structured data models using Pydantic to define the expected format of customer order information.

The structured order data includes relevant fields such as:

- Customer name
- Product name
- Quantity
- Pickup date
- Order details

Pydantic helps validate the extracted information and identify missing or invalid values before processing an order.

### 3. Customer Order Validation

Implemented validation logic to ensure that customer orders contain the required information.

The validation process checks:

- Whether the requested product exists in the bakery menu.
- Whether the quantity is valid.
- Whether the pickup date is provided.
- Whether the extracted order information follows the expected structure.

This helps prevent incomplete or invalid orders from being stored.

### 4. Google Sheets Integration

Connected Python with Google Sheets using the `gspread` library.

Implemented the `log_order()` tool to save confirmed customer orders automatically.

The integration allows the chatbot to interact with an external spreadsheet and maintain a simple digital order record.

### 5. Conversational AI and Tool Execution

Configured the assistant using a system prompt and conversation history.

The AI agent can identify customer requests, select appropriate tools, and use their results to generate responses.

This implementation demonstrates the basic workflow of a tool-enabled AI agent:

1. Receive a customer message.
2. Understand the customer's request.
3. Select the appropriate tool.
4. Execute the tool.
5. Process the tool result.
6. Generate a response or continue the order workflow.

### 6. Agent Execution Traces

Explored agent execution traces to understand how the LLM decides which tools to call and how tool results are used to produce the final response.

This helped me understand the interaction between the language model, Python tools, and external applications.

## Testing and Validation

The project includes test cases to verify the assistant's behaviour under different conditions.

Testing covered:

- Product price queries.
- Bakery opening-hours queries.
- Invalid menu items.
- Missing pickup dates.
- Invalid product quantities.
- Structured information extraction from customer messages.
- Order validation before Google Sheets integration.

These tests helped verify that the assistant could handle both valid customer requests and incomplete or incorrect order information.

## How to Run

### Step 1: Open the Notebook

Open the Day 4 notebook in Google Colab.

### Step 2: Configure the Groq API Key

Add your `GROQ_API_KEY` to Google Colab Secrets and access it securely from the notebook.

### Step 3: Execute the Notebook

Run the notebook cells in the correct order.

### Step 4: Authenticate Google Account

Authenticate your Google account when prompted and provide the required spreadsheet access.

### Step 5: Test the Assistant

Interact with the Sweet Crumbs AI assistant by asking about bakery products, prices, opening hours, and cake orders.

### Step 6: Verify Orders

Check the connected Google spreadsheet to confirm that validated orders are recorded correctly.

**Security Note:** Never upload API keys, Google credentials, or authentication tokens to GitHub. Use Colab Secrets and secure authentication methods.

## Key Learning Outcomes

Through this practical implementation, I gained hands-on experience in:

- Creating custom tools using LangChain's `@tool` decorator.
- Connecting Python tools to an AI agent.
- Implementing structured output using Pydantic.
- Validating customer order information.
- Integrating Google Sheets with Python.
- Automatically recording confirmed customer orders.
- Understanding agent tool calls and execution traces.
- Building AI applications that interact with external services.
- Exploring the transition from simple LLM chatbots to tool-enabled AI agents.

## Task Status

**Completed Successfully**

The Day 4 practical implementation was completed, covering custom tool development, structured output, order validation, and Google Sheets integration.

## Learning Journey

- Day 1: Understanding LLMs and Making Your First API Call
- Day 2: Prompts, Memory & Python for AI Agents
- Day 3: Building an AI Customer Support Assistant
- Day 4: Tools, Structured Output & Google Sheets Integration

This practical represents the fourth step in my **Drive Ready – AI Agents | One Person Company (OPC) 2026** learning journey.

I will continue exploring Generative AI, LangChain, AI agents, tool integration, structured data, and real-world automation through daily hands-on projects.

## Author

**Muvvala Ratna Sundara Balaji**

B.Tech – Computer Science and Engineering Student