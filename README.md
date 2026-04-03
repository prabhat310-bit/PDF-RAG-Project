📄 PDF RAG System (LLM-Powered Document Q&A)

An end-to-end Retrieval-Augmented Generation (RAG) system that allows users to upload PDF documents and ask questions based on their content using Large Language Models (LLMs).

🚀 Features
📄 Upload and process PDF documents
🧠 Extract text, tables, and images
✂️ Intelligent text chunking for better context
🔍 Semantic search using vector embeddings
🤖 Context-aware answers using LLM (Gemini)
📊 Table-aware understanding using structured extraction
📚 Source traceability with page-level metadata
🌐 Interactive UI built with Streamlit

🧱 Architecture
                ┌───────────────┐
                │   User (UI)   │
                └──────┬────────┘
                       │
                Upload PDF
                       │
        ┌──────────────▼──────────────┐
        │     Ingestion Pipeline      │
        │-----------------------------│
        │ Text Extraction (PyMuPDF)   │
        │ Table Extraction (pdfplumber)│
        │ Chunking (LangChain)        │
        │ Embeddings Generation       │
        │ Store in ChromaDB           │
        └──────────────┬──────────────┘
                       │
                User Query
                       │
        ┌──────────────▼──────────────┐
        │       Query Pipeline        │
        │-----------------------------│
        │ Query Embedding             │
        │ Vector Search (ChromaDB)    │
        │ Retrieve Top-K Chunks       │
        │ LLM Response (Gemini)       │
        └──────────────┬──────────────┘
                       │
                📌 Final Answer

🧠 How It Works

🧾 Ingestion Phase
Upload PDF
Extract:
Text (PyMuPDF)
Tables (pdfplumber)
Convert content into chunks
Generate embeddings
Store embeddings in vector database (ChromaDB)

💬 Query Phase
User enters a question
Convert query into embedding
Perform semantic similarity search
Retrieve relevant chunks
Pass context + query to LLM
Generate accurate answer

🛠️ Tech Stack
Python
Streamlit – UI
PyMuPDF – Text & image extraction
pdfplumber – Table extraction
LangChain – Chunking
ChromaDB – Vector database
Gemini API / HuggingFace – Embeddings & LLM

📂 Project Structure
pdf_rag_project/
│
├── app.py                # Streamlit UI
├── parser.py             # Text & image extraction
├── tables.py             # Table extraction
├── chunking.py           # Chunking logic
├── embeddings.py         # Embedding generation
├── vectordb.py           # Vector DB operations
├── query.py              # Retrieval logic
├── llm.py                # LLM response generation
│
├── data/                 # Extracted files
├── requirements.txt
└── .env

4️⃣ Run the app
streamlit run app.py

🧪 Example Queries
“What is this document about?”
“Summarize page 2”
“What does the table show?”
“Explain the key findings”

⚠️ Challenges & Learnings
Handling unstructured PDF data
Improving retrieval accuracy
Managing chunk size and overlap
Reducing LLM hallucinations using context grounding
Extracting structured tables from PDFs

🎯 Key Concepts
Retrieval-Augmented Generation (RAG)
Embeddings & Vector Search
Semantic Similarity
Prompt Engineering
Document Parsing

📌 Author

Prabhat Singh

GitHub: https://github.com/prabhat310-bit
