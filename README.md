# 📄 RAG Document Doubt App

A Retrieval-Augmented Generation (RAG) application that allows users to upload PDF documents and ask questions in natural language. The application retrieves relevant document chunks using vector embeddings and generates accurate answers using a Large Language Model.

---

## 🚀 Features

- 📂 Upload any PDF document
- 🔍 Semantic search using vector embeddings
- 🤖 LLM-powered question answering
- ⚡ Fast document retrieval using Chroma Vector Database
- 🖥️ Interactive Streamlit interface
- 🔐 Secure API key management using environment variables

---

## 🛠️ Tech Stack

- Python
- Streamlit
- LangChain
- ChromaDB
- HuggingFace Embeddings
- Groq LLM
- python-dotenv

---

## 📁 Project Structure

```
RAG-Document-Doubt-App
│
├── app.py
├── rag_utility.py
├── requirements.txt
├── README.md
├── .gitignore
├── .env.example
├── assets/
└── sample_docs/
```

---

## ⚙️ Installation

Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/RAG-Document-Doubt-App.git
```

Move inside the folder

```bash
cd RAG-Document-Doubt-App
```

Create virtual environment

```bash
python -m venv venv
```

Activate it

Windows

```bash
venv\Scripts\activate
```

Install dependencies

```bash
pip install -r requirements.txt
```

Create a `.env` file

```env
GROQ_API_KEY=your_api_key_here
```

Run the application

```bash
streamlit run app.py
```

---

## 🧠 How It Works

1. User uploads a PDF.
2. PDF is split into chunks.
3. Chunks are converted into embeddings.
4. Embeddings are stored in ChromaDB.
5. User asks a question.
6. Relevant chunks are retrieved.
7. Groq LLM generates the final response.

---

## 📸 Screenshots

### Home Page

assets\pdf rag app photo.jpg

### Upload Document

assets\_- visual selection.png

### Generated Answer

(Add screenshot here)

---

## 🔮 Future Enhancements

- Multiple PDF support
- Chat history
- Conversation memory
- Source highlighting
- OCR support for scanned PDFs
- Docker deployment

---

## 👨‍💻 Author

**Mehul Kumar**


GitHub:
https://github.com/mehul-aws20

LinkedIn:
(https://www.linkedin.com/in/mehul-kumar1351)
