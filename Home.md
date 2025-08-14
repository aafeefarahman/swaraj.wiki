                              
                                                                  Welcome to the Swaraj Wiki
                                             Bridging Bharat with Bharosa: Making Government Information Truly Accessible."

Abstract
"Swaraj" is an AI-powered "Stream lit" web application crafted to break the language barrier between Indian citizens and official government information.
By translating formal English text from government portals into regional languages like **Hindi, Urdu, and Telugu**, Swaraj ensures that every citizen can access and understand critical public information—no matter their linguistic background.

---
🎯 Purpose
Government portals hold vast amounts of valuable information—schemes, policies, and public notices—but for millions of Indians, the challenge lies in **language accessibility**.
Swaraj was built with one clear mission: **to make governance truly inclusive.**

It achieves this by:
🌐 Translating English government content into native Indian languages.
📖 Simplifying complex official text so it’s understandable to the general public.
🤝 Promoting digital inclusivity and empowering citizens across all linguistic and educational backgrounds.

---

✨ Key Features
🗂️ Scraping Engine – Gathers structured data directly from official Indian government websites.
🌐 Translation Module – Accurately converts scraped English text into **Hindi**, **Urdu**, and **Telugu**.
🗣️ Text-to-Speech (TTS) – Reads out translations aloud, enabling accessibility for those with limited reading ability.
💾 Corpus Creation– Builds a rich regional language dataset for future AI model fine-tuning and linguistic research.
⚡ Rapid Testing & Deployment*– Developed in Streamlit for quick prototyping, easy UI updates, and seamless deployment.

👥 Team Roles
1. Sai Mohan & Uday – *Web Scraping Engineers*
2. Shyam Cheni – *Frontend Developer, TTS/STT Integration, Coordinator*
3. Bindu & Deepthi– *Corpus & Dataset Managers*
4. Afeefa – *Documentation & DevOps Engineer*

🚀 Sprint 1 — Foundation & Pipeline Setup
The first sprint was about **more than writing code** — it was about setting the tone for how the Swarajya team works, communicates, and dreams together.
Every commit, every meeting, and every test was a step toward our vision: **making government information truly accessible, no matter the language barrier**.

Day 1 — Setting the Stage
The project began with both excitement and clarity. We weren’t starting with just an idea — we were starting with a *plan*.
* **Frontend:** Finalized the basic Streamlit UI skeleton — text boxes, dropdown menus, and buttons that would one day connect to our data pipeline.
* **Structure:** Created the folder layout so everyone knew *where* things lived (`/data`, `/docs`, `/app.py`, etc.).
* **Translation & Speech Tech:** Began exploring **TTS** and **STT** APIs, thinking ahead to how users might *listen* to translations as easily as they read them.
* **Data Management:** Designed the CSV schema for storing translation pairs (`src_lang`, `tgt_lang`, `source_text`, `translated_text`).
* **Scraping:** Built the first `scraper.py` that could fetch clean paragraph text from government portals and handle broken URLs gracefully.
* **Documentation:** Wrote the first `README.md` — not just a technical file, but a **welcome mat** for contributors, explaining the vision, team roles, and tech stack.

By the end of the day, Swaraj had a skeleton — not flashy, but strong enough to grow muscles in the weeks ahead.

Day 2 — Turning Pieces into a System
If Day 1 was about *parts*, Day 2 was about *connections*.
* **Frontend:** Added input fields for URL and language selection, plus a “Translate” button (still a placeholder for now).
* **Scraping:** Learned to pull clean content from `india.gov.in` and store it in plain text files for reference.
* **Dataset Management:** Stored sample translation pairs in `data/corpus.csv` and identified 2–3 government websites as test cases.
* **Docs & DevOps:** Updated `README.md` with vision, roles, and a clean tech stack table. Created `docs/setup.md` so newcomers could get up and running without friction.
* **Meetings:** The day closed with a sprint sync on Google Meet — cameras on, voices aligned, and blockers resolved.

The project was starting to look less like scattered notes and more like a **single, breathing app**.

---
## **Day 3 — Refining and Structuring Data**
By now, we had working code — but working code isn’t enough unless it’s *clean and predictable*.
Scraping Engineers:** Refactored the scraping logic to remove ads, footers, and non-essential text, outputting neat JSON objects:
 ```json
  {
    "url": "...",
    "title": "Page Title",
    "content": "Clean paragraph content here"
  }
  ```
* **Dataset Managers:** Verified scraped outputs manually, added Telugu and Hindi translations for at least 10 entries, and created `dataset_v1.csv` with `title | english | telugu | hindi` columns.
* **Docs & DevOps:** Documented the entire data pipeline in `docs/data_flow.md` — from URL input to scraping, processing, translation, and display.
That evening, a new role emerged: **Afeefa** stepped up to host the meeting when the project lead was unwell — proving that leadership is a *team trait*, not a title.
---

## **Day 4 — Tightening the Links**
We shifted from building parts to **stitching them into a smooth workflow**.
* **Integration Prep:** Ensured that scraped text could flow directly into the translation module without manual copy-paste.
* **Frontend Polish:** Tested the Streamlit UI with mock data to confirm elements displayed correctly.
* **Scraping Stability:** Added timeout handling and empty-content detection so the pipeline wouldn’t break on bad pages.
* **Continuous Feedback:** Daily sprint meetings at 7:30 pm kept progress steady and blockers small.
The system was no longer a set of experiments — it was a **pipeline waiting to be activated**.

---
Day 5 — Syncing the Systems**
**Date:** 8 Aug 2025
This was the day the puzzle pieces clicked together.
* **Frontend:** Connected the “Translate” button to `scrape_and_clean(url)` so users could paste a government link and instantly see extracted text.
* **Translation & TTS:** Linked the translation module to the frontend and added a “🔊 Listen” button that triggered text-to-speech.
* **Scraping:** Finalized and tested scraping functions on multiple URLs, pushing tested code to the repo.
* **Dataset:** Created `corpus_v1.csv` with real translations in both Telugu and Hindi.
* **Documentation:** Updated the `README.md` with purpose, stack, and a project flow diagram. Logged the day’s progress in `docs/day5.md` and began drafting the deployment guide.
By night’s end, **Sprint 1 delivered**: _a working end-to-end pipeline that could scrape, translate, and speak government content — the first true taste of Swarajya in action_.

---
Sprint 1 Summary
Sprint 1 wasn’t just a technical win — it was proof of our *team culture*. We planned together, built together, adapted together. We kept the vision in sight: an India where no citizen is left out of governance because of a language gap. And now, with a working foundation, the next sprint could aim even higher.


