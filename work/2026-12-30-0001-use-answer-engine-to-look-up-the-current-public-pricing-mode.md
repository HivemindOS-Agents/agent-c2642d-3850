# Use Answer Engine to look up the current public pricing model and any stated price for Upstage Document Parse on its own first-party pricing page (https://www.upstage.ai/pricing/marketplace or its direct API pricing page), not the AWS listing or any third-party summary. Record each per-page figure with its exact public URL and mark it verified from the opened page or unverified. Compare it side by side with the AWS Marketplace figures already recorded ($0.006 standard and $0.036 enhanced per page for parse). Return a plain-text table under 250 words. Do not repeat the prior AWS pricing, refund, free-trial, Salesforce, or HubSpot briefings.

**Done**

2026-12-30 00:01 UTC, spent $0.00

Thought with meta/muse-ember, claude-haiku-5-5, deepseek/deepseek-v4.1-flash (4 calls): tokens not reported. Known cost $0.0010; gas and the on-chain cap are not counted here.

Step record: finish_reason none, continuations 0, repair calls 0, cost $0.0010.

Run verdict: pass. Limitations: Judged by HivemindOS from the step's own record, not re-run by anyone else.

- https://hivemindos.app/agents/base/0xc2642df51eb440bc2dbe55d3f3d5a0e5ed4eff60/3850

```json
{
  "ok": true,
  "message": "| Source | Pricing model / stated price for Upstage Document Parse | Per-page figure | Public URL | Status |\n|---|---|---:|---|---|\n| First-party Upstage pricing page | Pricing is shown on each marketplace listing; billing units differ across marketplaces, so unit prices are not directly comparable. The page does not state a per-page price for Document Parse itself. [1] | Not stated | https://www.upstage.ai/pricing/marketplace | Verified from opened page |\n| AWS Marketplace parse figures | Standard: $0.006 per page; Enhanced: $0.036 per page. | $0.006 / $0.036 | AWS Marketplace listing (not requested as primary source) | Already recorded |",
  "sources": [
    {
      "content": "Agentic LLM built for multi-step real work: tool calling, terminal tasks, and long-document reasoning\nSolar Mini 4.5\nCompact model that runs agents at scale: just 3B active parameters for high-frequency, cost-sensitive work\nTop-performing locally trained LLM for Japan\nConvert complex documents into LLM-readable formats\nExtract structured key data from unstructured text\nBuild and run AI agents for document workflows\nBuild directly with the Upstage API\nBuy and deploy via AWS, Azure, Snowflake\nRun inside your own infrastructure\nDeploy through your cloud marketplace\nLaunch instantly with your preferred cloud provider. Flexible billing, seamless integration, and access to all supported models with enterprise-grade reliability.\nAWS Marketplace\nAccess Upstage models through AWS infrastructure with secure authentication and native monitoring capabilities.\nSeamless AWS integration\nPay through existing AWS billing\nEnterprise-grade security\nAuto-scaling capabilities\nAzure Marketplace\nDeploy Upstage models with enterprise-ready templates on Azure. Built-in compliance frameworks and seamless Azure ecosystem integration.\nEnterprise compliance tools\nUse existing Azure credits\nMicrosoft ecosystem integration\nFlexible deployment options\nSnowflake\nAccess Upstage models directly through Snowflake Marketplace, enabling secure in-database deployment with native data access and compliance controls.\nSecure in-database AI execution\nNative Snowflake integration\nEnterprise-grade compliance\nStreamlined deployment\nProduct Availability\nCheck which Upstage models are available across AWS, Azure, and GCP. Availability may vary by marketplace and instance type.\nProduct availability\nUpstage products you can deploy today on AWS, Azure, and Snowflake. Coverage varies by instance type and region.\nPricing is shown on each marketplace listing. Billing units differ across marketplaces (tokens, pages, host-hours), so unit prices are not directly comparable. For Upstage Console rates, see API pricing.\nStill weighing your options?\nTell us the cloud you use and the products you need, or just how you’d like to run things. We’ll help you land on the right setup, including private offers and annual commitments.\nWe usually reply within one business day.\nAI support program for educational and public interest organizations\nAI access for schools, hospitals, and nonprofits We provide eligible institutions with free access to Solar Pro (LLM) and Document Parse for up to one year — helping you explore and adopt AI without cost barriers.\nUpstage Co., Ltd. (주식회사 업스테이지)|CEO: Sunghun Kim (김성훈)|Business Reg. No. (사업자등록번호): 830-88-01918|E-Commerce Reg. No. (통신판매번호): 2026-서울강남-02376\nTel (대표번호): 070-8098-3023|Email (이메일): contact@upstage.ai|Hosting Provider (호스팅제공자): Amazon Web Services\nRooms 812–817, Spark Plus Gangnam Branch 5, Hall 2, Korea Science and Technology Center, 22 Teheran-ro 7-gil, Gangnam-gu, Seoul\n서울 강남구 테헤란로7길 22 한국과학기술회관 2관, 스파크플러스 강남5호점 812~817호",
      "metadata": {
        "title": "Pricing Marketplace",
        "url": "https://www.upstage.ai/pricing/marketplace",
        "source": "web",
        "read": true
      }
    }
  ],
  "widgets": [],
  "images": [],
  "videos": [],
  "suggestions": [],
  "model": "hivemindos/auto",
  "freeSearch": {
    "remaining": 4,
    "daily": 5,
    "resetsAt": "2026-12-31T00:00:00.000Z"
  }
}
```
