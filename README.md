# Invoice Processing Architecture

```mermaid
flowchart TD
    A[PDF Invoice] --> B[pdf_reader.py]
    B --> C[Extracted Text]
    C --> D[extractor.py]
    D --> E[Structured JSON]
    E --> F[validator.py]
    F --> G[Validated Data]
    G --> H[excel_exporter.py]
    H --> I[Excel Spreadsheet]
```

## Project Files

| File | Responsibility |
|---|---|
| `main.py` | Controls the entire workflow |
| `pdf_reader.py` | Reads text from PDF files |
| `extractor.py` | Sends extracted text to the AI model |
| `validator.py` | Checks whether extracted data is valid |
| `excel_exporter.py` | Converts validated data into Excel |
| `config.py` | Loads configuration and environment variables |
| `tests/` | Contains tests for individual components |
| `.env` | Stores API keys and secrets |
| `.env.example` | Shows which environment variables are required |
| `requirements.txt` | Lists Python dependencies |
| `README.md` | Explains the project and how to run it |
