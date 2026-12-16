### Mohammed Fayaz Hussain

**Software engineer in Bengaluru.** I build products end to end on Django, PostgreSQL, Celery and React: data pipelines, APIs, dashboards and AI features that turn messy data into clear next steps. I care most about the unglamorous parts: numbers that are actually right, and data only the right people can see.

[Portfolio](https://portfolio-muharib-01.vercel.app) · [Resume](https://portfolio-muharib-01.vercel.app/resume.pdf) · [LinkedIn](https://www.linkedin.com/in/fayaz-hussain-63692325b) · mdfayazh02@gmail.com · **Open to software engineering roles**

---

#### Now: Full Stack Developer at TYCHR (Sep 2026 – present)

I build TYCHR's marketing platform end to end (the code is private, but I'm happy to walk through it):

- **Ad click → CRM lead tracing.** Each lead is tied to the campaign, keyword or ad that brought it. Only 17% of Google-click leads used to be labelled Google; now all of them are, and 94% match an exact keyword.
- **CRM lead analytics** used to judge marketing spend: one "good lead" rule across every report. It showed Google Ads leads were about 2× as likely to be good as Meta leads (42% vs 23%).
- **Script Studio**, an AI ad-script generator that learns from our best-performing scripts and competitors' proven ads.
- Google and Meta Ads performance tracking, and a competitor-research engine on 7 data sources.
- 2nd-largest contributor to the platform (22% of all commits).

#### Before: Django Backend Intern at Wyreflow Technologies (Feb – May 2026)

Built backend features for CRTD, a production mass-hiring platform:
- 4-tier role-based access across 9 modules, with Redis-backed instant session invalidation;
- JWT + OTP auth, and Razorpay webhooks;
- removed race conditions with database locking.

---

#### Featured: [Mediflow](https://github.com/muharib-0/Mediflow) · [**Live demo**](https://mediflow-demo1.vercel.app)

Appointment and records platform sold as a service to hospitals and solo doctors. Each clinic gets its own address and its own isolated data.

- **Multi-tenant:**
  - one database, and every row belongs to a clinic;
  - a login only works in its own clinic;
  - a test suite tries every cross-clinic route (listing, guessing ids, replaying tokens) and proves each one fails.
- **No double-booking:** a row lock while booking, plus a partial unique index as the database-level backstop. Emails and calendar sync run only after the booking commits.
- **Medical records:** a doctor can open them only through a live appointment, and every view is written to an append-only audit log.
- **Sales-led onboarding:** a provider panel issues one-time setup codes; hospitals invite their doctors and set fee grades; solo doctors run their own practice.
- **Shipped properly:**
  - 121 tests;
  - CI that also builds the Docker image and boots it with production settings;
  - deployed on Vercel, Render (Docker) and Neon.

`Django` `DRF` `PostgreSQL` `Celery` `React` `Tailwind` `Docker` `GitHub Actions`

#### More projects

| Project | What it does | Stack |
|---|---|---|
| [company-finance-project](https://github.com/muharib-0/company-finance-project) | Backend for an internal finance dashboard: JWT auth, Viewer / Analyst / Admin access, records CRUD and analytics | Django · DRF · Docker |
| [Binance-trade-bot](https://github.com/muharib-0/Binance-trade-bot) | CLI for MARKET, LIMIT and STOP_LIMIT orders on the Binance Futures testnet: input validation, exact Decimal rounding, structured logs, 98 tests | Python · pytest |
| [UNIFIED-ATS-INTEGRATION](https://github.com/muharib-0/UNIFIED-ATS-INTEGRATION) | One clean API over Zoho Recruit (jobs, candidates, applications) with OAuth, on AWS Lambda | Python · AWS Lambda · Serverless |
| [jarnox-stock-analyzer](https://github.com/muharib-0/jarnox-stock-analyzer) | NSE stock analysis: cached market data, moving averages, volatility, 52-week range, comparison and CSV export | FastAPI · pandas · Chart.js |

---

#### Stack

- **Backend:** Python, Django, Django REST Framework, FastAPI, Celery, Redis, PostgreSQL
- **Frontend:** React, TypeScript, Next.js, Tailwind CSS
- **Infra:** Docker, AWS Lambda, GitHub Actions, Vercel, Render
- **AI:** OpenAI and Gemini APIs. I build with Claude Code every day, as leverage, not a replacement for understanding what I ship.

**Learning now:** FastAPI in depth, and AI agents on top of Mediflow.
