# 🚀 RAG Project 1

## 📝 Overview

RAG Project 1 is a Python-based **Retrieval-Augmented Generation (RAG)** project designed to explore and implement applications that combine document retrieval with Large Language Models (LLMs).

The goal is to build a system that retrieves relevant information from external knowledge sources and uses that context to generate accurate, relevant, and context-aware responses.

The project provides a foundation for experimenting with document processing, embedding models, vector databases, and LLM-powered question-answering systems.

## 🎯 Project Goals

- Load and process documents from different sources.
- Extract and clean document content.
- Split documents into manageable text chunks.
- Generate vector embeddings using embedding models.
- Store and retrieve embeddings using vector databases.
- Retrieve relevant information based on user queries.
- Integrate Large Language Models (LLMs).
- Build an end-to-end Retrieval-Augmented Generation pipeline.

## 🛠️ Technologies

| Technology            | Purpose                              |
| --------------------- | ------------------------------------ |
| Python 3.12+          | Primary programming language         |
| LangChain             | RAG application framework            |
| ChromaDB              | Vector database                      |
| FastEmbed             | Text embedding generation            |
| Sentence Transformers | Embedding models                     |
| Ollama                | Local LLM integration                |
| Unstructured          | Document processing                  |
| PDFPlumber            | PDF text extraction                  |
| ElevenLabs            | Text-to-speech and audio integration |
| setuptools            | Python packaging and build system    |
| pytest                | Testing framework                    |
| Ruff                  | Code linting and formatting          |

## 📁 Project Structure

```text
rag-project-1/
│
├── .venv/                      # Python virtual environment
│
├── .vscode/                    # VS Code configuration
│
├── data/
│   └── documents/              # Source documents
│
├── src/
│   └── rag_project_1/
│       └── __init__.py         # Python package initialization
│
├── tests/                      # Automated tests
│
├── pyproject.toml              # Project configuration and dependencies
├── README.md                   # Project documentation
└── .gitignore                  # Git ignore configuration
```

## 🚀 Getting Started

Follow these steps to set up the project on your local machine.

### 1. Clone the Repository

```bash
git clone https://github.com/olwenza/rag-project-1.git
cd rag-project-1
```

### 2. Create a Python Virtual Environment

```bash
python3 -m venv .venv
```

### 3. Activate the Virtual Environment

For macOS/Linux:

```bash
source .venv/bin/activate
```

Once activated, your terminal should display `(.venv)`.

### 4. Upgrade Python Packaging Tools

```bash
python3 -m pip install --upgrade pip setuptools wheel
```

### 5. Configure Project Dependencies

This project uses **pyproject.toml** as the single source of truth for project metadata, build configuration, and dependencies.

Example configuration:

```toml
[build-system]
requires = ["setuptools>=77.0.3"]
build-backend = "setuptools.build_meta"

[project]
name = "rag-project-1"
version = "0.1.0"
description = "A Python-based Retrieval-Augmented Generation project"
requires-python = ">=3.12"

dependencies = [
    "chromadb",
    "elevenlabs",
    "fastembed",
    "langchain",
    "langchain-community",
    "langchain-ollama",
    "langchain-text-splitters",
    "ollama",
    "pdfplumber",
    "sentence-transformers",
    "unstructured",
]

[project.optional-dependencies]
dev = [
    "pytest",
    "ruff",
]

[tool.setuptools.packages.find]
where = ["src"]

[tool.pytest.ini_options]
testpaths = ["tests"]

[tool.ruff]
line-length = 88
```

### 6. Create the Project Directory Structure

```bash
mkdir -p src/rag_project_1
mkdir -p data/documents
mkdir -p tests
touch src/rag_project_1/__init__.py
```

### 7. Install the Project and Dependencies

**Editable Installation (Recommended for Development):**

```bash
python3 -m pip install -e .
```

Editable installation allows you to modify your source code without reinstalling the package.

**Install Development Dependencies:**

```bash
python3 -m pip install -e ".[dev]"
```

This installs the main project dependencies along with development tools such as pytest and Ruff.

**Standard Installation:**

```bash
python3 -m pip install .
```

### 8. Verify the Installation

Check project information:

```bash
python3 -m pip show rag-project-1
```

Check installed packages:

```bash
python3 -m pip list
```

Verify the package import:

```bash
python3 -c "import rag_project_1; print('RAG project is working!')"
```

Expected output:

```text
RAG project is working!
```

### 9. Run Your Python Code

```bash
python3 your_file.py
```

### 10. Run Tests

Execute automated tests:

```bash
pytest
```

### 11. Run Ruff

Check code quality:

```bash
ruff check .
```

Format Python code:

```bash
ruff format .
```

### 12. Deactivate the Virtual Environment

```bash
deactivate
```

## 📦 Dependency Management

This project follows modern Python packaging practices using `pyproject.toml`.

All application dependencies are declared under:

```toml
[project]
dependencies = [
    "chromadb",
    "langchain",
    "ollama",
]
```

Development dependencies are declared separately:

```toml
[project.optional-dependencies]
dev = [
    "pytest",
    "ruff",
]
```

### Install Application Dependencies

```bash
python3 -m pip install -e .
```

### Install Development Dependencies

```bash
python3 -m pip install -e ".[dev]"
```

### Update Dependencies

After modifying dependencies in `pyproject.toml`, run:

```bash
python3 -m pip install -e ".[dev]"
```

## 🔧 Troubleshooting

### Error: `-e option requires 1 argument`

Incorrect command:

```bash
python3 -m pip install -e
```

Correct command:

```bash
python3 -m pip install -e .
```

The `-e` option requires a project path. The period (`.`) represents the current project directory.

### Error: `ModuleNotFoundError`

If Python cannot find your project package, verify that the following structure exists:

```text
src/
└── rag_project_1/
    └── __init__.py
```

Reinstall the project:

```bash
python3 -m pip install -e .
```

Test the import again:

```bash
python3 -c "import rag_project_1; print('RAG project is working!')"
```

### Error: Package Installation Fails

Upgrade packaging tools:

```bash
python3 -m pip install --upgrade pip setuptools wheel
```

Then reinstall:

```bash
python3 -m pip install -e ".[dev]"
```

## 🔐 Git Configuration

The project uses `.gitignore` to exclude generated files, virtual environments, caches, and sensitive environment variables.

Important exclusions include:

- `.venv/`
- `__pycache__/`
- `*.egg-info/`
- `.env`
- `.pytest_cache/`
- `.ruff_cache/`
- `build/`
- `dist/`

## ⏬ Download

Clone the repository:

```bash
git clone https://github.com/olwenza/rag-project-1.git
```

## ✏️ Author

**Ivan Augustino**

[LinkedIn - @ivanaugustino](https://www.linkedin.com/in/ivanaugustino/)

## 📄 License

This project is licensed under the MIT License.
