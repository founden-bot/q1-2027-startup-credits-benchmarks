# What will your software cost after renewal?

Compare the next 12 months of your software bills. Use the [renewal calculator](https://startupperks.co/stack-calculator?mode=renewal&utm_source=q1-benchmarks&utm_medium=github&utm_campaign=founder-resources-2027) to try a different monthly cost, or copy the worksheet below.

## A renewal worksheet for a founder group

Make a copy of this table for each upcoming renewal. Use the same usage and time period on both sides. Leave out unapproved credits. Keep annual amounts in one currency.

| Amount | Current contract | Proposed contract |
| --- | ---: | ---: |
| Subscription for 12 months | | |
| Usage charges for the same workload | | |
| One-time charges due this year, including switching costs | | |
| Credit you can actually use before expiry | | |
| First-year cost, adding the first three rows and subtracting the last | | |

For example, a $50 monthly subscription costs $600 for a year. A $40 alternative with a $90 migration fee costs $570 in year one. The saving is $30. If a credit application is still under review, leave the $30 unchanged.

### Choose a bill

Open the comparison, check which bills are selected and replace the examples with what you pay. The links select a bill type without passing any prices. Keep the actual costs in your own worksheet.

| Software bill | What to check before you switch |
| --- | --- |
| [Accounting, Tax & Incorporation](https://startupperks.co/stack-calculator?mode=renewal&bill=accounting-incorp&utm_source=q1-benchmarks&utm_medium=github&utm_campaign=founder-resources-2027) | Separate one-time filing costs from bookkeeping, annual tax returns and registered agent fees. |
| [Cloud Infrastructure & Hosting](https://startupperks.co/stack-calculator?mode=renewal&bill=cloud-aws&utm_source=q1-benchmarks&utm_medium=github&utm_campaign=founder-resources-2027) | Which services are eligible, when do credits expire, and can you use them before they expire? |
| [CRM, Business Email & Outbound](https://startupperks.co/stack-calculator?mode=renewal&bill=crm-email&utm_source=q1-benchmarks&utm_medium=github&utm_campaign=founder-resources-2027) | Price the same number of contacts, mailboxes and team seats in both plans. |
| [AI Dev Tools, Agents & Model APIs](https://startupperks.co/stack-calculator?mode=renewal&bill=ai-llm&utm_source=q1-benchmarks&utm_medium=github&utm_campaign=founder-resources-2027) | Compare the same workload, including paid requests needed before a bonus applies. |
| [US Payroll & HRIS](https://startupperks.co/stack-calculator?mode=renewal&bill=hr-payroll&utm_source=q1-benchmarks&utm_medium=github&utm_campaign=founder-resources-2027) | Count the monthly base charge, staff fees and extra states separately. |
| [Corporate Cards, Travel & Expense](https://startupperks.co/stack-calculator?mode=renewal&bill=expense-travel&utm_source=q1-benchmarks&utm_medium=github&utm_campaign=founder-resources-2027) | Compare the software fees only. A trip paid for with a card belongs outside this total. |
| [Global EOR & International Contractors](https://startupperks.co/stack-calculator?mode=renewal&bill=global-eor&utm_source=q1-benchmarks&utm_medium=github&utm_campaign=founder-resources-2027) | Check fees per worker by country, currency conversion costs and any minimum term. |
| [E-Signature, PDF & Data Rooms](https://startupperks.co/stack-calculator?mode=renewal&bill=esign-pdf&utm_source=q1-benchmarks&utm_medium=github&utm_campaign=founder-resources-2027) | Compare document sends and signatures as well as seats. |
| [Security, Passwords & Encrypted Suite](https://startupperks.co/stack-calculator?mode=renewal&bill=security-passwords&utm_source=q1-benchmarks&utm_medium=github&utm_campaign=founder-resources-2027) | Check how many users and shared vaults you need after the trial. |
| [SOC 2 Compliance & B2B Auth](https://startupperks.co/stack-calculator?mode=renewal&bill=compliance-auth&utm_source=q1-benchmarks&utm_medium=github&utm_campaign=founder-resources-2027) | Separate audit fees from the software subscription. Request both quotes. |

### Keep your founder portal up to date

The [public feed](https://startupperks.co/api/feeds/q1-2027-stacks) lists each bill, its calculator link and the matching offer IDs. Use those IDs to look up requirements in the matching category. No account or API key is needed. This example creates a list of links using the current feed. Readers enter their own amounts on StartupPerks.

```html
<nav aria-label="Compare software bills">
  <a href="https://startupperks.co/stack-calculator?mode=renewal&amp;utm_source=q1-benchmarks&amp;utm_medium=embed">Compare bills on StartupPerks</a>
  <ul id="startup-bills"></ul>
</nav>
<script type="module">
  const site = "https://startupperks.co"
  const list = document.getElementById("startup-bills")
  try {
    const response = await fetch(site + "/api/feeds/q1-2027-stacks", { credentials: "omit" })
    if (!response.ok) throw new Error("Feed unavailable")
    const { renewal_tracks } = await response.json()
    for (const bill of renewal_tracks) {
      if (!bill.recommended_offers.length) continue
      const link = document.createElement("a")
      const url = new URL("/stack-calculator", site)
      url.search = new URLSearchParams({
        mode: "renewal", bill: bill.id, utm_source: "q1-benchmarks",
        utm_medium: "embed", utm_campaign: "founder-resources-2027"
      })
      link.href = url.href
      link.textContent = bill.label
      list.appendChild(document.createElement("li")).append(link)
    }
  } catch {
    // The main comparison link still works without the feed.
  }
</script>
```

The tables below are a December 2026 snapshot. Check the linked program for current prices, restrictions and closing dates.

## Q1 2027 B2B Sales, Hiring & Operations Stack

Verified Q1 2027 offers for B2B go-to-market, outbound sales, business phone systems, hiring, payroll, and contract workflows built to cut annual SaaS renewal bills.

| Category | Program | Verified 2027 Offer | Details |
| --- | --- | --- | --- |
| Payroll, HR & IT | [Rippling](https://startupperks.co/programs/rippling-for-startups-months-free-promo) | Up to 6 months free | Up to 6 months free on unified payroll, HR, and device management. |
| Travel & Expense | [Navan](https://startupperks.co/programs/navan-business-free) | Free for up to 300 employees | Free corporate travel and expense management for up to 300 employees. |
| US Small-Team Payroll | [OnPay](https://startupperks.co/programs/onpay-free-trial) | First month free | First month free on full-service US payroll and W-2/1099 tax filings. |
| B2B Outbound Sales | [Amplemarket](https://startupperks.co/programs/amplemarket-free-trial) | Free trial on every plan | Free trial on every plan for B2B contact data, sequences, and deliverability. |
| CRM & Automation | [Keap](https://startupperks.co/programs/keap-free-trial) | Free trial, no card | Free no-card trial combining CRM, invoicing, and sales pipeline automation. |
| Sales Phone System | [Aircall](https://startupperks.co/programs/aircall-free-trial) | Free trial + 100 AI Voice Agent minutes | Free trial plus 100 AI Voice Agent minutes integrated with your CRM. |
| Applicant Tracking | [Breezy HR](https://startupperks.co/programs/breezy-hr-free-trial) | Free 14-day trial, no card needed | Free 14-day ATS trial with no credit card required. |
| Paid Acquisition Credit | [Reddit Ads](https://startupperks.co/programs/reddit-ads-credit-offer) | $1,000 in ad credit when you spend $1,000 | $1,000 in Reddit Ads credit when your business spends its first $1,000. |
| Vetted Contractors | [Upwork](https://startupperks.co/programs/upwork-business-plus-2-months-free) | 2 months free | 2 months free on Upwork Business Plus for rapid specialist hiring. |
| Inside-Sales CRM | [Close](https://startupperks.co/programs/close-stack20-annual-discount) | Extra 20% off the first year (annual plans) | Extra 20% off the first year on annual plans with code STACK20. |
| Pipeline CRM | [Pipedrive](https://startupperks.co/programs/pipedrive-free-trial) | 30-day free trial (vs. standard 14 days), no card | Extended 30-day partner free trial (vs. standard 14 days), no credit card. |
| Startup Recruiting | [Wolven](https://startupperks.co/programs/wolven-for-startups) | Up to $2,226 (3 months free) | Up to $2,226 value (3 months free) for startups using code STARTUPPERKS. |
| Forms & 1099/W-9 PDFs | [pdfFiller](https://startupperks.co/programs/pdffiller-free-trial) | Free 30-day trial, 180-day refunds | 30-day risk-free Premium trial bundling signNow and fillable IRS tax forms. |
| Cloud Business Phone | [RingCentral](https://startupperks.co/programs/ringcentral-free-trial) | 14-day trial, up to 5 users | 14-day RingEX free trial for up to 5 users with voice, messaging, and video. |

Live interactive table & calculator: https://startupperks.co/collections/q1-2027-b2b-gtm-and-ops | [2027 Stack Savings Calculator](https://startupperks.co/stack-calculator)

*Data from StartupPerks (https://startupperks.co), licensed CC BY 4.0. Some of the links are from our partners. We might earn a commission if you click one.*

## Accounting, tax & incorporation (10 verified offers)

| Provider | Tier | Condition | 2027 Offer | Terms |
| --- | --- | --- | --- | --- |
| [Fondo](https://startupperks.co/programs/fondo-startup-bookkeeping-tax-credits) | direct | Bookkeeping + R&D credit | Paid accounting | [Program](https://startupperks.co/programs/fondo-startup-bookkeeping-tax-credits) |
| [Numeral](https://startupperks.co/programs/numeral-startupperks-20-off) | direct | 20% off 1st year | 20% off registrations and filings (first year) | [Program](https://startupperks.co/programs/numeral-startupperks-20-off) |
| [Dext](https://startupperks.co/programs/dext-free-trial) | direct | Self-serve (14-day trial) | 14-day free trial, no card | [Program](https://startupperks.co/programs/dext-free-trial) |
| [Firstbase](https://startupperks.co/programs/firstbase-free-credits) | spend_required | Needs $299/yr agent | Formation service fee waived. State fees and registered agent costs still apply | [Program](https://startupperks.co/programs/firstbase-free-credits) |
| [doola](https://startupperks.co/programs/doola-us-company-formation) | direct | 30-day bookkeeping trial | 30-day bookkeeping trial | [Program](https://startupperks.co/programs/doola-us-company-formation) |
| [QuickBooks (Intuit)](https://startupperks.co/programs/quickbooks-online-50-off-3-months) | spend_required | Needs 6-mo paid plan | 50% off for 6 months | [Program](https://startupperks.co/programs/quickbooks-online-50-off-3-months) |
| [Tailor Brands](https://startupperks.co/programs/tailor-brands-0-llc-formation) | direct | $0 + state fees | LLC formation from $0 + state fees | [Program](https://startupperks.co/programs/tailor-brands-0-llc-formation) |
| [Harbor Compliance](https://startupperks.co/programs/harbor-compliance-harbor-compliance-filings) | spend_required | $60 off 1st year | $60 off first year | [Program](https://startupperks.co/programs/harbor-compliance-harbor-compliance-filings) |
| [LegalZoom](https://startupperks.co/programs/legalzoom-legalzoom-basic-llc-0) | direct | $0 + state fees | $0 basic LLC formation (plus state fees) | [Program](https://startupperks.co/programs/legalzoom-legalzoom-basic-llc-0) |
| [Clemta](https://startupperks.co/programs/clemta-startupperks-discount) | spend_required | 10% off (STARTUPPERKS) | 10% off (code STARTUPPERKS) | [Program](https://startupperks.co/programs/clemta-startupperks-discount) |

## Cloud & hosting (10 verified offers)

| Provider | Tier | Condition | 2027 Offer | Terms |
| --- | --- | --- | --- | --- |
| [Clowdey](https://startupperks.co/programs/clowdey-aws-credits) | approval | Needs AWS approval | $25K in AWS credits, up to $100K | [Program](https://startupperks.co/programs/clowdey-aws-credits) |
| [Vultr](https://startupperks.co/programs/vultr-digital-startup-program) | approval | Recent Series A to E, six months of cloud invoices and a public reference | Separate migration application for up to $100,000 in credit and up to 35% off | [Program](https://startupperks.co/programs/vultr-digital-startup-program) |
| [Vultr](https://startupperks.co/programs/vultr-new-customer-credit) | direct | One promotion per new account, billing verification required | Up to $300 on select products for up to 30 days. The deposit match is separate | [Program](https://startupperks.co/programs/vultr-new-customer-credit) |
| [UpCloud](https://startupperks.co/programs/upcloud-free-trial-credits) | direct | Self-serve (14-day trial) | $250 free credit for 14 days | [Program](https://startupperks.co/programs/upcloud-free-trial-credits) |
| [Servebolt](https://startupperks.co/programs/servebolt-servebolt-startup-program) | approval | Startup approval (50% off) | 50% off Pro and up for 1 year | [Program](https://startupperks.co/programs/servebolt-servebolt-startup-program) |
| [WordPress.com](https://startupperks.co/programs/wordpress-com-free-plan) | direct | Self-serve free tier | Free plan (1 GB, unlimited pages) | [Program](https://startupperks.co/programs/wordpress-com-free-plan) |
| [Seenode](https://startupperks.co/programs/seenode-free-static-sites-and-trial) | direct | Free static + 7d app trial | Free static sites + 7-day app trial | [Program](https://startupperks.co/programs/seenode-free-static-sites-and-trial) |
| [Cloudways](https://startupperks.co/programs/cloudways-free-trial) | direct | Self-serve (no card) | 3-day free trial, no card | [Program](https://startupperks.co/programs/cloudways-free-trial) |
| [Netlify](https://startupperks.co/programs/netlify-free-plan) | direct | Self-serve | Free plan (300 credits a month) | [Program](https://startupperks.co/programs/netlify-free-plan) |
| [Railway](https://startupperks.co/programs/railway-free-plan) | direct | Self-serve | Free plan ($5/mo credit + free static sites) | [Program](https://startupperks.co/programs/railway-free-plan) |

## CRM, email & outbound (17 verified offers)

| Provider | Tier | Condition | 2027 Offer | Terms |
| --- | --- | --- | --- | --- |
| [Amplemarket](https://startupperks.co/programs/amplemarket-free-trial) | direct | Free trial (all plans) | Free trial on every plan | [Program](https://startupperks.co/programs/amplemarket-free-trial) |
| [Keap](https://startupperks.co/programs/keap-free-trial) | direct | Free trial, no card | Free trial, no card | [Program](https://startupperks.co/programs/keap-free-trial) |
| [Aircall](https://startupperks.co/programs/aircall-free-trial) | direct | Free trial + 100 AI mins | Free trial + 100 AI Voice Agent minutes | [Program](https://startupperks.co/programs/aircall-free-trial) |
| [Reddit Ads](https://startupperks.co/programs/reddit-ads-credit-offer) | spend_required | Needs $1,000 ad spend | $1,000 in ad credit when you spend $1,000 | [Program](https://startupperks.co/programs/reddit-ads-credit-offer) |
| [Trengo](https://startupperks.co/programs/trengo-free-trial) | direct | 7-day trial, no card | 7-day free trial, no card | [Program](https://startupperks.co/programs/trengo-free-trial) |
| [beehiiv](https://startupperks.co/programs/beehiiv-beehiiv-for-startups) | direct | Self-serve (2.5K subs) | Free up to 2,500 subscribers | [Program](https://startupperks.co/programs/beehiiv-beehiiv-for-startups) |
| [Kit (formerly ConvertKit)](https://startupperks.co/programs/kit-free-plan) | direct | Self-serve | Free up to 10,000 subscribers | [Program](https://startupperks.co/programs/kit-free-plan) |
| [folk](https://startupperks.co/programs/folk-folk-for-startups) | approval | Startup discount (30% off) | Up to 30% off (startups, students, NGOs) | [Program](https://startupperks.co/programs/folk-folk-for-startups) |
| [GetResponse](https://startupperks.co/programs/getresponse-free-plan) | direct | Self-serve (500 contacts) | Free plan (500 contacts) | [Program](https://startupperks.co/programs/getresponse-free-plan) |
| [Close](https://startupperks.co/programs/close-stack20-annual-discount) | spend_required | 20% off annual (STACK20) | Extra 20% off the first year (annual plans) | [Program](https://startupperks.co/programs/close-stack20-annual-discount) |
| [Pipedrive](https://startupperks.co/programs/pipedrive-free-trial) | direct | Self-serve (30-day trial) | 30-day free trial (vs. standard 14 days), no card | [Program](https://startupperks.co/programs/pipedrive-free-trial) |
| [ActiveCampaign](https://startupperks.co/programs/activecampaign-free-trial) | direct | 14-day trial, no card | 14-day free trial, no card | [Program](https://startupperks.co/programs/activecampaign-free-trial) |
| [ClickUp](https://startupperks.co/programs/clickup-free-plan) | direct | Self-serve | Free plan (unlimited members) | [Program](https://startupperks.co/programs/clickup-free-plan) |
| [Proton for Business](https://startupperks.co/programs/proton-mail-business-free-trial) | direct | Self-serve (14-day trial) | 14-day free trial + 30-day guarantee | [Program](https://startupperks.co/programs/proton-mail-business-free-trial) |
| [Postmark](https://startupperks.co/programs/postmark-bootstrapper-credit) | approval | Eligibility check | $75 account credit | [Program](https://startupperks.co/programs/postmark-bootstrapper-credit) |
| [RingCentral](https://startupperks.co/programs/ringcentral-free-trial) | direct | 14-day RingEX trial | 14-day trial, up to 5 users | [Program](https://startupperks.co/programs/ringcentral-free-trial) |
| [Fastmail](https://startupperks.co/programs/fastmail-free-trial) | direct | 30d trial + 10% off yr 1 | 30-day free trial | [Program](https://startupperks.co/programs/fastmail-free-trial) |

## AI dev tools & model APIs (15 verified offers)

| Provider | Tier | Condition | 2027 Offer | Terms |
| --- | --- | --- | --- | --- |
| [Botpress](https://startupperks.co/programs/botpress-free-plan) | direct | Self-serve free tier | Free: 100 conversations, 3 agents | [Program](https://startupperks.co/programs/botpress-free-plan) |
| [Parallel AI](https://startupperks.co/programs/parallel-ai-free-credits) | direct | Self-serve | 50 free credits, no card | [Program](https://startupperks.co/programs/parallel-ai-free-credits) |
| [Chipp](https://startupperks.co/programs/chipp-free-starter) | direct | Self-serve free tier | $0 starter tier + self-serve AI agents | [Program](https://startupperks.co/programs/chipp-free-starter) |
| [ScraperAPI](https://startupperks.co/programs/scraperapi-scraperapi-free-trial) | direct | Self-serve (1K/mo free) | 1,000 API credits a month | [Program](https://startupperks.co/programs/scraperapi-scraperapi-free-trial) |
| [CustomGPT.ai](https://startupperks.co/programs/customgpt-free-trial) | direct | 7-day Standard trial | 7-day free trial of Standard | [Program](https://startupperks.co/programs/customgpt-free-trial) |
| [Crawlbase](https://startupperks.co/programs/crawlbase-crawlbase-free-requests) | direct | Self-serve (1K-5K free) | 1,000 free credits, up to 5,000 | [Program](https://startupperks.co/programs/crawlbase-crawlbase-free-requests) |
| [SearchApi](https://startupperks.co/programs/searchapi-free-requests) | direct | Self-serve (100 free) | 100 free requests | [Program](https://startupperks.co/programs/searchapi-free-requests) |
| [Hyperping](https://startupperks.co/programs/hyperping-free-plan) | direct | Self-serve free tier | Free plan (20 monitors, 1 status page) | [Program](https://startupperks.co/programs/hyperping-free-plan) |
| [BugHerd](https://startupperks.co/programs/bugherd-free-trial) | direct | 7-day trial, no card | 7-day free trial, no card | [Program](https://startupperks.co/programs/bugherd-free-trial) |
| [Base44](https://startupperks.co/programs/base44-free-plan) | direct | Self-serve free tier | 25 free message credits a month | [Program](https://startupperks.co/programs/base44-free-plan) |
| [BytePlus](https://startupperks.co/programs/byteplus-ai-startups-accelerator) | approval | Approval (up to $100K) | Up to $100K cloud coupons, 10B+ LLM tokens | [Program](https://startupperks.co/programs/byteplus-ai-startups-accelerator) |
| [LLM API](https://startupperks.co/programs/llm-api-bonus-credits) | spend_required | Needs $500 top-up | $500 in bonus API credits on first $500+ top-up | [Program](https://startupperks.co/programs/llm-api-bonus-credits) |
| [Novita AI](https://startupperks.co/programs/novita-ai-novita-ai-free-signup-credit) | direct | Self-serve free tier | Free tier (5 concurrent sandboxes) | [Program](https://startupperks.co/programs/novita-ai-novita-ai-free-signup-credit) |
| [Firecrawl](https://startupperks.co/programs/firecrawl-firecrawl-free-plan) | direct | Self-serve (1K/mo free) | 1,000 free credits a month | [Program](https://startupperks.co/programs/firecrawl-firecrawl-free-plan) |
| [Runpod](https://startupperks.co/programs/runpod-referral-bonus-credit) | spend_required | Needs $10 deposit | $5 bonus credit (up to $500) | [Program](https://startupperks.co/programs/runpod-referral-bonus-credit) |

## Banking, payroll & e-sign ops (18 verified offers)

| Provider | Tier | Condition | 2027 Offer | Terms |
| --- | --- | --- | --- | --- |
| [Remote](https://startupperks.co/programs/remote-employer-account) | direct | Self-serve | Free employer account | [Program](https://startupperks.co/programs/remote-employer-account) |
| [Remote](https://startupperks.co/programs/remote-for-startups) | approval | VC / accel. approval | Up to 15% off | [Program](https://startupperks.co/programs/remote-for-startups) |
| [Mercury](https://startupperks.co/programs/mercury-startup-banking-perks-marketplace) | direct | Self-serve (US entity) | Free business banking + partner perks marketplace | [Program](https://startupperks.co/programs/mercury-startup-banking-perks-marketplace) |
| [Deel](https://startupperks.co/programs/deel-startup-program-free-hr-perks-new-customer-credit) | approval | VC ($500K+ raised) | Free U.S. payroll for founders for life | [Program](https://startupperks.co/programs/deel-startup-program-free-hr-perks-new-customer-credit) |
| [Pebl](https://startupperks.co/programs/pebl-global-eor) | direct | Global EOR (185+ countries) | EOR from $399/employee/mo | [Program](https://startupperks.co/programs/pebl-global-eor) |
| [Rippling](https://startupperks.co/programs/rippling-for-startups-months-free-promo) | spend_required | VC + 18-mo contract | Up to 6 months free | [Program](https://startupperks.co/programs/rippling-for-startups-months-free-promo) |
| [Navan](https://startupperks.co/programs/navan-business-free) | direct | Self-serve | Free for up to 300 employees | [Program](https://startupperks.co/programs/navan-business-free) |
| [OnPay](https://startupperks.co/programs/onpay-free-trial) | direct | Self-serve (1st mo free) | First month free | [Program](https://startupperks.co/programs/onpay-free-trial) |
| [Rise](https://startupperks.co/programs/rise-startup-discount) | approval | Startup discount | Startup discount | [Program](https://startupperks.co/programs/rise-startup-discount) |
| [HelpRange](https://startupperks.co/programs/helprange-free-plan-data-room) | direct | Free + 10% off (startupperks) | Free plan + 7-day trial & 10% off yearly / Deal Room Pass | [Program](https://startupperks.co/programs/helprange-free-plan-data-room) |
| [Upwork](https://startupperks.co/programs/upwork-business-plus-2-months-free) | direct | 2 months free | 2 months free | [Program](https://startupperks.co/programs/upwork-business-plus-2-months-free) |
| [Airwallex](https://startupperks.co/programs/airwallex-free-plan) | direct | Check the balance requirement for your region | New US and Canadian customers need a $10,000 balance to keep Explore free after the trial. Otherwise it costs $29 a month | [Program](https://startupperks.co/programs/airwallex-free-plan) |
| [Papermark](https://startupperks.co/programs/papermark-data-rooms-free-trial) | direct | Self-serve (20% off 3 mo) | 7-day Data Rooms trial | [Program](https://startupperks.co/programs/papermark-data-rooms-free-trial) |
| [DocHub](https://startupperks.co/programs/dochub-free-plan) | direct | Self-serve | Free plan + 30-day Pro trial | [Program](https://startupperks.co/programs/dochub-free-plan) |
| [Wolven](https://startupperks.co/programs/wolven-for-startups) | approval | 3 months free (STARTUPPERKS) | Up to $2,226 (3 months free) | [Program](https://startupperks.co/programs/wolven-for-startups) |
| [SignNow](https://startupperks.co/programs/signnow-free-trial) | direct | Self-serve (7-day trial) | 7-day free trial, 250 API invites | [Program](https://startupperks.co/programs/signnow-free-trial) |
| [pdfFiller](https://startupperks.co/programs/pdffiller-free-trial) | direct | Self-serve (30-day trial) | Free 30-day trial, 180-day refunds | [Program](https://startupperks.co/programs/pdffiller-free-trial) |
| [Foxit](https://startupperks.co/programs/foxit-esign-free-trial) | direct | Self-serve (14-day trial) | 14-day free trial | [Program](https://startupperks.co/programs/foxit-esign-free-trial) |

## Security, identity & compliance (6 verified offers)

| Provider | Tier | Condition | 2027 Offer | Terms |
| --- | --- | --- | --- | --- |
| [Mycroft](https://startupperks.co/programs/mycroft-security-compliance-platform) | direct | SOC 2 & security stack | All-in-one SOC 2 & security stack | [Program](https://startupperks.co/programs/mycroft-security-compliance-platform) |
| [NordPass Business](https://startupperks.co/programs/nordpass-business-free-trial) | direct | Self-serve (14-day trial) | 14-day free trial, all features | [Program](https://startupperks.co/programs/nordpass-business-free-trial) |
| [Kinde](https://startupperks.co/programs/kinde-free-plan) | direct | Self-serve (10.5K MAU) | Free up to 10,500 MAU | [Program](https://startupperks.co/programs/kinde-free-plan) |
| [Proton for Business](https://startupperks.co/programs/proton-free-trial) | direct | Self-serve (14-day trial) | 14-day free trial + up to 20% off | [Program](https://startupperks.co/programs/proton-free-trial) |
| [1Password](https://startupperks.co/programs/1password-free-trial) | direct | Self-serve (14-day trial) | 14-day free trial (Business) | [Program](https://startupperks.co/programs/1password-free-trial) |
| [Tresorit](https://startupperks.co/programs/tresorit-free-trial) | direct | Self-serve (14-day trial) | 14-day free trial | [Program](https://startupperks.co/programs/tresorit-free-trial) |

*Data from StartupPerks (https://startupperks.co), licensed CC BY 4.0. Some of the links are from our partners. We might earn a commission if you click one.*
