                              
                                                                  Welcome to the Swaraj Wiki
                                             Bridging Bharat with Bharosa: Making Government Information Truly Accessible."

---

Abstract
Swaraj is an AI-powered Stream lit web application designed to make official government content more accessible to Indian citizens in their native languages. It bridges the language divide by translating formal English text from government portals into regional languages such as Hindi, Urdu, and Telugu.

🎯Purpose
Despite government content being publicly available, language remains a major barrier for millions of Indian citizens. Swaraj addresses this by:
* Translating English government content into **regional Indian languages**.
* Making crucial schemes, policies, and public notices **understandable to the masses**.
* Promoting **digital inclusivity** and **governance access** across linguistic backgrounds.

## Key Features
* 🗂️ **Scraping Engine**: Collects structured content from official Indian government websites.
* 🌐 **Translation Module**: Converts scraped content into Hindi, Urdu, and Telugu.
* 🗣️ **Text-to-Speech (TTS)**: Reads out translated content using built-in TTS functionality.
* 💾 **Corpus Creation**: Builds a regional language dataset for future fine-tuning and research.
* 🧪 **Rapid Testing**: Built with **Stream lit** for fast prototyping and easy deployment.

## 👥 Team Roles
1. **Sai Mohan & Uday** – *Web Scraping Engineers*
2. **Shyam Cheni** – *Frontend Developer, TTS/STT Integration, Coordinator*
3. **Bindu & Deepthi** – *Corpus & Dataset Managers*
4. **Afeefa** – *Documentation & DevOps Engineer*


# 📅 Swaraj – Daily Progress Log
## 🎯 Day 1: Initial Setup & Base Tasks
**👨‍🎤 Frontend Developer – Shyam Cheni**
* ✅ Finalized basic UI layout in Stream lit (textbox, dropdowns, buttons)
* ✅ Set up initial folder structure
* ✅ Added dummy URL input and translate button
* ✅ Assisted other members with setup blockers

**🗣️ TTS / STT & Translation – Shyam Cheni**
* ✅ Explored various open-source APIs for TTS and STT functionality

**📦 Corpus & Dataset – Bindu / Deepthi**
* ✅ Created `/data/` folder
* ✅ Designed `.csv` structure: `src_lang`, `tgt_lang`, `source_text`, `translated_text`
* ✅ Learned how to append translation entries from frontend

**🧠 Web Scraping – Sai Mohan & Uday**
* ✅ Developed initial `scraper.py` script that accepts government URLs
* ✅ Tested scraper on 2–3 real `gov.in` pages
* ✅ Handled invalid URL inputs gracefully

**📝 Documentation & DevOps – Afeefa**
* ✅ Wrote the initial `README.md` (Project intro, team roles)
* ✅ Listed tech stack
* ✅ Created this GitLab Wiki page for daily progress
* ✅ Tried running project locally and logged any setup issues

---

## 📅 Day 2: Core Feature Development
**🎯 Coordinator + Frontend – Shyam Cheni**
* ✅ Pushed base code to GitHub
* ⬜ Designed Streamlit UI:
         * Input field for URL
         * Language selection dropdowns
         * “Translate” button (UI only)
* ⬜ Integrated dummy TTS output using `pyttsx3`
* ⬜ Reviewed and supported each team member’s local setup

**🧠 Scraping – Sai Mohan & Uday**
* ✅ Learned to scrape basic government web pages
* ✅ Implemented scraping using `requests` + `BeautifulSoup`
* ✅ Saved sample output to `scraped_data/sample1.txt`

**📖 Corpus & Dataset – Bindu / Deepthi**
* ✅ Created hardcoded translation pairs in `data/corpus.csv`
* ✅ Used JSON-like format: `{ "en": "Hello", "te": "హలో" }`
* ✅ Picked 2–3 government websites for sample input

**📑 Docs & DevOps – Afeefa**
* ✅ Updated `README.md`:
  * Project Title
  * Vision & Description
  * Team Roles
  * Tech Stack table
* ⬜ Created `docs/setup.md`:
      * VS Code, Python 3.11+, UV setup instructions
       * Screenshot examples (to be added)
* ⬜ Verified folder structure:
/swaraj  
-> app.py  
-> translator.py  
-> tts.py  
-> data/  
  => corpus.csv  
-> docs/  
  => setup.md  
->README.md

## 📅 Day 3: Data Pipeline & Refinement
**🧑‍💻 Web Scraping – Sai Mohan & Uday**
* ✅ Refactored `scraper.py`
* ✅ Removed unwanted tags (ads, footers, headers)
* ✅ Extracted only meaningful content (paragraphs, headings)
* ✅ Saved final output in JSON format:
json
{
  "url": "https://...",
  "title": "Page Title",
  "content": "Clean paragraph content here"
}

📊 Corpus & Dataset – Bindu / Deepthi**
 ✅ Verified scraped JSON quality manually
 ✅ Created translations (Telugu & Hindi) for 10 entries
 ✅ Created `dataset_v1.csv` in `/data` folder with columns:
  `title | English | Telugu | Hindi`

📝 Documentation & DevOps – Afeefa**
 ✅ Documented the data pipeline:
  * Where scraping outputs are stored
  * Where translations are stored
 ✅ Created markdown file: `docs/data_flow.md`
 ✅ Tested local deployment on a secondary laptop (Streamlit + Python env)

