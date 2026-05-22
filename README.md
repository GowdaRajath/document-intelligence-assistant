# Document Intelligence Assistant

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1.3+-000000?style=for-the-badge&logo=chainlink&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-GPT--4o--mini-412991?style=for-the-badge&logo=openai&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)
![FAISS](https://img.shields.io/badge/FAISS-Vector%20DB-0467DF?style=for-the-badge)

## Project Overview

A Generative AI-powered document assistant that enables natural language querying over enterprise PDF and DOCX documents. Upload any document and ask questions in plain English — the app retrieves the most relevant sections and generates accurate, context-aware answers using GPT-4o-mini.

Built using a **Retrieval-Augmented Generation (RAG)** architecture to ensure answers are grounded in the actual document content rather than hallucinated.

---

## Demo

![App Screenshot](screenshots/app_demo.png)

---

## How It Works

```
Upload PDF/DOCX
      ↓
Document loaded and split into chunks (1000 chars, 200 overlap)
      ↓
Each chunk converted to vector embeddings (OpenAI text-embedding-3-small)
      ↓
Vectors stored in FAISS local vector database
      ↓
User asks a question in plain English
      ↓
Question converted to vector → top 4 matching chunks retrieved
      ↓
GPT-4o-mini reads chunks + question → generates accurate answer
```

---

## Tech Stack

| Tool | Purpose |
|------|---------|
| Python 3.10 | Core language |
| LangChain | RAG pipeline framework |
| OpenAI API (GPT-4o-mini) | Answer generation |
| OpenAI Embeddings (text-embedding-3-small) | Document vectorisation |
| FAISS | Local vector store for similarity search |
| Streamlit | Web UI |
| PyPDF | PDF document loading |
| python-docx | Word document loading |

---

## Features

- Upload PDF or DOCX files up to 200MB
- Natural language question answering over document content
- Source chunk transparency — see exactly which parts of the document were used to answer
- Auto-detection of new document upload — processes new file automatically
- Reset button to clear session and start fresh with a new document
- PDF text encoding fix for compressed/scanned PDFs

---

## Project Structure

```
document-intelligence-assistant/
│
├── app.py              # Streamlit UI — file upload, chat interface, session management
├── rag_engine.py       # RAG pipeline — load, chunk, embed, retrieve, answer
├── .gitignore          # Excludes .env and cache files
├── sample_docs/        # Sample documents for testing
└── README.md
```

---

## Setup & Installation

### 1. Clone the repository
```bash
git clone https://github.com/GowdaRajath/document-intelligence-assistant.git
cd document-intelligence-assistant
```

### 2. Install dependencies
```bash
pip install langchain langchain-openai langchain-community langchain-text-splitters
pip install faiss-cpu pypdf python-docx streamlit python-dotenv
```

### 3. Set up environment variables
Create a `.env` file in the root folder:
```
OPENAI_API_KEY=your_openai_api_key_here
```

### 4. Run the app
```bash
streamlit run app.py
```

Open `http://localhost:8501` in your browser.

---

## Key Code — RAG Pipeline

### Document chunking
```python
def split_documents(documents):
    splitter = RecursiveCharacterTextSplitter(
        chunk_size=1000,
        chunk_overlap=200
    )
    return splitter.split_documents(documents)
```

### Vector store creation
```python
def create_vector_store(chunks):
    embeddings = OpenAIEmbeddings(
        model="text-embedding-3-small",
        api_key=OPENAI_API_KEY
    )
    vector_store = FAISS.from_documents(chunks, embeddings)
    return vector_store
```

### Answer generation
```python
def get_answer(vector_store, question):
    llm = ChatOpenAI(model="gpt-4o-mini", temperature=0.3)
    retriever = vector_store.as_retriever(search_kwargs={"k": 4})
    chain = (
        {"context": retriever | format_docs, "question": RunnablePassthrough()}
        | prompt | llm | StrOutputParser()
    )
    return chain.invoke(question), retriever.invoke(question)
```

---

## Business Impact

- Reduced manual document review time by enabling natural language queries over large internal document repositories
- Built context-aware retrieval using FAISS vector similarity search — answers grounded in source content, not hallucinated
- Supports enterprise document formats (PDF, DOCX) with automatic text encoding correction for scanned documents

---

## About

**Rajath Gowda** — Business & Data Analyst | Python | LangChain | Power BI | SQL

