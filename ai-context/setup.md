# Tooling Setup List

As of 2026, the "industry standard" for a solo developer is to use **VS Code** with a heavy emphasis on **Containerization** and **AI Assistance**.

## 1. Core Software (The "Foundation")

Before you write code, install these essentials:

* **Python (3.12+):** The engine for your Django backend and scrapers.
* **Node.js (v20+):** Required to run and build your React frontend.
* **Docker Desktop:** This is crucial. It allows you to run your Database (PostgreSQL) and Task Runner (Redis) in "containers" without cluttering your actual computer.
* **Postman or Thunder Client:** Tools to test your API endpoints before you connect them to the React frontend.

---

## 2. VS Code Extensions (The "Power-Ups")

Your editor should be doing 30% of the work for you. Install these specific extensions:

### For Development & Clean Code

* **ESLint & Prettier:** The "Essential Duo." They automatically fix your formatting (tabs, semicolons) every time you save.
* **Python (by Microsoft):** Provides IntelliSense (auto-complete) and debugging for Django.
* **Tailwind CSS IntelliSense:** Since you’ll likely use Tailwind for styling, this gives you auto-complete for CSS classes.
* **Error Lens:** Instead of looking at a "Problems" tab, this highlights errors directly on the line of code where they happen.

### For AI Assistance (The "Co-Pilot")

* **GitHub Copilot or Cursor:** In 2026, coding without an AI pair-programmer is like flying a jet without autopilot. They excel at writing the "boilerplate" for your Scrapers and Django models.
* **Console Ninja:** This shows your `console.log` or `print` outputs directly inside your code editor next to the line that triggered them.

---

## 3. The "Secret Sauce": Backend Tooling

For a news app like yours, the standard Django setup isn't enough. You need:

| Tool | Purpose | Why? |
| :--- | :--- | :--- |
| **Virtualenv / Poetry** | Python isolation | Keeps your project dependencies from breaking your computer's system Python. |
| **BeautifulSoup4 / Playwright** | Scraping | `BeautifulSoup` for simple sites; `Playwright` for sites that require "scrolling" or JS to load. |
| **Django REST Framework** | API | Converts your engine news into a format (JSON) that React understands. |
| **python-dotenv** | Security | Keeps your **OpenAI API Key** and **Database Passwords** out of your code files. |

---

## 4. Architectural Setup Tip: The `.env` File

Experienced architects never hard-code secrets. In your root folder, create a `.env` file immediately. It will look like this:

```bash
# DO NOT COMMIT THIS TO GITHUB
OPENAI_API_KEY=sk-your-secret-key-here
DATABASE_URL=postgres://user:password@localhost:5432/aeroengine
TELEGRAM_BOT_TOKEN=123456:ABC-DEF
```
