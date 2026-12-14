<div align="center">

# Hi, I'm Illan Seghir

**Data & AI engineering student · LLM agents, RAG and machine learning**

*4th-year student at [ECE Paris](https://www.ece.fr/) (Data/AI track) · telecom engineering background from [ENSEIRB-MATMECA](https://enseirb-matmeca.bordeaux-inp.fr/)*

**🔎 Looking for an AI internship from mid-April to late September 2027**

[![MovieGuesser](https://img.shields.io/badge/Side%20project-movieguesser.fr-f2ead6?style=for-the-badge&logo=letterboxd&logoColor=black)](https://movieguesser.fr)
[![Dialog docs](https://img.shields.io/badge/Built%20at%20Dialog-docs.askdialog.com-000000?style=for-the-badge&logo=readthedocs&logoColor=white)](https://docs.askdialog.com)

</div>

<br/>

## About me

I like building things that end up in real hands. During my internship at an AI startup, I worked on an agent in production and on a documentation copilot. Before that, I founded and ran a cross-border marketplace. On the side, I made a guessing game for cinephiles, because I love cinema.

My background in signal processing and applied maths shapes how I work: I measure before I claim. I use A/B tests for a RAG copilot and error-rate curves for a channel decoder.

<br/>

## Experience

**Customer Success Engineer (intern) @ [Dialog AI](https://www.askdialog.com/)** · *May – Sep 2026* · Series A AI startup, Hexa incubator
- I kept Dialog's AI sales agent reliable in production for clients. I handled 91 tickets, diagnosed through LLM traces (Langfuse), PostgreSQL and DevTools.
- I designed an AI-agent workflow that fixes Shopify add-to-cart issues: a GitHub App, review by independent sub-agents, and draft pull requests. Since August, no handler has had to be written by hand (19 before).
- I built the public documentation site [docs.askdialog.com](https://docs.askdialog.com) end to end: Astro + Starlight, 3 languages, 171 pages, on AWS (CloudFront, Lambda, CDK).
  - It includes a RAG copilot (BM25 + Claude Haiku 4.5).
  - I evaluated the copilot with A/B tests on 100 questions: it gained +13.8 points, then +9.2 points.

**Founder @ TheWarehouse** · *Jan 2024 – Jun 2025*
- A marketplace that lets Western customers buy from Asian sellers on platforms open only to local buyers. It covered sourcing, on-site purchasing, quality control and shipping.
- I managed a team of 4. Revenue grew from €5k/month in 2024 to €100k/month on average over the three best months of 2025.

**Intern, technical department @ Thales Services Numériques** · *Jun – Aug 2024*
- An LDAP directory management web app in Java, Spring Boot and Thymeleaf.

<br/>

## Featured projects

| Project | What it does | Stack | Try it |
|---|---|---|---|
| 🎬 [**MovieGuesser**](https://github.com/illanseghir0/movieguesser) | My personal project: guess where a film ranks in Letterboxd's Top 500, with local, competitive and online modes | Vue 3, TypeScript, Supabase | [movieguesser.fr](https://movieguesser.fr) |
| 🩺 [**Melanoma detection**](https://github.com/illanseghir0/melanoma-detection) | Skin lesion classification, from a CNN built from scratch to a fine-tuned ResNet18 (95.8% accuracy) | PyTorch, ONNX | [live demo](https://illanseghir0.github.io/melanoma-detection/) |
| ♟️ [**Draughts + Gemini AI**](https://github.com/illanseghir0/jeu-de-dames) | Team web app for international draughts. My part: the Gemini integration and a benchmark of prompting strategies | Node.js, Gemini, Python | [demo](https://illanseghir0.github.io/jeu-de-dames/jeu-offline/) |
| 🧠 [**Distributed shared memory**](https://github.com/illanseghir0/distributed-shared-memory) | Processes on different machines share memory pages over TCP. A `SIGSEGV` handler fetches each page on demand | C, POSIX, mmap | Codespaces |
| 💬 [**Chat server**](https://github.com/illanseghir0/c-chat-server) | IRC-style multi-client chat: accounts, private messages, file transfer, admin ban | C, sockets, `poll()` | Codespaces |
| ✈️ [**ADS-B receiver**](https://github.com/illanseghir0/adsb-receiver) | Decodes real aircraft signals at 1090 MHz and draws their tracks on a map | MATLAB | MATLAB Online |
| 🌏 [**Earthquake early warning**](https://github.com/illanseghir0/earthquake-early-warning) | Detects, locates and sizes the 2011 Miyagi earthquake from 28 real seismic stations | MATLAB | MATLAB Online |
| 📡 [**Viterbi decoder**](https://github.com/illanseghir0/viterbi-decoder) | Convolutional codes with hard and soft decision decoding, and error-rate simulations | MATLAB | MATLAB Online |
| 🖼️ [**Homography mosaic**](https://github.com/illanseghir0/homography-mosaic) | Image rectification and panoramas built from scratch | Python, NumPy | [live demo](https://illanseghir0.github.io/homography-mosaic/demo/) |
| 🃏 [**Schotten Totten**](https://github.com/illanseghir0/schotten-totten) | The card game in the terminal, with object-oriented design, an AI and JUnit tests | Java | Codespaces |

<br/>

<div align="center">

## Tech stack

**Languages**
<br/>
<img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" />
<img src="https://img.shields.io/badge/C-00599C?style=for-the-badge&logo=c&logoColor=white" />
<img src="https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=postgresql&logoColor=white" />
<img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" />
<img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" />
<img src="https://img.shields.io/badge/Java-007396?style=for-the-badge&logo=openjdk&logoColor=white" />
<img src="https://img.shields.io/badge/MATLAB-0076A8?style=for-the-badge" />

**AI & data**
<br/>
<img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white" />
<img src="https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white" />
<img src="https://img.shields.io/badge/pandas-150458?style=for-the-badge&logo=pandas&logoColor=white" />
<img src="https://img.shields.io/badge/PySpark-E25A1C?style=for-the-badge&logo=apachespark&logoColor=white" />
<img src="https://img.shields.io/badge/Claude-D97757?style=for-the-badge&logo=claude&logoColor=white" />
<img src="https://img.shields.io/badge/LLM%20%26%20RAG-412991?style=for-the-badge" />
<img src="https://img.shields.io/badge/Langfuse-0A0A0A?style=for-the-badge" />

**Web & product**
<br/>
<img src="https://img.shields.io/badge/Vue.js-4FC08D?style=for-the-badge&logo=vuedotjs&logoColor=white" />
<img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" />
<img src="https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white" />
<img src="https://img.shields.io/badge/Astro-BC52EE?style=for-the-badge&logo=astro&logoColor=white" />
<img src="https://img.shields.io/badge/Supabase-3FCF8E?style=for-the-badge&logo=supabase&logoColor=white" />
<img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" />
<img src="https://img.shields.io/badge/Shopify-7AB55C?style=for-the-badge&logo=shopify&logoColor=white" />

**Infra & DevOps**
<br/>
<img src="https://img.shields.io/badge/AWS-232F3E?style=for-the-badge" />
<img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" />
<img src="https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white" />
<img src="https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black" />
<img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white" />
<img src="https://img.shields.io/badge/GitHub%20Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white" />

<br/>

## Education

**ECE Paris** · Engineering degree in Data/AI, international track · *2026 – 2028*
<br/>
**ENSEIRB-MATMECA (Bordeaux INP)** · Telecommunications engineering · *2023 – 2026*
<br/>
**Lycée Turgot, Paris** · Preparatory classes for engineering schools (CPGE) · *2021 – 2023*

<br/>

🇫🇷 French (native) · 🇬🇧 English (C1, IELTS 7/9) · 🇪🇸 Spanish (A2)

</div>
