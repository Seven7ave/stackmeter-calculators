# StackMeter — Real SaaS, Cloud & AI Cost Calculators + Production n8n Blueprints

> **Zero-fluff interactive cost intelligence** across 22+ SaaS, AI Voice/Video, SEO, Newsletter, Scraping & Cloud platforms — paired with importable, error-guarded **n8n v1.x & AI Agent automation blueprints**.

- 🌐 **Live Interactive Calculators (170+ Workload & VS Pages)**: [https://stackmeter.pages.dev](https://stackmeter.pages.dev)
- 🆓 **3 Free Production n8n Starter Workflows**: [`./free-blueprints`](https://github.com/Seven7ave/stackmeter-calculators/tree/main/free-blueprints)
- ⚡ **Full 12-Workflow AgentOps Vault Pro + Docker VPS Kit ($29)**: [Download on Payhip](https://payhip.com/b/5nHsP)

---

## Why We Built StackMeter

Most SaaS pricing pages hide the real cost levers until month 3:
- **Per-task automation multipliers**: A 10-step Zap running 2,500 times/month burns **25,000 tasks** ($300–$448/mo on Zapier vs **$5.99/mo** on self-hosted n8n KVM VPS).
- **Newsletter revenue cuts**: Substack's "free" platform takes **10% forever** ($2,400/yr at $2,000/mo subscription revenue) vs flat-fee beehiiv ($43/mo, 0% cut).
- **Extra seat & bandwidth taxes**: $45–$50/seat SEO add-ons and $150/TB frontend bandwidth overages.

Every StackMeter calculator models **primary volume + seats/revenue + annual discount toggles** completely client-side with zero signup walls.

---

## Free Open-Source n8n Blueprints Included in This Repo

Inside [`free-blueprints/`](./free-blueprints), grab 3 importable production n8n `.json` workflows with built-in `Error Trigger` dead-letter alerts:
1. **`01-competitor-pricing-change-sentinel.json`** — Daily competitor pricing monitor + SHA-256 diff + GPT-4o-mini structured tier extractor.
2. **`02-hmac-webhook-router-dead-letter-queue.json`** — Cryptographic SHA-256 HMAC webhook router with 3x exponential retries.
3. **`12-affiliate-link-uptime-commission-guardian.json`** — Every-6-hour landing page & affiliate redirect health monitor.

Need B2B lead ICP scoring, autonomous newsletter curation, RAG doc chunking, 5-platform social repurposing, API spend circuit breakers, and our auto-pruning PostgreSQL 16 Docker Compose kit? Grab the **[AgentOps Vault Pro (12 Workflows)](https://payhip.com/b/5nHsP)**.

---

## Local Build & Zero-Cost Deployment

```bash
# Regenerate all 169+ static HTML pages, sitemap.xml, and Payhip Vault ZIP
npm run build

# Audit monetization links & workflow JSON integrity
npm run audit:links
```
