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

🧠 Scraping Engineer
1.Learn to scrape basic government web pages (use https://www.india.gov.in)
2.Write script using requests + BeautifulSoup to extract only readable paragraph content
3.Save sample scraped data to scraped_data/sample1.txt
---
📖  (Corpus & Dataset Manager) 
1.Create structure to store translation pairs
2.Format: { "en": "Hello", "te": "హలో" }
3.Store at least 3 hardcoded translation examples in data/corpus.csv
4.Pick 2–3 government websites to use as sample inputs
---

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
/swarajya
├── app.py
├── translator.py
├── tts.py
├── data/
│   └── corpus.csv
├── docs/
│   └── setup.md
└── README.md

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
📊 Bindu / Deepthi – Corpus & Dataset Manager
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