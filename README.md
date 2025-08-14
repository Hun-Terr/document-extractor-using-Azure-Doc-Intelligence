
This Project is for document intelligence and evaluation platform designed to process, analyze, and evaluate structured and unstructured documents. It supports OCR, data extraction, and custom evaluation logic for various domains, including invoices and medical records.

## Features

- **Document Processing**: Extracts and processes data from PDFs and DOCX files using AI-powered OCR and custom logic.
- **Evaluation Framework**: Includes multiple evaluators (cosine similarity, fuzzy matching, JSON comparison, etc.) for flexible data validation and scoring.
- **Extensible Datasets**: Comes with sample datasets for invoices and medical documents, with schema and prompt templates for easy customization.
- **Frontend App**: Simple interface for uploading, exploring, and chatting with documents.
- **Azure Integration**: Ready for deployment with Azure Functions and Container Apps (see `infra/` and `azure.yaml`).

## Project Structure

- `frontend/` — Streamlit-based app for document upload, chat, and exploration.
- `src/containerapp/` — Main backend logic, API routes, models, and Azure integration.
- `src/ai_ocr/` — OCR chains, models, and Azure AI connectors.
- `src/evaluators/` — Evaluation modules and tests.
- `demo/` — Sample datasets and evaluation schemas.
- `infra/` — Azure deployment scripts and configuration.
- `notebooks/` — Jupyter notebooks for evaluation and analysis.

## Getting Started

1. **Clone the repository**
  ```powershell
  git clone <your-repo-url>
  ```
2. **Install dependencies**
  - Backend: `src/containerapp/requirements.txt`
  - Frontend: `frontend/requirements.txt`
3. **Run the frontend**
  ```powershell
  cd frontend
  streamlit run app.py
  ```
4. **Run the backend (local)**
  ```powershell
  cd src/containerapp
  python main_local.py
  ```
5. **Run tests**
  ```powershell
  cd src/containerapp/evaluators/tests
  pytest
  ```

## Deployment

- Azure Container Apps and Functions supported (see `infra/` and `azure.yaml`).
- Dockerfiles provided for both frontend and backend.

