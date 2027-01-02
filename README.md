# Sai Satya Jagannadh Doddipatla — Portfolio

**Live:** https://saisatyajagannadh.github.io/PersonalPortfolio/

Personal site for DJ — Tech Engineer at UBS building LLM apps, RAG systems and AI agents.

## What's on the site

- **AI projects** — UnderCover (AI claims platform on AWS, highlighted), Support Assist, Card Offers, PDF Toolkit, MediNotes Pro, Cyber Site Analyzer (Google Cloud Run), Cybersecurity Analyzer (Azure), Expense Compliance Agent (RAG + MCP), Resume ATS Optimizer (LangGraph), Cerebras healthcare chatbot, FinAI, churn MLOps, LeetViz and more, with live demos and filters
- **Experience** — UBS, Cerebras Fellowship, Infosys (client: Microsoft)
- **Skills, certifications, education**
- **GitHub activity** — contribution heatmap and latest pushes, refreshed daily by `.github/workflows/github-activity.yml` (`scripts/update_github.py` → `data/github.json`)
- **Resume** — `Sai_Jagannadh_Resume.pdf` in this repo, also on [Google Drive](https://drive.google.com/file/d/1MVxJ3ye5SOAkK6B8lw5bs61_Q7KfGbyo/view)

## Stack

A single self-contained `index.html` (HTML, CSS, vanilla JS) — no build step. Dark/light theme, responsive, reduced-motion aware. Hosted on GitHub Pages.

To update projects, edit the `projects` array near the bottom of `index.html`.

## Run locally

```bash
git clone https://github.com/SaiSatyaJagannadh/PersonalPortfolio.git
cd PersonalPortfolio
python3 -m http.server 8000   # open http://localhost:8000
```

## Contact

[LinkedIn](https://www.linkedin.com/in/saijagannadh/) · [GitHub](https://github.com/SaiSatyaJagannadh) · saijagannadh0625@gmail.com
