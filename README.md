<<<<<<< HEAD
# Data Engineer Portfolio (3+ YOE)

A responsive, interactive Data Engineer portfolio website showcasing **end-to-end data pipelines**, **cloud data warehousing**, **AI-ready data architecture**, **day-to-day workflows**, **projects**, **experience**, and **certifications**.

Built as a **single, standalone `index.html` file** (React 18 + Tailwind CSS + Lucide Icons via CDN) so you can run it immediately with **VS Code Live Server** or deploy it directly to **GitHub Pages** with zero build setup.

---

## Features

- **Dark / Light Mode Toggle:** Clean slate dark mode and crisp white light mode with subtle ambient glow effects.
- **Interactive Circular Profile Picture & Modal:** Clicking the profile photo opens a full modal with *Who I Am*, *Key Achievements*, *Core Expertise*, *What I Bring as a Data Engineer*, and quick links.
- **Animated Pipeline Side Rails:** On wide screens (`xl+`), live animated data packets flow through **Ingestion** (APIs, CDC DB, Kafka, Raw S3) and **Pipeline** (PySpark, dbt, Iceberg, AI/BI) rails.
- **Filterable Tech Stack Matrix:** Filter skills by domain (`Languages`, `Processing & Streaming`, `Orchestration`, `Storage & Warehousing`, `Cloud & Infra`, `Quality & CI/CD`).
- **End-to-End Pipeline Flow Diagram:** Visualizes the 5-stage lifecycle from Data Sources to Analytics & AI Serving.
- **Animated "Day in the Life" Section:** Auto-playing interactive walkthrough of the 6 core daily steps of a Data Engineer with Play/Pause controls.
- **Featured Projects & Detail Modals:** Architecture flow cards (`Source → Serving`) with problem statements, metrics, and clickable detail modals.
- **Education, Certifications & Training:** Dedicated credentials section with **View Certificate** verification link buttons.
- **Search & Ask AI Modal:** Instant search across skills, projects, experience, and certifications, plus a local AI assistant Q&A mode.
- **Contact & Quick Connect:** Direct LinkedIn, Gmail (with copy-to-clipboard toast), Phone, Resume Download button, and contact form UI.

---

## Folder Structure

```text
my-portfolio/
├── index.html          # Standalone portfolio website (Live Server ready)
├── README.md           # Project documentation
├── resume.pdf          # Your exported Data Engineer resume (optional)
└── images/
    └── profile.jpg     # Your circular profile photo (optional; falls back to initials)
```

---

## Quick Start (VS Code Live Server)

1. Download or clone this repository into a folder.
2. Open the folder in **VS Code**.
3. Install the **Live Server** extension (if not already installed).
4. Right-click `index.html` and select **"Open with Live Server"**.

No Node.js, `npm install`, or build step is required.

---

## How to Customize

Open `index.html` and edit the configuration objects near the top of the `<script type="text/babel">` block:

- **`PROFILE`** — Name, title, bio, email, phone, location, GitHub/LinkedIn URLs, `resumeUrl` (e.g., `./resume.pdf`), and `avatarUrl` (e.g., `./images/profile.jpg`).
- **`STATS`** — Hero impact metrics (`3+ YOE`, `15+ DAGs`, etc.).
- **`TECH_STACK`** — Skills, categories, and proficiency levels.
- **`PIPELINE_FLOW`** — Stages shown in the End-to-End Flow Diagram.
- **`DAILY_LIFE_STEPS`** — Animated day-to-day workflow steps.
- **`PROJECTS`** — Project titles, architecture nodes, decisions, and links.
- **`EXPERIENCE`** — Job roles, companies, periods, and bullet highlights.
- **`EDUCATION` / `CERTIFICATIONS` / `TRAINING`** — Degree details, credentials, and verification URLs (`url`).

---

## Deployment (GitHub Pages)

1. Push `index.html`, `README.md`, and your `images/` folder to a GitHub repository.
2. Go to **Settings → Pages**.
3. Under **Build and deployment → Source**, select **Deploy from a branch**.
4. Choose the `main` branch and `/ (root)` folder, then click **Save**.
5. Your live portfolio will be available at:
   `https://<your-username>.github.io/<repository-name>/`

---

## License

This template is free to customize and use for your personal portfolio.
=======
# data-engineer-portfolio
data engineer portfolio
>>>>>>> origin/main
