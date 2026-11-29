# SmallRAG

SmallRAG is an open-source collection of retrieval-augmented generation (RAG) examples. It includes a Gradio PDF question-answering app and two Jupyter notebooks that teach document retrieval, conversational memory, vector storage optimization, embedding costs, and retrieval evaluation.

## What this repository contains

### PDF RAG chatbot

[`qabot.py`](qabot.py) is the runnable application in this repository. It provides a Gradio web interface where a user uploads a PDF and asks questions about its contents.

The pipeline is:

1. Load the uploaded PDF with `PyPDFLoader`.
2. Split its text into overlapping chunks of 1,000 characters.
3. Convert each chunk into embeddings with IBM `granite-embedding-278m-multilingual`.
4. Store the embeddings in an in-memory Chroma vector database.
5. Retrieve relevant chunks for a user's question.
6. Send the question and retrieved context to IBM watsonx.ai's Mistral model.
7. Return an answer generated only from the retrieved document context.

The app defaults to:

- Generation model: `mistralai/mistral-small-3-1-24b-instruct-2503`
- Embedding model: `ibm/granite-embedding-278m-multilingual`
- Watsonx region: `us-south`
- Project: `skills-network`
- Maximum generated tokens: `256`
- Temperature: `0.5`
- Gradio server: `0.0.0.0:7860`

### Private-document RAG notebook

[`Summarize private documents using RAG LangChain and LLMs.ipynb`](Summarize%20private%20documents%20using%20RAG%20LangChain%20and%20LLMs.ipynb) demonstrates the complete RAG workflow:

- Downloading and loading private text documents
- Splitting documents into chunks
- Creating embeddings with Hugging Face
- Storing vectors in Chroma DB
- Generating answers with an IBM watsonx.ai LLM
- Creating `RetrievalQA` and conversational retrieval chains
- Applying prompt templates to reduce unsupported answers
- Maintaining chat history and building an interactive agent
- Returning source documents for an answer

### Vector-storage optimization notebook

[`Optimizing vector storage database with Plain Text.ipynb`](Optimizing%20vector%20storage%20database%20with%20Plain%20Text.ipynb) compares representations used for embeddings:

- Indented and compact JSON
- Human-readable plain text
- Body-only text

It measures token usage, wrapper syntax, truncation risk, embedding cost, and prompt cost. It also evaluates retrieval quality using recall and mean reciprocal rank (MRR). The main principle demonstrated is to embed meaningful text and store IDs, dates, access controls, URLs, and other metadata separately as scalar fields.

## Repository files

| File | Purpose |
| --- | --- |
| [`qabot.py`](qabot.py) | Gradio PDF question-answering application |
| [`Summarize private documents using RAG LangChain and LLMs.ipynb`](Summarize%20private%20documents%20using%20RAG%20LangChain%20and%20LLMs.ipynb) | RAG, LangChain, IBM watsonx.ai, prompt, memory, and agent tutorial |
| [`Optimizing vector storage database with Plain Text.ipynb`](Optimizing%20vector%20storage%20database%20with%20Plain%20Text.ipynb) | Embedding-format, vector-storage, cost, and retrieval-quality experiment |
| [`README.md`](README.md) | Repository overview and instructions |

## Quick start: PDF chatbot

### 1. Install dependencies

```bash
pip install ibm-watsonx-ai langchain langchain-core langchain-community langchain-ibm \
  chromadb pypdf gradio
```

For a fresh environment, use pinned versions when running notebooks or reproducible deployments. The notebooks contain additional package lists and installation cells.

### 2. Configure IBM watsonx.ai access

`qabot.py` uses the IBM watsonx SDK and the `skills-network` project. In an IBM Skills Network or watsonx environment, required credentials may be injected automatically. Outside that environment, configure credentials supported by the IBM SDK before launching the application.

The project ID and model settings are currently hard-coded:

```python
project_id = "skills-network"
url = "https://us-south.ml.cloud.ibm.com"
```

### 3. Run the application

```bash
python qabot.py
```

Open the local Gradio URL printed by the application. It also attempts to create a public Gradio share link.

## Using the PDF chatbot

1. Upload one PDF.
2. Enter a question about the PDF.
3. Submit the request.
4. The application retrieves matching document chunks and asks the language model to answer using that context.

Example questions:

- What is the main topic of this document?
- Summarize the introduction.
- What conditions are described in section three?
- Who is responsible for the process described here?

## Running the notebooks

```bash
pip install jupyter
jupyter notebook
```

Open either notebook and run the setup cells before using the later examples. The private-document notebook may download a sample text file and requires access to IBM watsonx.ai and Hugging Face dependencies.

The vector-storage notebook can run locally with NumPy, pandas, scikit-learn, matplotlib, and optional `tiktoken`; it uses a lightweight local embedding model as a demonstration.

## Architecture summary

```text
PDF or text document
        |
        v
Document loader
        |
        v
Text chunking
        |
        v
Embedding model
        |
        v
Chroma vector database
        |
        v
Similarity retrieval <- user question
        |
        v
Retrieved context + question
        |
        v
IBM watsonx.ai language model
        |
        v
Grounded answer
```

## Current limitations

- `qabot.py` rebuilds the vector database for every query.
- It stores vectors in memory because Chroma is initialized without a persistent directory.
- The IBM project ID and model IDs are hard-coded.
- It is designed for a single uploaded PDF rather than multi-document indexing.
- Answers depend on watsonx.ai availability and configured credentials.
- The app does not expose retrieved source passages or page numbers in its response.
- The notebooks are educational labs and may contain environment-specific setup, exercise placeholders, or pinned package versions.

## Contributing

Issues and pull requests are welcome. Useful improvements include persistent vector storage, multi-PDF support, source citations, configurable models and credentials, streamed responses, automated tests, dependency management, and Docker support.

## License

No license file is currently included in this repository. Contact the repository owner before reusing the code or notebooks outside this project.