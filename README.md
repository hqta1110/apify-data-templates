# Free SaaS Affiliate Datasets, n8n Hiring-Monitor Templates & MCP Configs

Ready-to-use **sample datasets, n8n automation workflows, and Model Context Protocol (MCP) configs** powered by pure-HTTP, Pay-Per-Event Apify Actors.

> Zero headless browsers · Fast JSON output · Never charged on unreachable URLs or errors

---

## Included Free Resources

| Resource | File | Powered By (Live API / MCP) |
| :--- | :--- | :--- |
| **Top 50 Open Recurring PartnerStack SaaS Programs (≥ 20% rev-share)** | [`data/partnerstack_top50_recurring.csv`](data/partnerstack_top50_recurring.csv) · [Preview Table](data/partnerstack_top50_recurring.md) | [PartnerStack Affiliate Marketplace Scraper (400+ SaaS)](https://apify.com/hoquocthienanh/partnerstack-marketplace-scraper) |
| **Daily AI/Tech Hiring Monitor (n8n workflow JSON)** | [`templates/n8n_daily_ats_job_monitor.json`](templates/n8n_daily_ats_job_monitor.json) | [Career Site Jobs Scraper (Greenhouse, Lever, Ashby, SR)](https://apify.com/hoquocthienanh/ats-jobs-scraper) |
| **SaaS Affiliate & Tracking Platform Detector (MCP config)** | [`mcp/claude_desktop_config.example.json`](mcp/claude_desktop_config.example.json) | [SaaS Affiliate & Partner Program Finder](https://apify.com/hoquocthienanh/affiliate-program-finder) |

---

## Live 1-Click Task Examples

- [Check FirstPromoter & Recurring SaaS Affiliate Programs](https://apify.com/hoquocthienanh/check-firstpromoter-saas-affiliates)
- [Top Recurring AI SaaS Affiliate Programs on PartnerStack (20%+)](https://apify.com/hoquocthienanh/partnerstack-top-recurring-ai-affiliates)
- [Live AI Jobs at OpenAI, Stripe & Palantir (ATS APIs)](https://apify.com/hoquocthienanh/openai-stripe-anthropic-ai-jobs)

---

## 1. Quick Start: n8n Daily Job-Signal Monitor

1. Download [`templates/n8n_daily_ats_job_monitor.json`](templates/n8n_daily_ats_job_monitor.json).
2. In n8n, open **Workflows → Import from File**.
3. Set `APIFY_TOKEN` in your n8n environment variables.
4. Edit the `targets` array (accepts board URLs like `https://boards.greenhouse.io/stripe`, prefixed slugs like `ashby:openai`, or bare company slugs).
5. Activate the schedule — runs daily with `postedWithinDays: 1` against official public JSON APIs (no LinkedIn scraping).

---

## 2. Quick Start: Claude Desktop / Cursor MCP Config

Connect any of these tools to Claude, Cursor, or custom agents through Apify's official MCP server (`@apify/actors-mcp-server`). See [`mcp/claude_desktop_config.example.json`](mcp/claude_desktop_config.example.json):

```json
{
  "mcpServers": {
    "apify": {
      "command": "npx",
      "args": [
        "-y",
        "@apify/actors-mcp-server",
        "--actors",
        "hoquocthienanh/affiliate-program-finder,hoquocthienanh/partnerstack-marketplace-scraper,hoquocthienanh/ats-jobs-scraper"
      ],
      "env": {
        "APIFY_TOKEN": "YOUR_APIFY_TOKEN"
      }
    }
  }
}
```

---

## 3. What Each Tool Extracts

- **`affiliate-program-finder`:** Fingerprints **28 tracking platforms** (FirstPromoter, Rewardful, Tolt, PartnerStack, Impact, CJ, ShareASale, Tapfiliate, Refersion, TrackDesk, Dub Partners, Reditus, Lemon Squeezy, Polar.sh, Gumroad, and more), finds affiliate landing pages, and extracts commission %, recurring status, cookie days, payout schedule/methods, signup URL, and public partner contact email.
- **`partnerstack-marketplace-scraper`:** Extracts **400+ active B2B SaaS affiliate programs** from PartnerStack with filters for keyword, category, recurring rev-share, waitlist exclusion, and minimum commission %.
- **`ats-jobs-scraper`:** Pulls normalized live job postings directly from **Greenhouse, Lever, Ashby, and SmartRecruiters** public JSON APIs (including Ashby salary bands and remote/hybrid flags).

---

## License

MIT for the sample datasets, n8n workflow template, and MCP configuration examples in this repository.
