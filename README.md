# ClientHunter — Lead Discovery for Local Businesses Without Websites

> **Private product.** This repository is a showcase: it documents what ClientHunter does and how it is built. The full source code lives in a private repository and is available on request for clients and employers.

## The problem

Many well-running local businesses — gyms, clinics, salons, restaurants — still have no website. Customers searching online find their competitors instead. As a freelance developer, I needed a reliable way to find exactly those businesses: real, operating, reachable, and able to benefit from a website or custom software — without wasting time on fake, closed, or unsuitable listings.

ClientHunter is the tool I built for my own client hunting. It runs locally, keeps every lead in a local SQLite database, and prepares outreach that I review and send myself.

## What it does

- **Map discovery** — searches OpenStreetMap data by category and area (for example, "gyms in Karachi"), with category-to-tag mapping, widening radius rings, nearest-first ranking, branch-aware de-duplication, and a strict no-website filter.
- **Social discovery** — finds businesses active on Instagram, Facebook, or LinkedIn company pages but with no website, using public search results only. No logged-in scraping, ever.
- **Map / Social / Map + Social modes** — run one source or both; results merge, duplicates are removed across sources, and every lead carries a source badge plus a Verified / Needs check confidence badge.
- **Lead scoring (0–100) with reasons** — no website, category value, WhatsApp/mobile/email reachability, opening hours, social presence, branches, complete address, and distance. The reasons are written in plain English on each lead, and the hottest leads rise first.
- **Quality gate** — micro businesses that would never buy a website, closed/disused listings, generic names, and wrong-category results are filtered out before they reach the list.
- **Valid public email** — only publicly listed emails are collected (map tags, public snippets, or manual entry), checked for format and a mail-accepting domain, and badged Valid / Unverified / Invalid / Email not found. Emails are never guessed.
- **90+ ready-to-contact queue** — high-scoring leads surface first with a one-page free-audit/proposal and ready outreach drafts.
- **One-click outreach, manual send** — opens a prefilled WhatsApp message or Gmail draft naming where the business was seen, offering a free audit and a demo first, with no advance payment. Nothing is ever auto-sent; I read and tap send myself.
- **One-click demo brief generator** — for any lead, generates two tailored React demo briefs (website and business software, category-specific: gym membership/attendance, clinic appointments, shop POS/inventory…) so a demo can be built for that exact business before pitching.
- **Pipeline (mini CRM)** — New → Contacted → Replied → Meeting → Client / Not interested, one clean card per stage led by its hottest lead; clicking a stage opens it as a full page of lead cards. Follow-up dates, a "follow-up today" filter, and marking contacted schedules a follow-up three days out.
- **Search-keyword categories** — every search (for example "gyms · Karachi", plus "Manual import") is stored on its leads and shown as a clickable category listing only that search's leads.
- **Search + filtering everywhere** — name/category/area search plus source, status, minimum-score, and contact filters on the Leads list, Pipeline, and every stage/keyword page.
- **Compact lead detail page** — score, badges, status and actions at the top; score reasons, business details, notes, WhatsApp message, email, audit, and demo briefs in smooth collapsible sections. Delete-lead with confirmation is built in.
- **Manual import** — paste any Instagram/Facebook/LinkedIn company profile link to add it as a lead, marked Needs check.
- **Clean header UI** — Leads / Pipeline / Campaigns / Settings in a top header, full-width responsive layout, English-only product.

## How it is built

- **Backend:** Python + FastAPI, SQLAlchemy + SQLite (local-first; lead data never leaves the machine)
- **Discovery:** OpenStreetMap (Overpass API), public web search results for social profiles
- **Contact checks:** phone parsing, email format + MX/domain validation
- **Frontend:** a single responsive dashboard served by the app — no build step to run it
- **Tests:** 71 unit tests covering search, scoring, quality gate, outreach, social discovery, email validation, pipeline, filters, and UI wording
- **Principles:** manual-review outreach, no spam automation, no guessed contact details, respect for platform rules and OpenStreetMap policy

## Honest limits

- "No website" means no website listed on the map/social profile — it is verified by hand before outreach.
- A "Valid" email means the format and mail domain check out, not a guaranteed inbox.
- Businesses that are not listed anywhere public cannot be discovered; social results always need a manual check.

## About the developer

**Jawad Ul Bahar | Full-Stack AI Developer | Python • React • AI Automation | SQL & MongoDB**

Higher Diploma in Software Engineering, Aptech. Based in Karachi, working with local and international clients.

Interested in the source code, a demo, or a website/software project for your business? Reach out — I'm here for you.
