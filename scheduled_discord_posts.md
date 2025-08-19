# Scheduled Discord Posts of Top Headers Today

**Workflow Diagram**
```mermaid
flowchart TD
    Scheduler[Scheduler - Cron job runs daily] --> Fetch[Fetch Top Headers - HTTP Request to API]
    Fetch --> Filter[Filter Today's Headers]
    Filter --> Formatter[Format Message]
    Formatter --> DiscordAPI[Post to Discord Channel]
```

**Nodes & Functions:**
- **Scheduler**: Triggers the workflow every morning at 9 AM.
- **Fetch Top Headers**: Calls API to retrieve top news headers.
- **Filter Today's Headers**: Filters only today's content.
- **Format Message**: Formats the headers into Discord-friendly text.
- **Discord API**: Posts the message into a target Discord channel.
