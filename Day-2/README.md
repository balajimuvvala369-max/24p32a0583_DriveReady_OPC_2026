# Agentic AI – Day 2: Prompts, Memory & Python for AI Agents

## Project Overview

Day 2 of my Agentic AI learning journey focuses on improving interactions with Large Language Models (LLMs) through structured prompting, few-shot learning, JSON outputs, conversation memory, and essential Python programming concepts.

As part of this practical implementation, I developed a simple AI-powered customer support chatbot for **Sweet Crumbs Home Bakery** using Python and the Groq API.

The project demonstrates how prompt engineering, conversation history, reusable Python functions, and error handling can be combined to build a more reliable and context-aware AI chatbot.

## Learning Objectives

- Understand LLM message roles: `system`, `user`, and `assistant`.
- Design structured system prompts using Role, Facts, Rules, and Format.
- Implement few-shot prompting using example conversations.
- Generate and process structured JSON responses.
- Understand conversation history and memory management.
- Work with Python dictionaries and JSON data.
- Create reusable functions using type hints and docstrings.
- Understand and implement Python decorators.
- Handle errors using `try-except` blocks.

## Technologies and Tools Used

| Category | Technology |
|---|---|
| Programming Language | Python |
| Development Environment | Google Colab |
| LLM API Provider | Groq |
| AI Technology | Large Language Models (LLMs) |
| Data Format | JSON |
| Programming Concepts | Functions, Decorators, Dictionaries, Exception Handling |

## Project: Sweet Crumbs AI Chatbot

Developed a simple conversational AI chatbot for a fictional home bakery named **Sweet Crumbs Home Bakery**.

The chatbot helps customers obtain information about bakery products, prices, and available options through natural language conversations.

### Key Features

- Answers customer queries about bakery products.
- Provides product prices from a predefined menu.
- Responds to questions about eggless cake options.
- Uses structured system prompts to control chatbot behaviour.
- Maintains conversation history for contextual responses.
- Uses Python functions to calculate product prices.
- Handles API errors using exception handling.
- Uses a Python decorator to log function calls.

### Sample Bakery Menu

| Product | Price |
|---|---:|
| Plum Cake | ₹500 |
| Chocolate Cake | ₹650 |
| Cupcake | ₹80 |

### Sample Function Execution

The chatbot uses a Python function to calculate the total price of products based on quantity.

Example:

```python
get_price("cupcake", 6)
```

Output:

```text
[LOG] get_price('cupcake', 6) -> 480
Total for 6 cupcakes: 480
```

This demonstrates how Python functions can be integrated with an LLM application to perform calculations accurately instead of relying only on generated responses.

## Implementation Details

### 1. Structured Prompt Engineering

Created system prompts using the Role, Facts, Rules, and Format approach to provide clear instructions and control the chatbot's responses.

### 2. Few-Shot Prompting

Used example conversations to demonstrate the expected response pattern and improve consistency in chatbot interactions.

### 3. JSON-Based Responses

Explored generating structured JSON outputs and processing them in Python for easier data handling and integration.

### 4. Conversation Memory

Implemented conversation history to maintain context across multiple messages and enable more meaningful customer interactions.

### 5. Python Programming Concepts

Applied Python dictionaries, reusable functions, type hints, and docstrings to organize the chatbot's functionality.

### 6. Decorators and Error Handling

Implemented a decorator to log function execution and used `try-except` blocks to handle errors gracefully during API interactions.

## How to Run

### Step 1: Clone the Repository

```bash
git clone https://github.com/razak242/24P31A0561_DriveReady_OPC_2026.git
```

### Step 2: Open the Notebook

Open the Day 2 notebook in Google Colab.

### Step 3: Install Dependencies

Run the following command if the required packages are not already installed:

```python
!pip install groq openai
```

### Step 4: Configure the API Key

Set up your Groq API key securely using Google Colab Secrets or environment variables.

### Step 5: Execute the Notebook

Run all notebook cells in the correct order.

### Step 6: Interact with the Chatbot

Start asking questions about bakery products, prices, and available options.

**Security Note:** Never upload API keys, passwords, or other credentials to GitHub. Always use environment variables or secure secret-management tools.

## Key Learning Outcomes

Through this practical, I gained hands-on experience in:

- Designing structured and effective prompts for LLMs.
- Understanding message roles and few-shot prompting.
- Generating and processing JSON responses.
- Managing conversation history and chatbot memory.
- Connecting Python functions with LLM-based applications.
- Implementing decorators for function logging.
- Handling API errors using exception handling.
- Building more structured and reliable AI chatbot applications.

This practical helped me understand that developing an AI chatbot involves more than making an API call. It requires clear instructions, structured data, conversation context, reusable functions, and proper error handling.

## Task Status

**Completed Successfully**

The Day 2 practical implementation was completed, covering prompt engineering, conversation memory, structured outputs, and Python programming concepts for AI applications.

## Learning Journey

- Day 1: Understanding LLMs and Making Your First API Call
- Day 2: Prompts, Memory & Python for AI Agents

This is the second step in my **Drive Ready – AI Agents | One Person Company (OPC) 2026** learning journey.

I will continue exploring Generative AI, prompt engineering, memory systems, and AI Agent development through daily hands-on implementations and projects.

## Author

**Muvvala Ratna Sundara Balaji**

B.Tech – Computer Science and Engineering Student