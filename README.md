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

![alt text](image.png)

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
