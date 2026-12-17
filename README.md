<div align="center">

# 🎯 ClientHunter

### Find well-running local businesses with no website — score them, organise them, and pitch with proof.

**Local-first B2B lead discovery for freelance web & software work**

[![Python](https://img.shields.io/badge/Python-3.11%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/Backend-FastAPI-009688?logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![SQLite](https://img.shields.io/badge/Database-SQLite-003B57?logo=sqlite&logoColor=white)](https://www.sqlite.org/)
[![OpenStreetMap](https://img.shields.io/badge/Data-OpenStreetMap-7EBC6F?logo=openstreetmap&logoColor=white)](https://www.openstreetmap.org/)
[![Tests](https://img.shields.io/badge/Tests-81%20Passing-brightgreen?logo=pytest&logoColor=white)](#-quality--testing)
[![Status](https://img.shields.io/badge/Status-Private%20Product-blueviolet)](#-source-code)
[![Manual Review](https://img.shields.io/badge/Outreach-Manual%20Review%20Only-orange)](#-guardrails-by-design)

**Map + Social discovery · Lead scoring with reasons · Mini-CRM pipeline · One-click outreach drafts**

🌐 **Live portfolio:** [https://jawad-portfolio-nine.vercel.app](https://jawad-portfolio-nine.vercel.app)

</div>

> 🔒 **Private product.** This repository is the public showcase — it documents what ClientHunter does and how it is built. **The full source code lives in a private repository and is available on request for clients and employers.** See [Source code](#-source-code).

---

## 💡 The problem

Many well-running local businesses — gyms, clinics, salons, restaurants — still have **no website**. Customers searching online find their competitors instead.

As a freelance developer, I needed a reliable way to find exactly those businesses: **real, operating, reachable, and able to benefit** from a website or custom software — without wasting hours on fake, closed, or unsuitable listings.

**ClientHunter is the tool I built for my own client hunting.** It runs locally, keeps every lead in a local SQLite database on my machine, and prepares outreach that I review and send myself.

---

## ✨ What it does

| | Feature | What it means |
|---|---|---|
| 🗺️ | **Map discovery** | Searches OpenStreetMap by category and area — e.g. *"gyms in Karachi"* — with category-to-tag mapping, widening radius rings, branch-aware de-duplication, and score-first ranking (distance breaks ties; a nearest-first sort is one click away). No-website businesses are prioritised and score far higher — a business with a website can still appear, scored low, rather than being absolutely filtered out |
| 📱 | **Social discovery** | Finds businesses active on Instagram, Facebook, or LinkedIn company pages with no website listed, by parsing **public DuckDuckGo search-result pages** — the platforms themselves are never visited and no login is used; if the search engine blocks automated queries, discovery stops and says so |
| 🔀 | **Map / Social / Map + Social** | Run one source or both; results merge, duplicates are removed across sources, and every lead carries a source badge plus a **Map-listed / Needs check** confidence badge — map-listed means the business is listed on OpenStreetMap, not that anyone verified it |
| ⭐ | **Lead scoring 0–100, with reasons** | No website, category value, WhatsApp/mobile/email reachability, opening hours, social presence, branches, complete address, distance — reasons written in plain English on every lead, hottest first |
| 🛡️ | **Quality gate** | Micro businesses that would never buy a website, closed/disused listings, generic names, and wrong-category results are filtered out before they reach the list |
| ✉️ | **Valid public email** | Only publicly listed emails are collected (map tags, public snippets, manual entry), checked for format + mail-accepting domain, badged **Valid / Unverified / Invalid / Email not found** — emails are never guessed |
| 🔥 | **90+ ready-to-contact queue** | High-scoring leads surface first with a one-page free-audit/proposal and ready outreach drafts |
| 💬 | **One-click outreach, manual send** | Opens a prefilled WhatsApp message or Gmail draft naming where the business was seen, offering a free audit and a demo first, with no advance payment — **nothing is ever auto-sent** |
| 🧩 | **Demo brief generator** | For any lead, generates two tailored React demo briefs — website and business software, category-specific (gym membership/attendance, clinic appointments, shop POS/inventory…) — so a demo can be built for that exact business before pitching |
| 📋 | **Pipeline (mini CRM)** | New → Contacted → Replied → Meeting → Client / Not interested / Do not contact — one clean card per stage led by its hottest lead; clicking a stage opens it as a full page of lead cards, with follow-up dates and reminders |
| 🏷️ | **Search-keyword categories** | Every search (e.g. *"gyms · Karachi"*, plus *Manual import*) is stored on its leads as a clickable category listing only that search's leads |
| 🔎 | **Search + filtering everywhere** | Name/category/area search plus source, status, minimum-score, and contact filters on the Leads list, Pipeline, and every stage/keyword page |
| 🪟 | **Compact lead detail page** | Score, badges, status and actions at the top; score reasons, business details, notes, WhatsApp message, email, audit, and demo briefs in smooth collapsible sections |
| ➕ | **Manual import** | Paste any Instagram/Facebook/LinkedIn company profile link to add it as a lead, marked Needs check |

---

## 🔄 How it works

```text
  Search a category + area            e.g. "gyms in Karachi"  (Map / Social / Both)
            │
            ▼
  Quality gate                        fake, closed & micro listings dropped
            │
            ▼
  Score 0–100 with plain reasons      hottest, reachable, no-website leads first
            │
            ▼
  90+ queue → free audit + draft      one-click WhatsApp / Gmail, sent by hand
            │
            ▼
  Pipeline follow-up                  New → Contacted → Replied → Meeting → Client
```

The **lead database is local** (SQLite on my machine). Discovery itself sends public queries out — category/area searches to OpenStreetMap services (Overpass/Nominatim/Photon) and public search queries to DuckDuckGo — but leads, notes, pipeline and settings are stored only locally.

---

## 📸 Screenshots

> All data shown is sample/demo data, and contact details (phone numbers and emails) are blurred for privacy.

### Leads — search, score & categories
Map + Social search, quality gate, scored leads with source/confidence badges.

![ClientHunter Leads page — scored leads with search and filters, contact details blurred](screenshots/01-leads.png)

### Pipeline — one card per stage
The hottest lead leads each stage; click a stage to open it as a full page of lead cards.

![ClientHunter Pipeline page — one card per stage led by its hottest lead](screenshots/02-pipeline.png)

### Lead detail — message ready to send
Score reasons, one-click WhatsApp draft, email state, and the free audit in collapsible sections.

![ClientHunter lead detail page — score reasons and outreach drafts, contact details blurred](screenshots/03-lead-detail.png)

---

## 🎬 Demo video

▶️ **[Watch the demo video — `clienthunter-demo.mp4`](clienthunter-demo.mp4)**

A 58-second real screen recording of the product in use: searching and filtering leads, the pipeline stages, opening a lead, and preparing the WhatsApp message and free audit. Contact details are blurred throughout.

---

## 🏗️ How it is built

| Layer | Technology |
|---|---|
| **Backend** | Python + FastAPI |
| **Database** | SQLAlchemy + SQLite — the lead database is local; only public map/search queries leave the machine during discovery |
| **Discovery** | OpenStreetMap via the public Overpass/Nominatim/Photon services (map data © OpenStreetMap contributors, ODbL) + public DuckDuckGo search-result parsing for social profiles |
| **Contact checks** | Phone parsing, email format + MX/domain validation |
| **Frontend** | A single responsive dashboard served by the app — clean header UI, no build step to run it |
| **Language** | English-only product |

### 🧪 Quality & testing

**81 unit tests passing**, covering search, scoring, the quality gate, outreach wording, social discovery, email validation, pipeline behaviour, do-not-contact suppression, filters, and UI wording.

---

## 🛡️ Guardrails by design

- ✅ **Manual review is always on** — nothing is ever sent automatically; I read, I tap send
- ✅ **No logged-in scraping** of Instagram, Facebook, or LinkedIn — social discovery parses public DuckDuckGo search-result pages and stops when the search engine blocks automated queries
- ✅ **No guessed emails** or contact details
- ✅ **No spam automation** — one business, one reviewed message, with an opt-out
- ✅ **Do-not-contact suppression enforced** — a business that opts out is persisted on a suppression list and excluded from queues, drafts, exports and future search results, even if its lead is deleted
- ✅ Map data © OpenStreetMap contributors (ODbL); queries keep to the public Overpass/Nominatim/Photon usage policies

### Honest limits

- *"No website"* means no website listed on the map/social profile — checked by hand before outreach. Results from a source with no website field (Photon) are marked Needs check and do not score as no-website until checked.
- Ranking is score-first by default, not nearest-first; distance is a scoring input and tie-break, with a nearest-first sort available.
- A *"Valid"* email means the format and mail domain check out, not a guaranteed inbox.
- Businesses not listed anywhere public cannot be discovered; social results always need a manual check.

---

## 🔐 Source code

ClientHunter is my personal product, built for my own client hunting, so the complete runnable source is **not public**.

- 📦 Full source code: **private repository**
- 🤝 Access: **available on request** for clients and employers — I grant and revoke access manually
- 🎬 Proof first: this showcase, the screenshots, and the demo video show the real product working

Interested in the source code, a live demo, or a website/software project for your business? Reach out — I'm here for you.

---

<div align="center">

### 👤 About the developer

**Jawad Ul Bahar | Full-Stack AI Developer | Python • React • AI Automation | SQL & MongoDB**

Higher Diploma in Software Engineering, Aptech · Based in Karachi, working with local and international clients

*Let's build something together that turns your visitors into customers.*

</div>
