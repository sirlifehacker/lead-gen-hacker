# 🚀 AI Lead Gen Scraper (n8n + Apify + AI Agent)

A multi-source lead generation and enrichment system built with **n8n, Apify, and AI agents**.

This workflow lets you scrape, normalize, enrich, and qualify leads from multiple platforms — then automatically store high-quality opportunities in Google Sheets.

# 📬 Want a Custom Version?
Book a call on my calendar:
👉 https://cal.com/julian-reeves/30min

# Full Walkthrough Tutorial
👉 https://www.youtube.com/watch?v=d3Skj3T3i7Q&t=37s

---

## ⚡ What This Does

Instead of scraping random leads and dumping them into a spreadsheet, this system:

- Pulls leads from multiple sources  
- Enriches them with social + web data  
- Uses an AI agent to extract:
  - Core offers
  - Website
  - Best contact email
- Filters leads based on quality signals  
- Stores only high-value leads  

---

## 🧠 Core Features

### 1. Multi-Platform Scraping

Supports:

- LinkedIn (profiles, job data)
- Instagram (profiles + followers)
- Google Maps (local businesses + contact info)
- YouTube (channels + creators)
- Meta Ads Library (active advertisers)

All powered via Apify actors.

---

### 2. Dynamic Input via Webhook

The workflow starts from a webhook endpoint:

POST /webhook/online-coach-scraper

You can connect this to:
- Tally forms
- Custom frontends
- Internal tools

---

### 3. Smart Data Mapping (Tally → Apify)

Custom code nodes convert user-friendly inputs into Apify-ready parameters:

- Years of experience → mapped IDs  
- Seniority level → mapped IDs  
- Company headcount → mapped IDs  

No manual JSON editing needed.

---

### 4. Data Normalization Layer

Each source is normalized into a consistent structure:

- LinkedIn → name + company + profile  
- YouTube → channel + URL  
- Meta Ads → advertiser + Facebook page  
- Instagram → username + profile  

---

### 5. AI Enrichment Agent

Uses:
- OpenRouter (GPT-4 Turbo)
- Perplexity (for live search)

The AI agent:

- Finds the **official website**
- Identifies **core offers**
- Extracts **best email for outreach**
- Converts follower counts → usable integers

Structured output:

```json
{
  "core_offers": [],
  "primary_offer": "",
  "official_website_url": "",
  "Instagram_Followers": 0,
  "best_email": "",
  "email_confidence": ""
}

