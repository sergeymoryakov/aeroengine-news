# Project Blueprint: AeroEngine.news (MVP)

## 1. The Core Purpose (The "Why")

To provide a centralized, AI-summarized feed of commercial jet engine news, saving aviation professionals time by filtering out the noise.

## 2. Functional Requirements (The "What")

* **The Crawler (Ingestion):** Automatically scan specified RSS feeds, aviation blogs, and news sites (e.g., FlightGlobal, GE Aerospace, Rolls-Royce newsroom).
* **The Processor (AI Layer):** Extract text, use an LLM (like GPT-4o or Gemini) to create a 3-sentence summary, and categorize by engine type (e.g., LEAP-1B, Trent XWB).
* **The Interface (Distribution):** * **Web Dashboard:** A React-based list of news cards.
  * **Telegram Bot:** Push notifications for "Breaking News."
  * **Email Digest:** A weekly "Top 5 Stories" wrap-up.

## 3. Proposed Technical Stack (The "How")

Since you want to learn specific tools, here is the architecture I recommend:

| Layer | Technology | Why? |
| :--- | :--- | :--- |
| **Frontend** | **React** | Best for building a "News Feed" style UI with real-time updates. |
| **Backend** | **Django** | Handles the "heavy lifting" (Admin panel, Users, Database logic) beautifully. |
| **Database** | **PostgreSQL** | The industry standard for relational data (Engine Types, News Articles). |
| **Task Runner** | **Celery + Redis** | Essential for "Background Tasks" (running the scraper every hour). |
| **AI Integration** | **OpenAI / Anthropic API** | For the automated summarization and tagging. |

---

## 4. Initial User Stories

Professional teams use these to define features. Here are three for your app:

1. **As an Engine Engineer,** I want to see a summarized feed of "GE9X" news so I don't have to read 20-page press releases.
2. **As a Busy Executive,** I want to receive a daily Telegram alert for "AOG" (Aircraft on Ground) related engine news.
3. **As an Admin,** I want a dashboard where I can approve or delete AI-generated summaries before they go live.

---

## 5. The "Data Schema" (The Blueprint's Skeleton)

In your database, you’ll need a table for **Articles**. It will look something like this:

* `id`: Unique identifier.
* `title`: The original headline.
* `original_url`: Link to the source.
* `summary_text`: The AI-generated snippet.
* `engine_category`: (e.g., CFM, Pratt & Whitney).
* `published_date`: When it was found.

---

## 💡 Pro Developer Insight: The "Pipeline"

In a project like this, the "magic" happens in the background. Your app isn't just a website; it’s a **pipeline**:

> **Scrape Data** → **Clean Text** → **Summarize with AI** → **Save to Database** → **Display on React**
