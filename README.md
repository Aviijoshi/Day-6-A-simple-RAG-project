# YouTube RAG Chatbot 🎥

A Retrieval-Augmented Generation (RAG) project that extracts YouTube video transcripts and answers user questions based on video content using LangChain and Groq.

### Tech Stack
- Python
- LangChain
- Groq (`openai/gpt-oss-20b`)
- HuggingFace Embeddings
- FAISS
- YouTube Transcript API

### Workflow
1. Extract transcripts from YouTube videos.
2. Split transcripts into smaller chunks using `RecursiveCharacterTextSplitter`.
3. Generate embeddings using HuggingFace (`all-MiniLM-L6-v2`).
4. Store embeddings in FAISS Vector Store.
5. Retrieve relevant chunks using similarity search.
6. Create prompts using `PromptTemplate`.
7. Build chains using `RunnableParallel`, `RunnableLambda` and `RunnablePassthrough`.
8. Generate answers using Groq LLM.

### Key Concepts Learned
- Retrieval-Augmented Generation (RAG)
- Indexing and Text Splitting
- Embedding Generation
- Vector Stores and Similarity Search
- Retrievers
- Prompt Templates
- LangChain Runnables

### RAG Architecture

```text
YouTube Video
      ↓
Transcript Extraction
      ↓
Text Splitting
      ↓
Embedding Generation
      ↓
FAISS Vector Store
      ↓
Similarity Search
      ↓
Relevant Context
      ↓
Prompt + User Question
      ↓
Groq LLM
      ↓
Final Answer
```
