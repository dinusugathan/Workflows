# Automated Gmail Content Extraction

**Workflow Diagram**
```mermaid
flowchart TD
    GmailAPI[Gmail Trigger - New Email Received] --> Filter[Filter by Labels/Keywords]
    Filter --> Extractor[Extract Content/Attachments]
    Extractor --> Storage[Database/Sheets]
```

**Nodes & Functions:**
- **Gmail Trigger**: Triggers workflow when new emails arrive.
- **Filter**: Applies filters for subject, sender, or keywords.
- **Extract Content/Attachments**: Extracts email body and attachments.
- **Storage**: Saves the extracted data into database or Google Sheets.
