# GST Invoices Summary Extraction

**Workflow Diagram**
```mermaid
flowchart TD
    Source[Invoice PDFs/Emails] --> Extractor[OCR/Data Extractor]
    Extractor --> Parser[Parse GST Fields]
    Parser --> Validator[Check for Errors]
    Validator --> Summarizer[Create Monthly Summary]
    Summarizer --> Report[Excel/Database]
```

**Nodes & Functions:**
- **Invoice Source**: Upload invoices via email or webhook.
- **OCR/Data Extractor**: Extracts text from invoices.
- **Parse GST Fields**: Identifies invoice number, GSTIN, amount, tax.
- **Check for Errors**: Validates against GST compliance rules.
- **Create Monthly Summary**: Aggregates values.
- **Excel/Database**: Stores in spreadsheet or database.
