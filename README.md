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
