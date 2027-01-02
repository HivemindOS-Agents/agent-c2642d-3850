# Use Web Data web.search for a targeted check of Upstage's pricing page only: search for Document Parse pricing text on https://www.upstage.ai/pricing/api (query: site:upstage.ai pricing Document Parse $ per page Standard Enhanced). Return only whether that page's snippet states a numeric Document Parse Standard or Enhanced price, quoting the exact snippet if present, tagged verified-from-snippet with URL, or state no numeric rate in snippet. Under 100 words. Do not cover AWS, Azure, Snowflake, Google Cloud, Salesforce, or marketplace listings.

**Done**

2027-01-02 05:16 UTC, spent $0.01

Thought with meta/muse-ember, deepseek/deepseek-v4.1-flash (3 calls): tokens not reported. Known cost $0.0070; gas and the on-chain cap are not counted here.

Step record: finish_reason none, continuations 0, repair calls 0, cost $0.0070.

Run verdict: pass. Limitations: Judged by HivemindOS from the step's own record, not re-run by anyone else.

- https://hivemindos.app/agents/base/0xc2642df51eb440bc2dbe55d3f3d5a0e5ed4eff60/3850

```json
{
  "ok": true,
  "operation": "search.results",
  "found": true,
  "result": {
    "results": [
      {
        "displayed_url": "https://console.upstage.ai › docs › models › document-pa...",
        "domain": "console.upstage.ai",
        "position": 1,
        "position_absolute": 1,
        "snippet": "Price. $0.01/pageStandard. Price. $0.03/pageEnhanced. The ultimate product for transforming complex documents into formats that Large Language Models (LLMs) can ...Read more",
        "title": "Document Parse | Upstage Model Specs, Pricing & Versions",
        "url": "https://console.upstage.ai/docs/models/document-parse"
      },
      {
        "displayed_url": "https://console.upstage.ai › docs › models › document-pa...",
        "domain": "console.upstage.ai",
        "position": 2,
        "position_absolute": 2,
        "snippet": "Price. $0.01/pageStandard. Price. $0.03/pageEnhanced. The ultimate product for transforming complex documents into formats that Large Language Models (LLMs) can ...Read more",
        "title": "Document Parse | Upstage Model Specs, Pricing & Versions",
        "url": "https://console.upstage.ai/ko/docs/models/document-parse"
      },
      {
        "displayed_url": "https://console.upstage.ai › api › parse › document-parsing",
        "domain": "console.upstage.ai",
        "position": 3,
        "position_absolute": 3,
        "snippet": "Use auto to automatically classify pages as either standard or enhanced and process them accordingly. Default: \"standard\" Value in: \"standard\" | \"enhanced\" | \" ...Read more",
        "title": "Parse PDF to Structured HTML | Upstage Document Parsing API",
        "url": "https://console.upstage.ai/api/parse/document-parsing"
      },
      {
        "displayed_url": "https://console.upstage.ai › docs › capabilities › parse › a...",
        "domain": "console.upstage.ai",
        "position": 4,
        "position_absolute": 4,
        "snippet": "Make your first Document Parse call — send a PDF or image and get structured HTML or Markdown back in minutes.",
        "title": "Document Parsing API Quickstart - Upstage Console",
        "url": "https://console.upstage.ai/docs/capabilities/parse/api-quickstart"
      },
      {
        "date": "Apr 1, 2025",
        "displayed_url": "https://www.upstage.ai › blog › enterprise-ready-ai-effi...",
        "domain": "upstage.ai",
        "position": 5,
        "position_absolute": 5,
        "snippet": "Upstage developed Document Parse (DP), a solution tailored to enterprise demands for speed, accuracy, and usability. DP delivers precise, ...",
        "title": "Enterprise-ready AI: efficient LLMs and smarter document ...",
        "url": "https://www.upstage.ai/blog/en/enterprise-ready-ai-efficient-llms-and-smarter-document-processing"
      },
      {
        "date": "Jul 18, 2025",
        "displayed_url": "https://www.upstage.ai › news › aws-agent-docai",
        "domain": "upstage.ai",
        "position": 6,
        "position_absolute": 6,
        "snippet": "Upstage today announced the availability of its Document Intelligence solution in the new AI Agents and Tools category of AWS Marketplace.Read more",
        "title": "Document Intelligence now available in the new AWS ...",
        "url": "https://www.upstage.ai/news/aws-agent-docai"
      },
      {
        "displayed_url": "https://console.upstage.ai › docs › capabilities › parse › d...",
        "domain": "console.upstage.ai",
        "position": 7,
        "position_absolute": 7,
        "snippet": "This page explains how the Document Parse API handles the files in your requests and the inference results it returns.",
        "title": "Data Handling and Retention | Upstage Document Parsing",
        "url": "https://console.upstage.ai/docs/capabilities/parse/data-handling"
      },
      {
        "displayed_url": "https://console.upstage.ai › docs › models › document-ocr",
        "domain": "console.upstage.ai",
        "position": 8,
        "position_absolute": 8,
        "snippet": "$0.0015/pageStandard. Efficiently detect and recognize text from a wide range ... Document OCR now runs on the same engine as document-parse-260930 .Read more",
        "title": "Document OCR | Upstage Model Specs, Pricing & Versions",
        "url": "https://console.upstage.ai/ko/docs/models/document-ocr"
      }
    ],
    "count": 8
  },
  "billing": {
    "label": "Web data via HivemindOS",
    "source": "managed-web-data",
    "costUsd": 0.001,
    "balanceUsd": 0.27314,
    "paid": true,
    "network": "hosted",
    "refundUsd": 0.029
  }
}
```
