# Merged Messaging Platform

**Workflow Diagram**
```mermaid
flowchart TD
    WhatsAppAPI[WhatsApp API] --> Router[Message Router]
    TelegramAPI[Telegram API] --> Router
    FacebookAPI[Facebook API] --> Router
    InstagramAPI[Instagram API] --> Router
    Router --> UnifiedDB[Unified Message Store]
    UnifiedDB --> UI[Single Dashboard UI]
    UI --> Reply[Compose/Auto-Reply]
    Reply --> Router --> Platforms[All Platforms]
```

**Nodes & Functions:**
- **WhatsApp API / Telegram API / Facebook API / Instagram API**: Fetch incoming messages from platforms.
- **Message Router**: Standardizes and routes messages into a unified format.
- **Unified Message Store**: Central database for all messages.
- **Single Dashboard UI**: Displays all messages in one interface.
- **Compose/Auto-Reply**: Allows manual replies or AI-generated auto-replies.
- **Router → Platforms**: Sends replies back to the correct platform.
