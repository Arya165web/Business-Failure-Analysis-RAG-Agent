# Business Failure Analysis (BFA) RAG Agent

An AI-powered business analysis system that uses Retrieval-Augmented Generation (RAG) to analyze company reports, identify business performance issues, and answer questions using information retrieved from uploaded documents.

## Overview

The Business Failure Analysis (BFA) RAG Agent helps users understand business performance by analyzing company reports and extracting relevant information from them.

Users can upload business reports and ask natural-language questions about revenue decline, customer retention, operational costs, delivery performance, customer complaints, and other business metrics.

The system retrieves relevant information from the selected company's documents and uses a Large Language Model (LLM) to generate evidence-based responses.

## Key Features

- **Document Upload:** Upload business reports in PDF, DOCX, and TXT formats.
- **RAG-Based Question Answering:** Retrieve relevant information from uploaded documents to answer user questions.
- **Multi-Company Support:** Maintain separate document records for different companies using company-specific metadata.
- **Business Performance Analysis:** Analyze revenue trends, order volume, customer retention, operational costs, and customer complaints.
- **Natural Language Queries:** Ask business-related questions without needing predefined query formats.
- **Context-Aware Responses:** Generate answers using retrieved document information.
- **Session Isolation:** Separate browser sessions and company-specific chat contexts to reduce conversation overlap.
- **Missing Data Handling:** Return clear messages when relevant company records or supporting evidence are unavailable.

## Technology Stack

| Technology            | Purpose                                                  |
| --------------------- | -------------------------------------------------------- |
| n8n                   | Workflow automation and orchestration                    |
| Qdrant                | Vector database for document embeddings and retrieval    |
| Google Gemini         | LLM-based question understanding and response generation |
| RAG                   | Retrieval-Augmented Generation                           |
| HTML, CSS, JavaScript | Frontend interface                                       |
| Docker                | Local deployment of services                             |
| PDF.co                | PDF text extraction                                      |

## System Architecture

1. **Document Upload:** The user selects a company and uploads a business report.
2. **Text Extraction:** The workflow extracts text from the uploaded document.
3. **Document Processing:** The extracted content is divided into smaller chunks and converted into vector embeddings.
4. **Vector Storage:** Document embeddings and metadata are stored in Qdrant.
5. **User Query:** The user submits a business-related question through the chat interface.
6. **Information Retrieval:** The workflow retrieves relevant document chunks using semantic search and company-specific metadata filters.
7. **AI Response:** Gemini uses the retrieved information to generate a relevant, evidence-based answer.
8. **Response Display:** The answer is returned to the frontend.

## Example Use Case

**Company:** ACME Ltd.

**Reporting Period:** Q1 2026

**Example Question:**

> Why did ACME Ltd.'s revenue decline by 16% in Q1 2026? Analyze the key factors behind the decline using revenue, customer retention, delivery performance, and customer complaints. Include supporting figures.

The agent retrieves relevant information from ACME Ltd.'s uploaded report and uses the available figures to explain the factors contributing to the decline.

## Project Structure

```text
Business-Failure-Analysis-RAG-Agent/
│
├── workflows/
│   └── business-failure-analyzer.json
│
├── frontend/
│   └── index.html
│
├── sample-data/
│   ├── ACME_Ltd_Demo_Q1_2026.txt
│   └── Nova_Retail_Q1_2026.pdf
│
├── screenshots/
│
├── README.md
└── .gitignore
```

## Local Setup

### Prerequisites

- Docker Desktop
- n8n
- Qdrant
- Google Gemini API key
- PDF.co API credentials for PDF processing

### 1. Start Qdrant

Run Qdrant using Docker:

```bash
docker run -d \
  --name qdrant \
  -p 6333:6333 \
  -p 6334:6334 \
  -v qdrant_data:/qdrant/storage \
  qdrant/qdrant
```

Qdrant dashboard:

```text
http://localhost:6333/dashboard
```

### 2. Start n8n

Run n8n locally using Docker:

```bash
docker run -d \
  --name n8n \
  -p 5678:5678 \
  -v n8n_data:/home/node/.n8n \
  --restart unless-stopped \
  docker.n8n.io/n8nio/n8n
```

Open n8n:

```text
http://localhost:5678
```

### 3. Configure the Workflow

1. Import the workflow JSON into n8n.
2. Configure the required Gemini, Qdrant, and PDF.co credentials.
3. Verify the Qdrant connection and collection configuration.
4. Activate the workflow.
5. Configure the frontend webhook URLs to match the imported workflow.

### 4. Run the Frontend

Open `frontend/index.html` in a browser after configuring the webhook URLs.

Upload a company report, select the corresponding company, and start asking questions.

## Data Isolation

The system uses company-specific metadata to filter document retrieval.

This helps ensure that queries for one company retrieve information from that company's uploaded records rather than another company's documents.

Browser-generated session identifiers are also used to separate chat contexts.

**Note:** This is a demonstration implementation. Company IDs and browser session identifiers are not a substitute for authenticated user identity and production-grade access control.

## Screenshots

There are screenshots of the following in screenshot folder :

- Frontend interface
- n8n workflow
- Qdrant collection
- Successful ACME Ltd. analysis response
- Company-specific retrieval test

## Future Improvements

- Interactive charts and graphs generated from retrieved business data.
- More detailed financial and operational analysis.
- Stronger authentication and authorization.
- Secure multi-user access and company-level permissions.
- Improved document processing and retrieval accuracy.
- Deployment to a production environment.

## Important Notes

- This project is currently designed for local demonstration.
- Sample company reports contain fictional business data.
- API keys and credentials should be configured locally and must never be committed to GitHub.
- Responses depend on the information available in the uploaded documents.
