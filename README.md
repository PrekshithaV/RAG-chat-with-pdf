# 📄 RAG – Chat with PDF

A simple **Retrieval-Augmented Generation (RAG)** application that allows users to interact with a PDF document by asking questions and receiving answers based on the document's content.

## 🚀 Project Overview

This project demonstrates how RAG works by combining document processing, vector search, and Large Language Models (LLMs).

The application reads a PDF, splits its content into smaller chunks, stores them as embeddings using ChromaDB, and retrieves the most relevant chunks based on the user's question.

Groq LLM then uses the retrieved context to generate an answer.

## ✨ Features

- Extract text from PDF documents.
- Split extracted text into smaller chunks with overlapping content.
- Generate and store embeddings using ChromaDB.
- Retrieve the most relevant chunks based on user queries.
- Generate context-based answers using Groq LLM.
- Interactive interface built with Streamlit.
- Prevent unsupported answers by instructing the LLM to respond only from retrieved notes.

## 🛠️ Tech Stack

- **Python 3.12** – Programming language
- **Streamlit** – User interface
- **PyPDF** – PDF text extraction
- **ChromaDB** – Vector database and similarity search
- **Groq API** – LLM integration

## ⚙️ How It Works

1. **PDF Reading:** Extracts text from the PDF using PyPDF.
2. **Chunking:** Divides the extracted text into smaller chunks with overlapping content.
3. **Embedding & Storage:** ChromaDB generates embeddings and stores the document chunks.
4. **Retrieval:** Finds the most relevant chunks based on the user's question.
5. **LLM Response:** Sends the retrieved context and question to Groq.
6. **Answer Generation:** Generates an answer using only the retrieved document context.

## 📂 Project Structure

```text
rag-chat-with-pdf/
│
├── app.py
├── RAG_test_story.pdf
├── requirements.txt
├── .gitignore
└── README.md
```

## ⚙️ Installation & Setup

For detailed installation instructions, Python 3.12 setup, package installation, and step-by-step execution, refer to the provided **RAG-Chat-with-your-PDF-Notes** guide.

**Quick Start (Windows):**

1. Clone the repository:
   ```bash
   git clone https://github.com/YOUR_USERNAME/rag-chat-with-pdf.git
   ```

2. Navigate to the project folder:
   ```bash
   cd rag-chat-with-pdf
   ```

3. Install dependencies:
   ```bash
   py -3.12 -m pip install -r requirements.txt
   ```

4. Configure your Groq API key in `.streamlit/secrets.toml`.

5. Run the application:
   ```bash
   py -3.12 -m streamlit run app.py
   ```

## 🧪 Sample Questions

The application can be tested using the included story PDF, *The Lighthouse That Remembered*.

- Who is Mira's grandfather?
- Why did Arun leave the lighthouse?
- What was the name of Elias's boat?
- How old was Mira?
- How does the lighthouse lamp work?

## 🎯 Learning Outcomes

Through this project, I explored:

- Understanding the fundamentals of Retrieval-Augmented Generation.
- PDF text extraction and document preprocessing.
- Text chunking and overlapping strategies.
- Vector embeddings and similarity search.
- Integrating an LLM through the Groq API.
- Building an interactive AI application using Streamlit.

## 🔮 Future Improvements

- Allow users to upload their own PDF documents.
- Improve retrieval accuracy and chunking strategies.
- Add chat history and conversational memory.
- Support multiple PDF documents.
- Improve the user interface.

---

**Built with Python, Streamlit, ChromaDB and Groq.**

*This project was developed as a hands-on learning experience to understand and implement a basic RAG pipeline.*
