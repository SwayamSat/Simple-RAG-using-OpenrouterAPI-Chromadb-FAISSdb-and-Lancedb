# Simple RAG using OpenRouter API, ChromaDB, FAISS, and LanceDB

A Retrieval-Augmented Generation (RAG) implementation that demonstrates document loading, text splitting, and vector database operations using multiple vector stores.

## Features

- **Multiple Document Loaders**: Support for text files, web pages, and PDF documents
- **Text Chunking**: Recursive character text splitting with configurable chunk size and overlap
- **Vector Embeddings**: OpenAI embeddings via OpenRouter API
- **Multiple Vector Stores**: 
  - ChromaDB
  - FAISS
  - LanceDB

## Prerequisites

- Python 3.8+
- OpenRouter API key
- LangChain API key (optional, for tracing)

## Installation

1. Clone the repository:
```bash
git clone https://github.com/SwayamSat/Simple-RAG-using-OpenrouterAPI-Chromadb-FAISSdb-and-Lancedb.git
cd Simple-RAG-using-OpenrouterAPI-Chromadb-FAISSdb-and-Lancedb
```

2. Install dependencies:
```bash
pip install -r requirements.txt
```

3. Create a `.env` file with your API keys:
```
OPENROUTER_API_KEY=your_openrouter_api_key
LANGCHAIN_API_KEY=your_langchain_api_key
```

## Usage

Open and run the `simplerag.ipynb` notebook in Jupyter or VS Code to:

1. Load documents from various sources (text files, web pages, PDFs)
2. Split documents into chunks
3. Create vector embeddings
4. Store embeddings in different vector databases
5. Perform similarity searches

## Project Structure

```
.
├── simplerag.ipynb      # Main notebook with RAG implementation
├── requirements.txt     # Python dependencies
├── text.txt            # Sample text file
└── README.md           # This file
```

## Screenshots

<img width="1428" height="757" alt="Screenshot 2025-11-13 010920" src="https://github.com/user-attachments/assets/b9a53761-ce8d-4be4-b06c-27c1559a723a" />
<img width="1411" height="717" alt="Screenshot 2025-11-13 010534" src="https://github.com/user-attachments/assets/8d7847fa-e678-4e54-a2fb-78c119ae6de4" />
<img width="1422" height="780" alt="Screenshot 2025-11-13 010513" src="https://github.com/user-attachments/assets/13ed9277-32c0-470d-8c8c-c5a3dbf81fd1" />


## Vector Stores Comparison

| Vector Store | Speed | Scalability | Persistence |
|-------------|-------|-------------|-------------|
| ChromaDB    | Fast  | Good        | Yes         |
| FAISS       | Very Fast | Excellent | Optional |
| LanceDB     | Fast  | Excellent   | Yes         |

## Technologies Used

- [LangChain](https://langchain.com/) - Framework for LLM applications
- [OpenRouter](https://openrouter.ai/) - API gateway for LLM models
- [ChromaDB](https://www.trychroma.com/) - Vector database
- [FAISS](https://github.com/facebookresearch/faiss) - Facebook AI Similarity Search
- [LanceDB](https://lancedb.com/) - Modern vector database

## License

This project is open source and available under the MIT License.

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## Contact

For questions or feedback, please open an issue on GitHub.
