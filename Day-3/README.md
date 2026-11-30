# Agentic AI – Day 3: Building an AI Customer Support Assistant

### Project: Sweet Crumbs Home Bakery

## Project Overview

Day 3 of my Agentic AI learning journey focuses on building, configuring, testing, and improving an AI-powered customer support assistant using Large Language Models (LLMs), LangChain, and the Groq API.

As part of this practical implementation, I continued working on **Sweet Crumbs Home Bakery**, a fictional home bakery business, and developed an intelligent chatbot to handle customer queries related to bakery products, pricing, and order policies.

This project explores how system prompt engineering, LLM chains, conversation history, automated testing, and basic agent concepts can be combined to develop a more reliable AI application.

## Learning Objectives

- Understand how LLMs can be used to build customer support applications.
- Design effective system prompts with business-specific instructions.
- Develop LLM chains using LangChain.
- Maintain conversation history for contextual responses.
- Evaluate chatbot performance using automated testing.
- Experiment with prompt improvements and temperature settings.
- Understand the differences between Python programs, LLM calls, and AI agents.
- Prepare Python functions for future agent-tool integration.

## Technologies and Tools Used

| Category | Technology |
|---|---|
| Programming Language | Python |
| Development Environment | Google Colab |
| LLM Framework | LangChain |
| API Provider | Groq |
| Language Model | GPT-OSS-120B |
| Testing Method | CSV-Based Automated Testing |
| Data Format | CSV |

## Project: Sweet Crumbs Home Bakery AI Assistant

Developed an AI-powered customer support assistant that provides information about bakery products, prices, and business policies.

The chatbot uses a custom system prompt to define its role, business knowledge, and response guidelines.

### Key Features

- Answers customer questions about bakery products.
- Provides accurate pricing based on predefined business information.
- Responds to questions about order policies.
- Maintains conversation context through chat history.
- Uses structured prompts to guide chatbot behaviour.
- Supports automated evaluation of chatbot responses.
- Uses reusable Python functions for business-related operations.

## Key Implementations

### 1. System Prompt Engineering

Designed a structured system prompt to define the chatbot's role and responsibilities.

The system prompt included:

- Five predefined business facts.
- Three behavioural rules.
- Instructions to avoid incorrect pricing.
- Guidelines to prevent unconfirmed business promises.
- Clear response instructions for customer queries.

This helped establish consistent chatbot behaviour and improved the reliability of business-related responses.

### 2. LLM Chain Development

Developed an LLM processing pipeline using LangChain.

Implementation included:

- Creating a prompt template using `ChatPromptTemplate`.
- Integrating the Groq language model.
- Connecting the prompt template with the LLM.
- Maintaining conversation history for contextual responses.

The pipeline enabled the chatbot to process customer messages and generate responses based on the predefined bakery information.

### 3. Automated Testing

Created a CSV-based testing system to evaluate the chatbot's responses.

The testing process included:

- Creating `tests.csv` with 10 customer questions.
- Defining expected keywords for each question.
- Developing a Python function to evaluate generated responses.
- Comparing chatbot responses against expected keywords.
- Calculating the overall test pass rate.

This approach helped measure chatbot performance and identify areas for improvement.

### 4. Prompt Improvement Experiment

Conducted an experiment to evaluate the effect of improving the system prompt.

The following steps were performed:

1. Created a baseline system prompt.
2. Executed the automated test cases.
3. Modified the system prompt by adding a price-calculation instruction.
4. Reran the automated tests.
5. Compared the baseline and improved prompt results.

This experiment demonstrated how prompt modifications can influence the quality and consistency of LLM responses.

### 5. Temperature Experiment

Tested the chatbot using a temperature setting of `1.0` and executed the evaluation twice.

<text color="secondary" weight="medium" size="sm">Experiment Results</text>

| Experiment | Temperature | Pass Rate |
|---|---:|---:|
| Run 1 | 1.0 | 60% |
| Run 2 | 1.0 | 60% |

**Observation:** Both experiments achieved the same pass rate of 60%. This shows that repeated executions can produce the same overall evaluation score, even when the model's response generation is stochastic.

Temperature influences response variability, but it does not guarantee a change in the overall test score.

### 6. Understanding AI Agents

Explored the fundamental differences between traditional Python programs, LLM-based applications, and AI agents.

| Approach | Description |
|---|---|
| Plain Python Code | Executes predefined instructions and logic. |
| Single LLM Call | Generates a response based on a prompt and input. |
| AI Agent | Uses an LLM to decide actions and can interact with tools to accomplish tasks. |

To prepare for future agent development, implemented two reusable Python functions.

#### `get_price()`

Calculates the total price of a bakery product based on its unit price and quantity.

#### `check_order_availability()`

Checks whether a customer request follows the bakery's 24-hour advance order policy.

These functions serve as basic business tools that can later be integrated into an AI agent.

## Repository Structure

```text
agenticAI-Day3/
│
├── agenticAI_Day3.ipynb
├── tests.csv
└── README.md
```

| File | Description |
|---|---|
| `agenticAI_Day3.ipynb` | Google Colab notebook containing the implementation, experiments, and execution results. |
| `tests.csv` | Dataset containing customer questions and expected response keywords. |
| `README.md` | Documentation describing the project, implementation, and learning outcomes. |

## Key Learning Outcomes

Through this practical implementation, I gained hands-on experience in:

- Designing structured system prompts for business applications.
- Building LLM chains using LangChain.
- Integrating Groq-hosted language models.
- Managing conversation history and contextual responses.
- Evaluating LLM outputs using automated testing.
- Measuring chatbot performance using pass rates.
- Experimenting with prompt optimization and temperature settings.
- Understanding the basic architecture of AI agents.
- Creating reusable Python functions for business operations.
- Preparing applications for future tool-based agent integration.

## Task Status

**Completed Successfully**

The Day 3 practical implementation was completed, including chatbot development, system prompt engineering, automated testing, prompt improvement experiments, and exploration of AI agent fundamentals.

## Learning Journey

- Day 1: Understanding LLMs and Making Your First API Call
- Day 2: Prompts, Memory & Python for AI Agents
- Day 3: Building an AI Customer Support Assistant with LangChain and Groq

This practical represents the third step in my **Drive Ready – AI Agents | One Person Company (OPC) 2026** learning journey.

I will continue developing my skills in Generative AI, LangChain, prompt engineering, AI agents, and real-world AI application development through daily hands-on projects.

## Author

**Muvvala Ratna Sundara Balaji**

B.Tech – Computer Science and Engineering Student