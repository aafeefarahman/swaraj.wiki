                                                          # Welcome to the SWARAJ WIKI!
                                                   Language Shouldn’t Be a Barrier to Governance
Abstract:
Swaraj is an AI-powered Stream lit web application designed to make official government content more accessible to Indian citizens in their native languages. It bridges the language divide by translating formal English content from government portals into regional languages like Hindi, Urdu, and Telugu.

🎯 Purpose:
Despite government content being publicly available, language remains a major barrier. Swaraj addresses this by:
>Translating English text into regional Indian languages.
>Making crucial schemes, policies, and notices comprehensible to the masses.
>Empowering citizens with inclusivity in governance and digital literacy.

✨Key Features:
🗂️Scraping Engine: Collects content from government websites.
🌐 Translation Module: Translates text into Hindi, Urdu, or Telugu.
🗣️ Text-to-Speech (TTS): Converts translated text into audio output.
💾 Corpus Creation: Regional dataset creation for future fine-tuning.
🧪 Easy Testing & Deployment: Stream lit-based frontend for rapid testing.

Team Roles:
1.Sai Mohan & Uday : Scrapping  Engineer 
2.Shyam Cheni: Translation & TTS/STT/ Frontend Developer / Coordinator
3.Depthi & Bindu :  Corpus & Data set manager 
4.Afeefa: Documentation & Devops

Swaraj – Daily Progress Log
📅 Day 1: Initial Setup and Base Work
🎯 Day 1 Task
👨‍🎤 Front end dev 
✅ Finalize basic UI structure in Streamlit (textbox, dropdowns, buttons)
✅ Setup folder structure
✅ Add dummy URL input + translate button (connect later)
✅ Help unblock anyone stuck

 2.Translation & TTS/STT
explore tts, stt apis .

📦 3 Corpus & Dataset Manager 	
✅ Create a folder data/<
✅ Add a .csv file structure like src_lang, tgt_lang, source_text, translated_text
✅ Learn how to append translation data to it from UI.

 4.Web Scraping Engineer 
✅ Build working scraper.py that accepts a gov URL and returns clean paragraph text<b✅ Test on 2-3 real gov.in pages
✅ Handle invalid URLs gracefully


📝 5.Docs & DevOps 
✅ Write initial README.md: project intro + team roles
✅ List tech stack
✅ Create GitLab wiki page  to track daily progress
✅ Try running the project locally and note any setup issues

📅 Day 2 Taskboard

Coordinator + Frontend Developer + TTS/Translation 
1.[x] Push base code to GitHub (already done)
2.[ ] Build basic Stream lit UI:
3.Input field for URL
4.Language selection dropdowns (Source, Target)
5."Translate" button (initially non-functional)
6.[ ] Add dummy TTS (Text-to-Speech) using pyttsx3 or placeholder audio
7.[ ] Review each member's setup individually

---
🧠  Scraping Engineer
1.Learn to scrape basic government web pages (use https://www.india.gov.in)
2.Write script using requests + BeautifulSoup to extract only readable paragraph content
3.Save sample scraped data to scraped_data/sample1.txt---

📖  (Corpus & Dataset Manager) 
1.Create structure to store translation pairs
2.Format: { "en": "Hello", "te": "హలో" }
3.Store at least 3 hardcoded translation examples in data/corpus.csv
4.Pick 2–3 government websites to use as sample inputs


📑  ( Documentation & DevOps) 
1.Update README.md with:
✅ Project title
✅ Vision & Description
✅ Team member roles
✅ Tech stack 
[ ] Create docs/setup.md with:
[ ]Instructions to install
VS Code, Python 3.11+, uv, and packages
[ ] Make sure project folder follows:
/swaraj
-> app.py
->translator.py
-> tts.py
->data/
  => corpus.csv
->docs/
   => setup.md
-> README.md

📅 Day 3 Task board
🧑‍💻 Sai Mohan / Uday – Web Scraping Engineer
Task:
1.Refactor the scraping script:
2.Clean unwanted tags (ads, footers, headers).
3.Extract only readable content (paragraphs, headings).
4,Save final scraped results into JSON format:
{
  "url": "https://...",
  "title": "Page Title",
  "content": "Clean paragraph content here"
}

---
📊Bindu/Deepthi-Corpus & Dataset Manager
Task:
1.Take the JSON files from scraping and manually verify quality.
2.Add new columns for manual translations in Telugu & Hindi for at least 10 entries.
3.Create dataset_v1.csv in the /data folder:
title | English | Telugu | Hindi
---

📝 Afeefa – Documentation & DevOps
Task:
1.Document the data pipeline:
2.Where scraping outputs go.
3.Where translations are stored.
4.Add it to a new markdown file: docs/data_flow.md
5.Also, explore and test how to deploy the current Stream lit app locally on another laptop.





#                                                                    Welcome to the **Swaraj Wiki**

***“Language Shouldn’t Be a Barrier to Governance”***

---

Abstract
Swaraj is an AI-powered Streamlit web application designed to make official government content more accessible to Indian citizens in their native languages. It bridges the language divide by translating formal English text from government portals into regional languages such as Hindi, Urdu, and Telugu.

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
* 🧪 **Rapid Testing**: Built with **Streamlit** for fast prototyping and easy deployment.

## 👥 Team Roles
1. **Sai Mohan & Uday** – *Web Scraping Engineers*
2. **Shyam Cheni** – *Frontend Developer, TTS/STT Integration, Coordinator*
3. **Bindu & Deepthi** – *Corpus & Dataset Managers*
4. **Afeefa** – *Documentation & DevOps Engineer*


# 📅 Swaraj – Daily Progress Log
## 🎯 Day 1: Initial Setup & Base Tasks
**👨‍🎤 Frontend Developer – Shyam Cheni**
* ✅ Finalized basic UI layout in Streamlit (textbox, dropdowns, buttons)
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

