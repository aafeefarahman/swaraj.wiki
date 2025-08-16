                                                              # **Welcome to the Swaraj Wiki**

                                       **Bridging Bharat with Bharosa: Making Government Information Truly Accessible**

---

## **Abstract**

India is home to more than 1.4 billion people and **22 officially recognized languages** (with hundreds of dialects). Yet, a large portion of official information — policies, schemes, notices — is published in **formal English**. For millions of citizens, this creates a silent but significant barrier: **they cannot fully engage with governance simply because of language.**

**Swaraj** was created to solve this. It is an AI-powered **Streamlit web application** that makes governance **inclusive and human-centric**. By translating official English text into **Hindi, Urdu, and Telugu**, Swaraj ensures that every citizen — regardless of literacy level or linguistic background — has the right to understand and act upon government information.

In essence, Swaraj is not just a project. It is a step toward **digital democracy**, where **technology bridges governance with people**.

---

## 🎯 **Purpose**

Government portals are treasure chests of valuable information: welfare schemes, educational opportunities, health programs, subsidy announcements, and civic policies. Yet, for millions of Indians, the language barrier means these treasures remain locked.

Swaraj was born out of one clear mission:
👉 **To make governance truly accessible, transparent, and participatory.**

It does this by:

* 🌐 Translating English content from official portals into **regional languages** people use daily.
* 📖 Simplifying complex bureaucratic phrases into **clear, understandable sentences**.
* 🗣️ Giving **voice to information** through text-to-speech, so that even citizens who cannot read fluently can still listen, learn, and benefit.
* 🤝 Promoting **digital inclusivity**, ensuring that governance is not just for the educated elite but for every villager, farmer, worker, and student.

At its heart, Swaraj is a **citizen-first platform** — because true democracy is not only about voting, but also about **understanding and engaging** with governance.

---

## ✨ **Key Features**

* 🗂️ **Scraping Engine** – Efficiently extracts clean, structured content from Indian government portals while filtering out unnecessary noise like ads or broken links.
* 🌐 **Translation Module** – Accurately converts English into **Hindi, Urdu, and Telugu**, ensuring linguistic inclusivity across diverse regions.
* 🗣️ **Text-to-Speech (TTS)** – Reads out translations, making content accessible to semi-literate or visually impaired users.
* 💾 **Corpus Creation** – Gradually builds a multilingual dataset to help train better **AI/ML models for Indian languages**.
* ⚡ **Rapid Testing & Deployment** – Built on Streamlit, enabling rapid prototyping, minimal friction in UI updates, and smooth deployment to the cloud.

Together, these features turn Swaraj into more than an app: it is a **living digital bridge** between the state and its citizens.

---

## 👥 **Team Roles**

1. **Sai Mohan & Uday** – *Web Scraping Engineers* (responsible for extracting and cleaning structured data).
2. **Shyam Cheni** – *Frontend Developer, TTS/STT Integration, Coordinator* (built the interface, voice integration, and ensured team sync).
3. **Bindu & Deepthi** – *Corpus & Dataset Managers* (curating multilingual datasets to improve accuracy and inclusivity).
4. **Afeefa** – *Documentation & DevOps Engineer* (ensured process clarity, deployment readiness, and project storytelling).

The diversity of roles reflects our guiding principle: **collaboration is the backbone of impact.**

---

# 🚀 **Sprint 1 — Foundation & Pipeline Setup**

Sprint 1 wasn’t just about writing lines of code. It was about laying down the **vision, culture, and backbone** of the project. We wanted Swaraj to feel less like a set of scripts and more like a **movement in motion**.

---

### **Day 1 — Setting the Stage**

We began not with random coding, but with **clarity of structure**.

* **Frontend:** Built the initial Streamlit UI skeleton — basic but intentional. Each dropdown, button, and textbox was a placeholder for future possibilities.
* **Project Structure:** Set up clean folder architecture (`/data`, `/docs`, `/app.py`) to avoid chaos later.
* **Tech Exploration:** Researched **TTS/STT APIs**, planting seeds for future accessibility features.
* **Data Handling:** Designed a CSV schema for translations (`src_lang`, `tgt_lang`, `source_text`, `translated_text`).
* **Scraping:** Built `scraper.py`, capable of pulling usable text while gracefully handling broken links.
* **Documentation:** Drafted the **README.md** — not a boring file, but a “welcome mat” for anyone who’d join later.

** By Day 1, Swaraj had a skeleton — quiet, but powerful. Like a blueprint of a house, it hinted at the future home we were building for citizens.

---

### **Day 2 — Turning Pieces into a System**

If Day 1 was about parts, Day 2 was about **connections**.

* Frontend gained URL input and a placeholder Translate button.
* Scraping pulled clean content from `india.gov.in`.
* A test corpus (`data/corpus.csv`) was seeded.
* Documentation grew with a clear setup guide.
* A team sync aligned energy and resolved blockers.

** The app started breathing. Instead of isolated functions, we saw the **first signs of a unified system**.

---

### **Day 3 — Refining and Structuring Data**

Working code is never enough; it must be **clean and meaningful**.

* Scraping was refactored to strip noise and output structured JSON.
* Dataset managers manually verified entries and added Hindi & Telugu translations.
* Docs captured the data pipeline clearly in `data_flow.md`.
* Leadership emerged naturally — when the project lead was unwell, **Afeefa stepped in**, showing that *ownership belongs to the team, not an individual*.

** The system became predictable, and the team showed **resilience and shared leadership**.

---

### **Day 4 — Tightening the Links**

Integration took priority:

* Ensured scraped content flowed seamlessly into the translation module.
* Mock data tested frontend visuals.
* Added error handling and timeout stability to scraping.
* Daily syncs kept the rhythm steady.

** What was once a set of “parts” was now becoming a **pipeline waiting to be switched on**.

---

### **Day 5 — Syncing the Systems**

Finally, the puzzle clicked.

* The Translate button triggered `scrape_and_clean(url)`.
* Translation + TTS connected to UI with a Listen button.
* Scraping stabilized across URLs.
* Corpus v1 was created with real bilingual entries.
* Docs now included diagrams and vision.

By the night’s end, **Sprint 1 delivered an end-to-end working pipeline**.

** This was the **first heartbeat of Swaraj**. Citizens could finally paste a link, translate it, and even listen to it.

---

# 🚀 **Sprint 2 — MVP Development & Deployment**

If Sprint 1 was about **foundation**, Sprint 2 was about **functionality and readiness for real users**. The goal was no longer “can we build it?” but “can citizens actually use it?”.

---

### **Day 1 — Building the Framework**

* Frontend UI polished with intuitive buttons & dropdowns.
* Seed corpus folder structured into raw/cleaned datasets.
* Docs expanded with contribution guidelines & architecture draft.

**Meaning:** We now had a **user-focused foundation**, not just a developer-focused skeleton.

---

### **Day 2 — Web Scraping & Initial Connection**

* Real `<p>` content from portals extracted, cleaned, and displayed in UI.
* Noise filtered, errors gracefully handled.
* Corpus began linking to real websites.
* Docs captured scraper workflow with JSON outputs.

**Meaning:** The loop closed — citizens could enter a URL and see results. **Swaraj began speaking in action, not theory.**

---

### **Day 3 — Translation & TTS Integration**

* APIs integrated for Hindi, Telugu, Urdu translations.
* Text-to-Speech enabled, giving voice to Swaraj.
* Corpus enriched with more entries.
* Docs captured the translation flow.

 **Meaning:** This was a turning point — information was no longer text-only. It had **voice and reach**, opening doors to illiterate and visually impaired citizens.

---

### **Day 4 — Deployment & Database**

* SQLite/Firebase integrated to auto-save translations.
* Export scripts created for reuse in datasets.
* UI polished with loading indicators.
* Deployment guide drafted for local & cloud hosting.

 **Meaning:** Swaraj gained **memory and stability**. It was no longer a one-time translator, but a system that could **learn and persist**.

---

### **Day 5 — Full System & Launch Prep**

* End-to-end testing perfected.
* Bugs with long texts and invalid URLs fixed.
* README finalized with diagrams & story.
* Hosted live on **Streamlit Cloud**.
* Launch posts prepared for public release.

** Swaraj became **real**. Not an experiment, not just a prototype — but an MVP ready to be used, tested, and scaled.

---

# 🌍 **Why Swaraj Matters**

At its core, Swaraj is not only a tech project. It is:

* A **bridge** between governments and citizens.
* A **voice** for those excluded by literacy and language.
* A **step toward digital democracy**, where governance speaks the people’s tongue.

This is why Swaraj matters: because true empowerment begins with **understanding**.

---

