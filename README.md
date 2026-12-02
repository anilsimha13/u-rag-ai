# RAG

## Table of Contents

1. [Introduction to RAG](#introduction-to-rag)
   - [1.1 RAG - Basics](#rag---basics)
   - [1.2 Some Examples and Advantages of RAG](#some-examples-and-advantages-of-rag)
   - [1.3 Business usecases impact with RAG](#business-usecases-impact-with-rag)
   - [1.4 Prompt Engineering vs Fine-tuning vs RAG](#prompt-engineering-vs-fine-tuning-vs-rag)
2. [Core Components of RAG](#core-components-of-rag)
   - [2.1 Data Ingestion and Preprocessing](#data-ingestion-and-preprocessing)
   - [2.2 Query Processing and Output Generation Phase](#query-processing-and-output-generation-phase)
3. [Data Ingestion and Parsing Techniques](#data-ingestion-and-parsing-techniques)
   - [3.1 Project Structure and Environment Set up with UV package](#project-structure-and-environment-set-up-with-uv-package)

### Introduction to RAG

#### RAG - Basics

- **RAG**: RAG stands for Retrieval-Augmented Generation. It is a technique that combines retrieval-based methods with generative models to improve the quality and relevance of generated content.
  - **R** : Retrieval. This component is responsible for retrieving relevant information from a large corpus or database based on the input query.
  - **A** : Augmented. The retrieved information is used to augment the input, providing additional context for the generative model.
  - **G** : Generation. The generative model uses the augmented input to produce high-quality, contextually relevant content.

#### Some Examples and Advantages of RAG

- **Examples**:
  - Question Answering Systems: RAG can retrieve relevant documents and generate accurate answers.
  - Chatbots: Enhances chatbot responses by providing contextually relevant information.
  - Content Generation: Assists in generating articles, summaries, or reports with up-to-date information.

- **Advantages**:
  - Improved Accuracy: Combines retrieval and generation for more precise outputs.
  - Context Awareness: Utilizes external knowledge to provide contextually relevant responses.
  - Scalability: Can handle large corpora efficiently by retrieving only relevant information.

#### Business usecases impact with RAG

- **Customer Support**: RAG can provide agents with relevant information from knowledge bases, improving response times and accuracy.
- **Sales and Marketing**: Helps generate personalized content and recommendations based on retrieved customer data.
- **Research and Development**: Assists in quickly gathering relevant research papers and generating summaries.
- **E-commerce**: Enhances product search and recommendation systems by retrieving and generating contextually relevant product information.

#### Prompt Engineering vs Fine-tuning vs RAG

- **Prompt Engineering**: Involves crafting effective prompts to guide the generative model's output without modifying the model itself.
- **Fine-tuning**: Involves training the generative model on specific datasets to improve performance on particular tasks.
- **RAG**: Combines retrieval and generation, leveraging external knowledge to enhance the model's responses without extensive fine-tuning.

### Core Components of RAG

#### Data Ingestion and Preprocessing

- **Data Ingestion**: The process of collecting and importing data from various sources into the system for further processing.
- **Preprocessing**: Involves cleaning, normalizing, and transforming the ingested data to make it suitable for retrieval and generation tasks. This may include tokenization, removing stop words, and creating embeddings for efficient retrieval.
- **Embedding Model**: A model used to convert textual data into dense vector representations (embeddings) that capture semantic meaning, enabling efficient similarity search and retrieval.

#### Query Processing and Output Generation Phase

- **Query Processing**: Involves interpreting and transforming the user's input query into a format suitable for retrieval. This may include tokenization, embedding generation, and similarity search to find relevant documents or information.
- **Output Generation**: The generative model uses the retrieved information along with the original query to produce a coherent and contextually relevant response. This phase ensures that the final output is accurate and informative based on the augmented input.

### Data Ingestion and Parsing Techniques

#### Project Structure and Environment Set up with UV package

**Required Software and Packages**:

- VS Code (or any preferred code editor)
- Python 3.8 or higher
- UV package for environment management (https://github.com/astral-sh/uv)
- Initialize a new UV environment using the command:
  ```bash
  uv init
  ```
- Create the virtual environment (creates a `.venv` folder):
  ```bash
  uv venv
  ```
- Activate the virtual environment:
  ```powershell
  # Windows PowerShell
  .venv\Scripts\Activate.ps1
  ```
  ```bash
  # macOS / Linux
  source .venv/bin/activate
  ```
  > **Windows note:** If PowerShell reports _"running scripts is disabled on this system"_, allow scripts for the current terminal session only, then activate again:
  >
  > ```powershell
  > Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
  > ```
  >
  > Alternatively, skip activation and run commands through uv (for example, `uv run python main.py`), or use `.venv\Scripts\activate.bat` from Command Prompt.
- Deactivate the virtual environment when done:
  ```bash
  deactivate
  ```

#### Document Structure in LangChain

- **Document**: The fundamental unit in LangChain representing a piece of text along with its associated metadata.
- **Page Content**: The main textual content of the document.
- **Metadata**: A dictionary containing additional information about the document, such as source, author, date, keywords, and category.
- **Example**:

  ```python
  from langchain_core.documents import Document

  doc = Document(
      page_content="This is a simple document.",
      metadata={
          "source": "example.txt",
          "author": "John Doe",
          "date": "2024-06-05",
          "keywords": ["example", "document"],
          "category": "example"
      }
  )
  print(f"Content:{doc.page_content}")
  print(f"Metadata:{doc.metadata}")

  print(type(doc)) # <class 'langchain_core.documents.Document'>
  ```

  #### Ingesting and Parsing text Data using Document Loaders
