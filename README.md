# DocuFlow

DocuFlow is a Python project for extracting and organizing information from business documents, starting with invoices.

> **Development status:** DocuFlow is under active development. The repository includes sample invoices, dependency declarations, and pipeline scaffolding. The end-to-end processing workflow is not yet implemented.

## Overview

Invoices and other business documents often hold information that is difficult to reuse without manual transcription. DocuFlow aims to turn document contents into structured, validated data that can be exported for further use.

The initial goal is to process a digital PDF invoice from text extraction through AI-based field extraction and validation to an Excel export.

## Goals

- Build the PDF invoice workflow in small, testable stages.
- Validate extracted information before it is exported.
- Expand to other document formats after the initial workflow is in place.
- Keep credentials and sensitive document data out of source control.

## Planned Capabilities

The first development target is the PDF invoice path shown in the architecture below. Later extensions may add image and scanned-PDF OCR, Excel and CSV inputs, DOCX documents, and batch processing.

Future spreadsheet operations—such as removing duplicates, cleaning inconsistent values, combining spreadsheets, standardizing dates and names, and identifying missing values—are separate from the initial invoice workflow.

## Architecture

This is the **planned system architecture**. The first milestone is highlighted; the other input formats and output types are planned extensions.

```mermaid
flowchart LR
    INPUT[Document input] --> HANDLER[Input handling<br/>input_handler.py]

    subgraph FIRST["Initial milestone: PDF invoice to Excel"]
        direction LR
        PDF[PDF invoice] --> PDFREADER[PDF reader<br/>flow/readers/pdf_reader.py]
        PDFREADER --> TEXT[Extracted text]
        TEXT --> AI[AI invoice extraction<br/>flow/processors/extractor.py]
        AI --> DATA[Structured JSON]
        DATA --> VALIDATE[Data validation<br/>flow/validators/invoice_validator.py]
        VALIDATE --> VALIDATED[Validated data]
        VALIDATED --> GENERATE[Output generation]
        GENERATE --> EXCEL[Excel export<br/>flow/exporters/excel_exporter.py]
        EXCEL --> XLSX[Excel spreadsheet]
    end

    HANDLER --> PDF

    subgraph EXTENSIONS["Planned extensions"]
        direction TB
        IMAGE[Image files] --> IMAGEPROC[Image processing and OCR<br/>flow/readers/image_reader.py]
        SCAN[Scanned PDF] --> SCANPROC[OCR processing]
        XLSIN[Excel files] --> XLSREADER[Excel reader<br/>flow/readers/excel_reader.py]
        CSVIN[CSV files] --> CSVREADER[CSV reader<br/>flow/readers/csv_reader.py]
        DOCX[DOCX files] --> DOCXREADER[DOCX reader]
        CSVOUT[CSV output<br/>flow/exporters/csv_exporter.py]
        JSONOUT[JSON output<br/>flow/exporters/json_exporter.py]
    end

    HANDLER --> IMAGE
    HANDLER --> SCAN
    HANDLER --> XLSIN
    HANDLER --> CSVIN
    HANDLER --> DOCX
    IMAGEPROC --> AI
    SCANPROC --> AI
    XLSREADER --> AI
    CSVREADER --> AI
    DOCXREADER --> AI
    GENERATE --> CSVOUT
    GENERATE --> JSONOUT

    classDef first fill:#e8f5e9,stroke:#2e7d32,color:#1b1b1b
    classDef future fill:#f4f4f5,stroke:#6b7280,stroke-dasharray:5 5,color:#1b1b1b
    class PDF,PDFREADER,TEXT,AI,DATA,VALIDATE,VALIDATED,GENERATE,EXCEL,XLSX first
    class IMAGE,IMAGEPROC,SCAN,SCANPROC,XLSIN,XLSREADER,CSVIN,CSVREADER,DOCX,DOCXREADER,CSVOUT,JSONOUT future
```

## Technology

The dependencies currently listed in `requirements.txt` are:

- `pdfplumber` — planned PDF text extraction.
- `openai` — the SDK is imported by `main.py`; API processing is not implemented.
- `openpyxl` — planned Excel handling.
- `python-dotenv` — declared for environment configuration; configuration loading is not implemented.

Package versions are not pinned, and the repository does not specify a minimum Python version.

## Project Structure

```text
DocuFlow/
├── flow/
│   ├── exporters/
│   │   ├── csv_exporter.py
│   │   ├── excel_exporter.py
│   │   └── json_exporter.py
│   ├── processors/
│   │   ├── extractor.py
│   │   └── normalizer.py
│   ├── readers/
│   │   ├── csv_reader.py
│   │   ├── excel_reader.py
│   │   ├── image_reader.py
│   │   └── pdf_reader.py
│   └── validators/
│       └── invoice_validator.py
├── invoices/                # Sample PDF and image invoices
├── .env.example
├── .gitignore
├── config.py
├── input_handler.py
├── main.py
├── README.md
└── requirements.txt
```

## Installation and Setup

Use Python 3.12 (recommanded). 

Clone the repository:

```powershell
git clone https://github.com/Hiroto-X/Docuflow
```

In Windows PowerShell, create and activate a virtual environment, then install the dependencies:

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

## Configuration

Configuration and API setup are not implemented yet. `config.py` and `.env.example` do not currently define any environment variables, and `main.py` does not make API requests.

The repository's `.gitignore` excludes `.env` files. Keep API keys and other secrets in a local ignored file or a secure secret manager; do not commit them. When configuration is added, document variable names with placeholders in `.env.example`, never with real credentials.

## How to Run

The current entry point can be invoked from the activated environment:

```powershell
python main.py
```

At this stage, it only imports the OpenAI SDK; it does not process documents or generate output.

## Development Roadmap

Development will follow this order. The first four priorities establish the initial PDF-invoice workflow; later features follow after that foundation is in place.

| Priority | Feature |
|---|---|
| 1 | Digital PDF reading |
| 2 | AI-based structured extraction |
| 3 | Data validation |
| 4 | Excel output |
| 5 | Image processing |
| 6 | Scanned PDF / OCR |
| 7 | Existing Excel and CSV processing |
| 8 | Multiple document types and batch processing |

## Current Status and Limitations

The reader, processor, validator, and exporter files are scaffolding for the roadmap; the processing pipeline is not yet available end to end. `main.py` currently only imports the OpenAI SDK. No automated test suite or processing command is currently provided.

## Privacy and Security

- Keep credentials and sensitive documents out of commits.
- Before sending invoice data to an external AI or OCR service, review that provider's data-handling and retention terms.
- Avoid logging full document contents or credentials when logging is introduced.

## License

The repository does not currently include a `LICENSE` file, so no license is specified.
