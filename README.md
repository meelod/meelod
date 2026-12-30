Software engineer building trading systems, full-stack apps, and the occasional VR game. Previously at NASA, Oak Ridge National Lab, and Alarm.com.

---

## Featured Work

### 🚀 [NASA Glenn — Beginner's Guide to Aeronautics](https://www1.grc.nasa.gov/beginners-guide-to-aeronautics/)
Built interactive simulation models powering 150+ educational pages on aerodynamics and propulsion, with Section 508 accessibility compliance. Live site serves 8M+ annual visitors.

### 👔 [Wardrobe](https://wardrobe.meelodwaheed.com)
I didn't really know what clothes I had, so I built a place to see them all and get more creative with how I combine them. It suggests outfits for the weather and occasion, and shows them on a model I can dress piece by piece.

[![Dressing the model in different outfits](wardrobe/preview.gif)](https://wardrobe.meelodwaheed.com)

- Outfits come from rules I can explain (color, warmth and how dressy a piece is), and every suggestion says why it works
- Built for sharing: visitors can try everything, only I can change it, and my personal details are left out of the public version
- React, TypeScript and Node. The model pictures are AI-made and labeled that way

### 📄 [arXiv Trend Radar](https://radar.meelodwaheed.com)
Daily arXiv briefings, weekly trends, and a running AI policy reading list. Sorts new papers across 15 categories without a paid API.
- Python pipeline on GitHub Actions, with a React/TypeScript/Vite frontend on Vercel
- Open-source embeddings (`bge-small-en-v1.5`) and KMeans clustering, tracked week to week
- Growth measured by each topic's share of arXiv, so holidays and deadlines don't skew it
- First built on GPT models and OpenAI embeddings, then rebuilt to run without an LLM: no API costs, and every summary is quoted from the paper's own abstract

### 🌍 [DariKit + DariAccess](https://meelodwaheed.com/dariproject/)
Does AI help people equally well in Dari? This gives a model the same everyday task in English, Afghan Dari, Iranian Persian and Dari typed in Latin letters, then compares the answers. [Code and data](https://github.com/meelod/dariproject).
- Two open-source Python packages: a toolkit for Afghan Dari text, and a benchmark that compares languages task by task
- The site shows every task, model answer and score, with nothing typed in by hand
- Early stage: the 20 pilot tasks are AI-drafted and still need review by Dari speakers, so there are no research findings yet

### 🎮 [Drum Beat VR](https://meelod-waheed.itch.io/drum-beat-vr)
Immersive VR drumming game built in Unity/C# for Oculus Quest. [Watch the demo](https://www.linkedin.com/posts/meelod_check-out-my-project-httpslnkdinepbn2eqt-activity-7201341496216743936-2Rps).

### 🧪 [kmcos](https://github.com/kmcos/kmcos)
Open-source kinetic Monte Carlo simulation library for surface chemistry — Python frontend + Fortran backend. Contributed during my Oak Ridge internship; presented at 3 conferences.

---

## Experience

| Company | Role | Focus |
|---------|------|-------|
| **[Nascent](https://www.nascent.xyz/)** | Software Engineer | Full-stack trading systems, LLM-powered tooling |
| **[TrapJack](https://trapjack.com)** | Co-Founder | IoT e-bike anti-theft startup — 40+ user interviews, shipped MVP |
| **[Alarm.com](https://alarm.com)** | PM Intern | Market research and prototypes for video products |
| **[Oak Ridge National Lab](https://www.ornl.gov/)** | SWE Intern | Surface chemistry simulations (see kmcos above) |
| **[NASA Glenn Research Center](https://www.nasa.gov/glenn/)** | SWE Intern | Web modernization, Section 508 compliance |

---

## Other Projects

- **Private AI project** — Part of a team selected for the **Defense Innovation Unit (DIU) Commercialization Fellowship**. Contributed to an offline sensor-fusion prototype and real-time dashboard for national-security applications. Python + React.
- **[Event Analytics Platform](https://github.com/meelod/event-analytics)** — Mixpanel-style analytics with natural-language → SQL via GPT-4o. FastAPI + React + DuckDB.
- **[PartSelect RAG Chatbot](https://github.com/meelod/rag-chatbot)** — Product assistant with semantic search over scraped docs. React + Node + ChromaDB.
- **[Analogous Document Discovery](https://github.com/meelod/web-crawler)** — Crawler that finds all versions of a recurring document from a seed URL. FastAPI + Gemini + SSE streaming.
- **[Task Manager with Dependency Graphs](https://github.com/meelod/soma-technical-assessment)** — Next.js task app with critical path analysis (Kahn's algorithm).
- **[Crypto Orderbook](https://github.com/meelod/crypto-orderbook)** — Real-time bid/ask visualization. Built in 4 hours. React + TypeScript.
- **[Athlete Injury Prediction](https://github.com/meelod/injury-prediction)** — ML model with ~96% accuracy on track & field injury data.
