# Contextual Support Bot

An agentic customer support system designed for NovaMart, featuring RAG-based retrieval, intent detection, and automated refund processing.

## 🚀 Features
- **RAG Retriever**: Uses TF-IDF and Cosine Similarity to search a local knowledge base.
- **Intent Detection**: Automatically distinguishes between general policy questions and refund requests.
- **Order ID Extraction**: Combines Regex and LLM fallback to extract order identifiers.
- **Mock Tool Integration**: Simulates real-world API calls for refund processing.
- **Structured Output**: Uses Pydantic to ensure all agent responses follow a strict JSON schema.

## 🛠️ Tech Stack
- **Python**
- **LangChain**
- **OpenAI (GPT-4o-mini)**
- **Pydantic**
- **Scikit-Learn**

## 📋 Setup
1. Add your `OPENAI_API_KEY` to Colab Secrets.
2. Run the notebook cells sequentially to initialize the bot and run test cases.
