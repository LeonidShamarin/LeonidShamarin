**English** | [Українська](README.uk.md)

# Hi, I'm Leonid Shamarin 👋

**AI Automation Engineer (n8n / JavaScript / Python)**: ERP/CRM and marketplace integrations.
Full-stack developer with an AI focus.

[![Role](https://img.shields.io/badge/AI_Automation_Engineer-n8n_·_Python_·_JavaScript-6C4DF6)](https://github.com/LeonidShamarin)
[![Portfolio](https://img.shields.io/badge/Portfolio-Visit-0A7B70)](https://portfolio-shamarin-leonid.vercel.app/)
[![Location](https://img.shields.io/badge/Location-Lviv,_Ukraine-green)](https://www.google.com/maps/place/Lviv)
[![Email](https://img.shields.io/badge/Email-leonideko1@gmail.com-red)](mailto:leonideko1@gmail.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-blue)](https://www.linkedin.com/in/leonid-shamarin/)

---

## 🚀 About Me

I build workflow automation, e-commerce integrations and self-hosted Python
micro-services. For a pan-European multi-brand retailer that meant **350+ n8n and
Windmill workflows**, **5+ FastAPI/Flask services** running on Coolify, and
integrations across **11+ marketplaces**, with the DevOps ownership that comes
with running your own infrastructure: Docker, Hetzner, Cloudflare, GitHub
auto-deploy.

The integration work goes deep (Odoo over JSON-RPC, Bitrix24, VTEX, Metro DE,
eBay, Mirakl), and the AI work is the part I care most about: category and
content resolution with structured output and fallback chains, retrieval over
document corpora, and agents that stop and ask a human before doing anything
irreversible. My frontend background means I can deliver a system end to end,
from the data pipeline to the interface someone actually uses.

---

## 🏆 Featured Projects

Automation and AI projects, each built to be **measured rather than demonstrated**.
The numbers below come from each project's own evaluation set or simulation.

### [Voice CRM Agent](https://github.com/LeonidShamarin/voice-crm-agent) · [live](https://voice-crm-agent-271417283995.us-central1.run.app)
A voice agent that works in EspoCRM while you talk to it: adds, finds and changes
contacts and sets reminders. It fills in the real web form, reads the data back and
waits for a clear "yes". **The model proposes, the code decides**: after saving, the
record is reopened and compared with what was agreed. English and Ukrainian.

### [Outbound Lead Engine](https://github.com/LeonidShamarin/outbound-lead-engine) · [live](https://outbound-lead-engine.vercel.app)
A lead generation pipeline on synthetic data: enrichment that asks the cheapest
provider first, scoring, LLM emails with validation, signed webhooks. In a
simulation the original kill switch paused **82.9%** of hypotheses that worked twice as
well as its own threshold; the new one pauses 7.6%, at the price of a larger sample. 29 of 30 emails valid on the first answer, $0.38 per 1000.

### [Ad Watch](https://github.com/LeonidShamarin/ad-watch) · [live](https://ad-watch-six.vercel.app)
A daily watchdog for Meta Ads and Google Ads. It sends problems to Telegram and
changes nothing in the ad account until a person taps a button. Runs on synthetic
accounts behind mock servers that speak the real API formats.

### [Shop Pulse](https://github.com/LeonidShamarin/shop-pulse) · [live](https://shop-pulse-smoky.vercel.app)
A shop dashboard with alerts and an AI assistant. After every answer, code checks
each number and date against the data the assistant fetched. The model has no SQL
and no database access, only 7 allowed functions.

### [Temu, OpenCart and SAP Sync](https://github.com/LeonidShamarin/temu-opencart-sync) · [live](https://temu-opencart-sync.vercel.app)
Sales accounting and stock sync for a shop whose main ledger is SAP Business One.
Tested on a mock of the Temu API and a simulation of 5 runs of 30 days.

### [KB RAG Assistant](https://github.com/LeonidShamarin/kb-rag-assistant) · [live](https://huggingface.co/spaces/LeonidShamarin/kb-rag-assistant)
A retrieval-augmented assistant over a Ukrainian regulatory corpus, evaluated on
**122 golden questions**. The embedding model decided the most: all-MiniLM-L6-v2
scored hit@k 0.584 / MRR 0.372, multilingual-e5-small with the same 384 dimensions
scored **0.990 / 0.955**. Hybrid search with a Ukrainian stemmer was the best setup:
1.000 / 0.967. Answers cite the source, and it refuses instead of inventing.

### [Doc to CRM](https://github.com/LeonidShamarin/doc-to-crm) · [live](https://doc-to-crm.vercel.app)
Reads invoices and delivery notes, PDFs or phone photos, into ledger entries, with a
review screen for whatever it is unsure about. **90% of 40 documents fully correct**;
review routing reaches 88.9% recall with zero false alarms. The model's own confidence
was 1.00 on 36 of 40 documents, including ones it got wrong, so cross-checks decide
what a person has to review.

### [Inbox Agent](https://github.com/LeonidShamarin/inbox-agent) · [live](https://inbox-agent-demo.vercel.app)
A tool-calling agent that triages a queue and **stops before anything irreversible**.
In the evaluation it attempted 6 irreversible actions and none ran without a person.
2.62 steps per scenario against a limit of 6, $1.16 per 1000 requests.

### [AI Request Classifier](https://github.com/LeonidShamarin/request-classifier-ai) · [live](https://request-classifier-ai.vercel.app)
Turns free-form internal requests into structured records: category, priority,
department, summary. Each kind of API failure has its own handling, and no request is
dropped: one that fails every retry still lands in the output, flagged for a person.

### [Lead Processor](https://github.com/LeonidShamarin/lead-processor) · [live](https://lead-processor-eight.vercel.app)
A webhook service that cleans up a landing-page enquiry, scores it with an LLM and
sends it to Airtable and Telegram in parallel. If one of them is down, the lead is not
lost; if the model is down, a rule-based score takes over.

More, including the frontend work, on my
**[portfolio](https://portfolio-shamarin-leonid.vercel.app/)**.

---

## 🛠️ Skills

- **Workflow automation:** n8n.io, Windmill, REST and webhook design
- **Languages:** Python, JavaScript, TypeScript, Node.js
- **Python web:** FastAPI, Flask, uvicorn, gunicorn, pydantic, pytest
- **AI:** OpenAI, Google Gemini, xAI Grok (incl. Vision), Anthropic Claude, RAG, structured output and fallback chains
- **Browser automation:** Playwright (Chromium), TOTP/2FA automation
- **DevOps:** Docker, Coolify, Hetzner, Cloudflare, GitHub Actions
- **Cloud and images:** AWS (S3, CloudFront, IAM, Lambda), Thumbor
- **ERP / CRM:** Odoo (JSON-RPC), Bitrix24
- **Marketplaces:** eBay, Bol.com, Mirakl, VTEX (OBI), Metro DE, Praktiker.de, Aukro, Okazii, Pigu
- **Frontend:** React.js, Angular, Redux, HTML5, CSS3, Sass, TailwindCSS, Material-UI, Bootstrap
- **Data:** Supabase, MongoDB, SQL, Firebase, Airtable, Google Sheets API
- **Testing:** pytest, Jest, React Testing Library, SonarQube

---

## 💼 Experience

### Developer, n8n / JavaScript / Python, Hajus AG
*06/2025 - 07/2026*

Designed and maintained 350+ workflows across 11+ European marketplaces; built
5+ production Python micro-services on Coolify; re-architected the OBI/VTEX
auto-posting pipeline from n8n to Windmill with AI resolution of category,
dimensions and attributes; built a pricing-intelligence system on Bitrix24 order
data; architected the AWS image pipeline (S3 + CloudFront + Thumbor), cutting
hosting costs by ~70%.

### Front-End Developer (internship), SoftServe LLC
*11/2023 - 11/2024*

React/TypeScript applications with Node.js/MongoDB backends, CI via GitHub
Actions, unit testing with Jest.

### Project Engineer, Eco-Techgroup LLC
*06/2016 - 10/2022*

End-to-end management of engineering projects: cross-functional teams,
procurement, budgeting, client communication.

---

## 🎓 Certificates

- **IBM Generative AI Engineering Professional Certificate:** 16 courses, IBM via Coursera, 08/2026 · [verify](https://www.coursera.org/account/accomplishments/specialization/5OBWSAXNAZVU)
- **Generative AI Engineering with LLMs Specialization:** IBM via Coursera, 08/2026 · [verify](https://www.coursera.org/account/accomplishments/specialization/KH4ITH2XH52M)
- **Google AI Professional Certificate:** 7 courses, Google via Coursera, 07/2026 · [verify](https://www.coursera.org/account/accomplishments/specialization/GRXNDXGMGTHC)
- **Anthropic: Claude Code 101:** 07/2026 · [verify](https://verify.skilljar.com/c/fyedtsckkc8e)
- **Mastering Claude Code: From Setup to Real Projects:** SkillsBooster via Coursera, 07/2026 · [verify](https://www.coursera.org/account/accomplishments/verify/8YPMYGZDBFP8)
- **Anthropic: AI Fluency: Framework & Foundations:** 06/2026 · [verify](https://verify.skilljar.com/c/5y6xb6hns8gn)
- **Hugging Face: AI Agents Fundamentals:** 06/2026 · [certificate](https://drive.google.com/file/d/1z-SJgGFywpgo-VqEuDoshHmMwSznLC2z/view?usp=sharing)
- **Google: AI Fundamentals:** Google via Coursera, 06/2026 · [verify](https://www.coursera.org/account/accomplishments/verify/YUEBPTUSDHJ0)
- **SoftServe Academy: Complete WebUI Engineer Course:** 01/2024 · [certificate](https://drive.google.com/file/d/12qgLuJCnsJge-YqHt120fTy76oDPFutk/view)
- **EF SET English Certificate:** B2 Upper Intermediate, 05/2024 · [verify](https://cert.efset.org/w68yVi)

[All certificates](https://drive.google.com/drive/folders/1HmTlgvKdW3XtKHc_6xuCmTRQtIqBiuuJ?usp=drive_link)

**Education:** M.S. Computer Science with Honors, European University
(10/2022 - 01/2024)

---

## 📫 Let's connect

- **Email**: [leonideko1@gmail.com](mailto:leonideko1@gmail.com)
- **LinkedIn**: [Leonid Shamarin](https://www.linkedin.com/in/leonid-shamarin/)
- **Portfolio**: [portfolio-shamarin-leonid.vercel.app](https://portfolio-shamarin-leonid.vercel.app/)

Open to automation, integration and AI engineering work.