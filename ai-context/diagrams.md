# DIAGRAMS

Below are the **Mermaid.js** versions of your diagrams. Most Markdown viewers (like VS Code, GitHub, and Obsidian) render these into beautiful visual graphs automatically.

---

## 1. System Architecture Diagram

This shows the "Box and Arrow" high-level view of how data flows from the web to your users.

```mermaid
graph LR
    subgraph External_World
        Sources[Aviation News Sites/RSS]
        OpenAI[OpenAI API]
        Telegram[Telegram API]
    end

    subgraph Backend_Django
        Scraper[Web Scraper Service]
        AI_Service[AI Summarizer]
        Django_API[Django REST Framework]
    end

    subgraph Database_Layer
        DB[(PostgreSQL)]
    end

    subgraph Frontend_React
        React_App[React News Feed]
    end

    Sources --> Scraper
    Scraper --> AI_Service
    AI_Service <--> OpenAI
    AI_Service --> DB
    DB <--> Django_API
    Django_API <--> React_App
    Django_API --> Telegram
```

---

## 2. Entity Relationship Diagram (ERD)

This is the map of your database tables and how they relate to one another.

```mermaid
erDiagram
    MANUFACTURER ||--o{ ENGINE_MODEL : makes
    ENGINE_MODEL ||--o{ ARTICLE_ENGINES : tagged_in
    ARTICLE ||--o{ ARTICLE_ENGINES : contains
    SOURCE ||--o{ ARTICLE : provides

    MANUFACTURER {
        int id PK
        string name
        string website
    }

    ENGINE_MODEL {
        int id PK
        string name
        int manufacturer_id FK
    }

    SOURCE {
        int id PK
        string site_name
        string base_url
    }

    ARTICLE {
        int id PK
        string title
        text content_raw
        text summary_ai
        string url
        datetime published_at
        int source_id FK
    }

    ARTICLE_ENGINES {
        int article_id FK
        int engine_id FK
    }
```

---

## 3. Sequence Diagram (The Data Pipeline)

This visualizes the chronological order of events when a new article is found.

```mermaid
sequenceDiagram
    participant Worker as Celery/Scraper
    participant AI as OpenAI API
    participant DB as PostgreSQL
    participant TG as Telegram Bot

    Note over Worker: Triggered every hour
    Worker->>Worker: Scrape Aero News
    Worker->>AI: Send raw text for summary
    AI-->>Worker: Return 3-sentence summary & tags
    Worker->>DB: Save summarized article
    Worker->>TG: Push alert for high-priority news
    Note right of TG: User receives mobile notification
```

---

## 4. User Flow Diagram

This maps the path a professional takes when visiting your app.

```mermaid
graph TD
    Start((User Arrives)) --> Landing[Landing Page: Feed]
    Landing --> Filter{Filter by Engine?}
    
    Filter -- Yes --> Selection[Select GEnx / Trent XWB]
    Selection --> Update[React Updates Feed]
    Update --> Read[Read AI Summary]
    
    Filter -- No --> Read
    
    Read --> Details{Want full story?}
    Details -- Yes --> External[Link to Original Source]
    Details -- No --> Subscribe[Prompt: Join Telegram]
    
    Subscribe --> End((End Session))
```

---

### How to use these in your project

1. Create a folder: `/docs/spec/`.
2. Create a file named `DIAGRAMS.md`.
3. Paste the code blocks above into it.
4. In **VS Code**, press `Ctrl+Shift+V` (or `Cmd+Shift+V` on Mac) to see them render visually!
