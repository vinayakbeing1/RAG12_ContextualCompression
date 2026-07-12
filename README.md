[READ (5).md](https://github.com/user-attachments/files/29936174/READ.5.md)# Contextual Compression RAG using LangChain

A Retrieval-Augmented Generation (RAG) project demonstrating **Contextual Compression Retrieval** with LangChain and OpenAI. Instead of sending entire retrieved documents to the LLM, a contextual compressor extracts only the information relevant to the user's query, reducing token usage while improving response quality.

---

## Features

* PDF document ingestion
* Automatic text chunking
* Vector embeddings generation
* FAISS vector database
* Semantic similarity search
* Contextual Compression Retriever
* OpenAI GPT-4o Mini integration
* Question Answering pipeline
* Source document retrieval

---

## Project Structure

```
ContextualCompressionRAG/
│
├── data/
│   └── Understanding_Climate_Change.pdf
│
├── notebooks/
│   └── ContextualCompression.ipynb
│
├── .env
├── .gitignore
├── requirements.txt
├── README.md
└── LICENSE
```

---

## Installation

Clone the repository

```bash
git clone <repository-url>
cd ContextualCompressionRAG
```

Create a virtual environment

```bash
python -m venv venv
```

Activate the environment

### Windows

```bash
venv\Scripts\activate
```

### Linux / macOS

```bash
source venv/bin/activate
```

Install dependencies

```bash
pip install -r requirements.txt
```

---

## Configure OpenAI API Key

Create a `.env` file in the project root.

```text
OPENAI_API_KEY=your_openai_api_key
```

---

## Running the Project

Start Jupyter Notebook

```bash
jupyter notebook
```

Open the notebook and execute the cells sequentially.

---

## Workflow

1. Load PDF document
2. Split into chunks
3. Generate embeddings
4. Store embeddings in FAISS
5. Retrieve relevant chunks
6. Compress retrieved context using an LLM
7. Generate an answer with GPT-4o Mini
8. Return the answer along with source documents

---

## Technologies Used

* Python
* LangChain
* OpenAI GPT-4o Mini
* FAISS
* ChromaDB
* PyPDF
* Jupyter Notebook

---

## Example Query

```
What is the main topic of the document?
```

Example Output

```
The document discusses climate change, its causes, impacts, mitigation strategies, and adaptation approaches.
```

---

## Advantages of Contextual Compression

* Lower token usage
* Faster responses
* Improved retrieval quality
* Reduced irrelevant context
* Better RAG performance

---

## Requirements

* Python 3.10+
* OpenAI API Key
* Internet connection

---

## License

This project is intended for educational and research purposes.

```
```

