# Business Failure Analysis (BFA) RAG Agent

An AI-powered business analysis system that uses Retrieval-Augmented Generation (RAG) to analyze company reports, identify business performance issues, and answer questions using information retrieved from uploaded documents.

## Overview

The Business Failure Analysis (BFA) RAG Agent helps users understand business performance by analyzing company reports and extracting relevant information.

Users can upload business reports and ask natural-language questions about revenue decline, customer retention, operational costs, delivery performance, customer complaints, and other business metrics.

The system retrieves relevant information from the selected company's documents and uses a Large Language Model (LLM) to generate evidence-based responses.

## Key Features

- **Document Upload:** Upload business reports in PDF, DOCX, and TXT formats.
- **RAG-Based Question Answering:** Retrieve relevant information from uploaded documents to answer user questions.
- **Multi-Company Support:** Maintain separate document records for different companies using company-specific metadata.
- **Business Performance Analysis:** Analyze revenue trends, order volume, customer retention, operational costs, and customer complaints.
- **Natural Language Queries:** Ask business-related questions without predefined query formats.
- **Context-Aware Responses:** Generate answers using retrieved document information.
- **Session Isolation:** Use browser-generated session identifiers and company-specific chat contexts to reduce conversation overlap.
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
3. **Document Processing:** Extracted content is divided into smaller chunks and converted into vector embeddings.
4. **Vector Storage:** Document embeddings and company-specific metadata are stored in Qdrant.
5. **User Query:** The user submits a business-related question through the chat interface.
6. **Information Retrieval:** The workflow retrieves relevant document chunks using semantic search and company-specific metadata filters.
7. **AI Response:** Gemini uses the retrieved information to generate a relevant response.
8. **Response Display:** The generated answer is returned to the frontend.

## Example Use Case

**Company:** ACME Ltd.

**Reporting Period:** Q1 2026

**Example Question:**

> Why did ACME Ltd.'s revenue decline by 16% in Q1 2026? Analyze the key factors behind the decline using revenue, customer retention, delivery performance, and customer complaints. Include supporting figures.

The agent retrieves relevant information from ACME Ltd.'s uploaded report and uses the available figures to explain the factors contributing to the decline.

## Project Structure
```
Business-Failure-Analysis-RAG-Agent/
│
├── Frontend/
│   └── BusinessFailureAnalysis-web-interface.html
│
├── Workflow/
│   └── BusinessFailureAnalysisWorkflow.json
│
├── SampleData/
│   ├── ACME-Ltd_Q1_2026_Demo_Report.txt
│   └── Nova_Retail_Q1_2026_Demo_Report.pdf
│
├── Screenshot/
│   ├── AgentReply&Working.png
│   ├── ChatWorkflow.png
│   ├── Qdrant.png
│   ├── UploadWorkflow.png
│   └── WebInterface.png
│
├── .gitignore
└── README.md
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

```powershell
docker run -d --name qdrant -p 6333:6333 -p 6334:6334 -v qdrant_data:/qdrant/storage --restart unless-stopped qdrant/qdrant
```

Qdrant dashboard:

```text
http://localhost:6333/dashboard
```

### 2. Start n8n

Run n8n locally using Docker:

```powershell
docker run -d --name n8n -p 5678:5678 -v n8n_data:/home/node/.n8n --restart unless-stopped docker.n8n.io/n8nio/n8n
```

Open n8n:

```text
http://localhost:5678
```

### 3. Configure the Workflow

1. Import `Workflow/BusinessFailureAnalysisWorkflow.json` into n8n.
2. Configure the required Google Gemini, Qdrant, and PDF.co credentials.
3. Verify the Qdrant connection and collection configuration.
4. Ensure the required Qdrant collection is available.
5. Activate the workflow.
6. Configure the frontend webhook URLs to match the webhook paths in the imported workflow.

### 4. Run the Frontend

Open the following file in a web browser:

```text
Frontend/BusinessFailureAnalysis-web-interface.html
```

Make sure the n8n workflow is active and the frontend webhook URLs are configured correctly.

Upload a company report, select the corresponding company, and start asking business-related questions.

## Data Isolation

The system uses company-specific metadata to filter document retrieval.

This helps ensure that queries for one company retrieve information from that company's uploaded records rather than another company's documents.

Browser-generated session identifiers are also used to separate chat contexts.

**Note:** This is a demonstration implementation. Company IDs and browser session identifiers are not a substitute for authenticated user identity and production-grade access control.

## Screenshots

The `Screenshot/` folder contains screenshots demonstrating:

- Frontend interface
- n8n upload workflow
- n8n chat workflow
- Qdrant collection
- Successful business analysis response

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
- API keys and credentials must be configured locally and should never be committed to GitHub.
- Responses depend on the information available in the uploaded documents.
- The exported workflow does not include working credential connections; configure your own credentials after importing it.
