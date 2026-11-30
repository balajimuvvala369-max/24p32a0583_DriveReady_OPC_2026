# Agentic AI – Day 5: Memory & Retrieval-Augmented Generation (RAG)

### Project: Sweet Crumbs – AI Bakery Assistant 🍰

## Project Overview

Day 5 of my Agentic AI learning journey focuses on building an intelligent AI-powered bakery assistant using **Retrieval-Augmented Generation (RAG)** and conversational memory.

As part of this practical implementation, I developed an AI assistant for **Sweet Crumbs Home Bakery** that retrieves relevant business information from a ChromaDB vector database and generates context-aware responses to customer queries.

The project combines semantic search, knowledge retrieval, custom AI agent tools, and conversation memory using LangChain and LangGraph.

This practical demonstrates how RAG and memory can improve the accuracy, relevance, and continuity of AI-powered customer support applications.

## Learning Objectives

- Understand the fundamentals of Retrieval-Augmented Generation (RAG).
- Store business information in a vector database.
- Retrieve relevant information using semantic search.
- Integrate knowledge retrieval as an AI agent tool.
- Maintain conversation context across multiple interactions.
- Implement thread-based conversation memory.
- Reduce hallucinations by grounding responses in stored knowledge.
- Understand the relationship between LLMs, vector databases, and AI agents.

## Technologies and Tools Used

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| Google Colab | Development environment |
| Groq API | LLM inference |
| LangChain | LLM integration and tool development |
| LangGraph | Agent workflow and memory management |
| ChromaDB | Vector database |
| RAG | Knowledge retrieval and grounded response generation |

## Project: Sweet Crumbs AI Bakery Assistant

Developed a conversational AI assistant that answers customer questions about bakery products, policies, and services using a predefined knowledge base.

Instead of depending only on the LLM's internal knowledge, the assistant retrieves relevant information from the bakery's FAQ database before generating responses.

### Key Features

- Retrieves bakery policies using semantic search.
- Answers customer questions using stored business information.
- Uses ChromaDB as a vector-based knowledge store.
- Integrates FAQ retrieval as a custom AI agent tool.
- Maintains conversation history using checkpoint-based memory.
- Supports separate conversation threads for different customers.
- Provides grounded responses based on retrieved information.
- Avoids inventing business policies when information is unavailable.

## Key Implementations

### 1. ChromaDB Knowledge Base

Created a ChromaDB collection named `sweet_crumbs_faq` to store 12 bakery-related facts.

The knowledge base contains information about:

- Delivery policies and charges
- Accepted payment methods
- Order cancellation policies
- Photo cake requirements
- Advance order notice periods
- Eggless cake availability
- Allergen information
- Cake storage instructions
- Custom cake messages
- Candle availability
- Discounts and offers
- Customer pickup timings

This knowledge base serves as the information source for answering bakery-related questions.

### 2. Semantic Search and Information Retrieval

Implemented vector-based semantic search to retrieve relevant bakery information based on the meaning of customer questions.

The retrieval system identifies relevant FAQ entries even when the customer's wording differs from the stored information.

#### Example

**Customer Query:**

"What is your delivery policy and delivery charge?"

**Retrieved Information:**

"We deliver within 5 km of the bakery. Delivery is ₹50 and is free for orders above ₹1,000."

The retrieved information is then used by the assistant to generate a relevant response.

### 3. Custom FAQ Search Tool

Developed a custom `search_faq` tool that connects the AI agent to the ChromaDB knowledge base.

The tool enables the agent to:

1. Identify policy-related customer questions.
2. Search the FAQ database.
3. Retrieve relevant business information.
4. Use the retrieved information to formulate an answer.

This implementation demonstrates how an AI agent can use external knowledge sources through custom tools.

### 4. Conversational Memory Using LangGraph

Implemented checkpoint-based conversational memory to maintain context across multiple interactions.

The memory system enables the assistant to remember relevant details from previous messages within the same conversation.

Used separate thread IDs to maintain independent conversation histories for different customers.

This helps prevent conversation context from being mixed between customers.

### 5. Retrieval-Augmented Generation (RAG)

Implemented a basic RAG workflow that combines semantic retrieval with LLM-based response generation.

The workflow follows these steps:

1. Customer submits a question.
2. The agent identifies the need for external information.
3. The FAQ search tool retrieves relevant documents from ChromaDB.
4. Retrieved information is provided to the LLM as context.
5. The LLM generates a response grounded in the retrieved information.
6. The assistant responds to the customer.

<text color="secondary" size="sm">RAG Workflow</text>

<box border radius="lg" padding={3} gap={2}>
  <box background="surface-secondary" radius="md" padding={3} align="center">
    **Customer Question**
  </box>
  <row justify="center">
    <icon name="arrow-down" color="secondary" size="lg"/>
  </row>
  <box background="surface-secondary" radius="md" padding={3} align="center">
    **FAQ Semantic Search**
    <text color="secondary" size="sm">ChromaDB retrieves relevant information</text>
  </box>
  <row justify="center">
    <icon name="arrow-down" color="secondary" size="lg"/>
  </row>
  <box background="surface-secondary" radius="md" padding={3} align="center">
    **LLM Response Generation**
    <text color="secondary" size="sm">Groq model uses retrieved context</text>
  </box>
  <row justify="center">
    <icon name="arrow-down" color="secondary" size="lg"/>
  </row>
  <box background="surface" border radius="md" padding={3} align="center">
    **Grounded Customer Response**
  </box>
</box>

### 6. Reliable and Grounded Responses

Configured the assistant to use retrieved information when answering bakery policy questions.

The system was designed to:

- Prefer information retrieved from the FAQ database.
- Avoid making unsupported business promises.
- Respond appropriately when relevant information is unavailable.
- Reduce the risk of hallucinated business policies.

This approach improves the reliability of the chatbot for business-related customer support.

## Testing and Validation

The project includes test cases to evaluate the retrieval system and conversational memory.

Testing covered:

- Delivery policy retrieval.
- Allergen information retrieval.
- Photo cake advance notice requirements.
- UPI payment availability.
- Questions outside the bakery's knowledge base.
- Conversation context across multiple messages.
- Independent memory across different customer thread IDs.

These tests helped verify the assistant's ability to retrieve relevant information and maintain appropriate conversation context.

## How to Run

### Step 1: Open the Notebook

Open the Day 5 notebook in Google Colab.

### Step 2: Install Dependencies

Install the required Python packages used in the implementation.

### Step 3: Configure the Groq API Key

Add your `GROQ_API_KEY` securely using Google Colab Secrets.

### Step 4: Initialize the Knowledge Base

Run the setup cells to create the ChromaDB FAQ collection and store the bakery information.

### Step 5: Configure the FAQ Search Tool

Create and register the `search_faq` tool with the AI agent.

### Step 6: Configure Conversational Memory

Initialize the LangGraph checkpointing mechanism and configure separate thread IDs for customer conversations.

### Step 7: Run the Assistant

Execute the notebook cells in order and test the assistant using customer queries.

### Step 8: Verify the Results

Check the retrieved FAQ information and test whether the assistant maintains conversation context correctly.

**Security Note:** Never upload API keys or credentials to GitHub. Use environment variables or secure secret-management tools.

## Key Learning Outcomes

Through this practical implementation, I gained hands-on experience in:

- Understanding the architecture of Retrieval-Augmented Generation.
- Working with vector databases and semantic search.
- Creating and managing a ChromaDB knowledge base.
- Retrieving relevant business information from stored documents.
- Integrating retrieval tools into AI agents.
- Managing conversation memory using LangGraph.
- Implementing thread-based checkpointing.
- Building more context-aware and reliable AI assistants.
- Grounding LLM responses in external knowledge sources.

This practical helped me understand how combining **RAG, memory, and tool integration** can transform a basic chatbot into a more intelligent and context-aware AI assistant.

## Future Improvements

- Expand the bakery FAQ knowledge base.
- Improve semantic retrieval accuracy.
- Experiment with different embedding models.
- Add a web-based chatbot interface.
- Integrate order tracking and customer support features.
- Implement advanced RAG techniques such as reranking.
- Explore long-term memory and personalized customer interactions.

## Task Status

**Completed Successfully**

The Day 5 practical implementation was completed, covering ChromaDB knowledge storage, semantic search, RAG-based response generation, custom FAQ tools, and conversational memory using LangGraph.

## Learning Journey

- Day 1: Understanding LLMs and Making Your First API Call
- Day 2: Prompts, Memory & Python for AI Agents
- Day 3: Building an AI Customer Support Assistant
- Day 4: Tools, Structured Output & Google Sheets Integration
- Day 5: Memory & Retrieval-Augmented Generation (RAG)

This practical represents the fifth step in my **Drive Ready – AI Agents | One Person Company (OPC) 2026** learning journey.

I will continue exploring Generative AI, RAG systems, memory management, LangChain, LangGraph, and real-world AI agent development through daily hands-on projects.

## Author

**Muvvala Ratna Sundara Balaji**

B.Tech – Computer Science and Engineering Student