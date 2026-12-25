# RAG for Policy-Grounded Replies

## Project Description
This project integrates Retrieval-Augmented Generation (RAG) into the TicketPilot support ticket triage agent. A small policy knowledge base is created containing refund, shipping, and escalation information. The application retrieves relevant policy documents using embeddings and cosine similarity before generating responses.

## Objectives
- Create a policy knowledge base.
- Divide documents into smaller text chunks.
- Generate and cache embeddings.
- Implement cosine similarity search.
- Retrieve relevant policy information.
- Integrate retrieval with the AI agent.
- Generate source-grounded responses.

## Technologies Used
- Python
- LLM API
- Embedding Model
- JSON
- Cosine Similarity
- Text File Handling

## Features
- Policy document storage.
- Text chunking.
- Embedding generation.
- Embedding cache using JSON.
- Similarity-based retrieval.
- Top-three relevant chunk retrieval.
- Integration with existing agent tools.
- Policy source references.
- Handling of unavailable policy information.

## Installation
Install the required packages:

```bash
pip install python-dotenv google-genai
```

Install the selected embedding provider's SDK if it is separate from the LLM SDK.

## API Configuration
Create a `.env` file:

```text
GEMINI_API_KEY=your_api_key
```

## Execution
Run the application:

```bash
python main.py
```

## Project Files
The project uses policy text documents and a JSON cache for storing processed embeddings.

## Expected Result
The agent retrieves relevant policy information and uses it to prepare responses supported by the available knowledge base.

## Limitations
- Retrieval quality depends on document quality and embedding selection.
- Responses are limited to the available policy documents.
- Missing policy information must be escalated or reported as unavailable.

## Author
M. Ayshwarya
