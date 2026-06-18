#RAG-Powered-AI-Chatbot

Overview

This RAG Chatbot is an AI-powered conversational application built using LangGraph, LangChain, Hugging Face LLMs, FAISS, and Streamlit. The chatbot supports Retrieval-Augmented Generation (RAG) over uploaded PDF documents while also providing web search, stock market information, and calculator functionalities through dynamic tool calling.

The application maintains conversation memory across multiple chat sessions using SQLite checkpointing and allows users to manage multiple conversation threads seamlessly.

Features
Document Intelligence (RAG)
Upload PDF documents directly through the UI
Automatic document parsing and chunking
Semantic search using vector embeddings
Context-aware question answering
Thread-specific document retrieval
AI Agent with Tool Calling

The chatbot can dynamically select and use tools based on user queries:

PDF Document Retrieval (RAG)
Web Search
Stock Price Lookup
Calculator Operations
Persistent Memory
Multi-session conversation tracking
SQLite-based checkpoint storage
Conversation recovery across sessions
Thread-specific memory management
Interactive User Interface
Streamlit-powered web application
Real-time response streaming
Multiple chat thread management
PDF upload and indexing dashboard
Tool execution status indicators
System Architecture
User
  │
  ▼
Streamlit UI
  │
  ▼
LangGraph Workflow
  │
  ├── Chat Node (LLM)
  │
  ├── Tool Node
  │      ├── RAG Tool
  │      ├── Web Search Tool
  │      ├── Stock Price Tool
  │      └── Calculator Tool
  │
  ▼
SQLite Checkpointer
  │
  ▼
Conversation Memory
Tech Stack
AI & LLM
LangGraph
LangChain
Hugging Face
DeepSeek V4 Flash
Sentence Transformers
Vector Database
FAISS
Frontend
Streamlit
Database
SQLite
APIs & Tools
Alpha Vantage API
DuckDuckGo Search
Programming Language
Python

Workflow
1. PDF Ingestion
PDF Upload
    ↓
Document Loading
    ↓
Text Chunking
    ↓
Embedding Generation
    ↓
FAISS Index Creation
    ↓
Retriever Storage
2. Query Processing
User Query
    ↓
LLM Analysis
    ↓
Tool Selection
    ↓
Tool Execution
    ↓
Response Generation
Project Structure
project/
│
├── langgraph_rag_backend.py
│   ├── LLM Configuration
│   ├── Embeddings
│   ├── PDF Processing
│   ├── Tool Definitions
│   ├── LangGraph Workflow
│   └── SQLite Checkpointing
│
├── app.py
│   ├── Streamlit UI
│   ├── Chat Management
│   ├── PDF Upload
│   └── Response Streaming
│
├── chatbot.db
│
├── requirements.txt

Create a .env file:

HUGGINGFACEHUB_API_TOKEN=your_token_here
Run Application
streamlit run app.py

Application will start at:

Your Local host
Supported Capabilities
PDF Question Answering
Upload a research paper and ask:

"What are the key findings?"
"Summarize chapter 3"
"Explain the methodology section"
Stock Price Retrieval
What is the latest stock price of AAPL?
Web Search
Latest AI news
Calculator
Calculate 250 * 45
Key Learning Outcomes
Retrieval-Augmented Generation (RAG)
LangGraph Agent Workflows
Tool Calling Architecture
Vector Databases (FAISS)
Embeddings and Semantic Search
Conversation Memory Management
Streamlit Application Development
LLM Integration using Hugging Face
Multi-Agent AI Systems
Production-Oriented Chatbot Design
Future Enhancements
Multi-document retrieval
Conversation analytics dashboard
OCR support for scanned PDFs
Hybrid search (Keyword + Semantic Search)
Advanced memory management
Support for DOCX, PPT, and Excel files

Author
Dinesh Boini

B.Tech Computer Science & Engineering

Skills: Generative AI, LangGraph, LangChain, RAG, LLMs, Machine Learning, NLP, Python, SQL, Streamlit, FAISS, Vector Databases
