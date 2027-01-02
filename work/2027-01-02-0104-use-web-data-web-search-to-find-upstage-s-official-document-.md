# Use Web Data web.search to find Upstage's official Document Parse Standard-mode price per page on https://www.upstage.ai/pricing/api and https://console.upstage.ai/docs/models/document-parse. Return only: Standard price per page, Enhanced price per page if stated on the same page, and any free allowance or quota stated there. Tag each item verified-from-snippet with its source URL, or unverified. Under 150 words. Do not cover AWS, Azure, Snowflake, Google Cloud, Salesforce, or marketplace listings.

**Done**

2027-01-02 01:04 UTC, spent $0.01

Thought with claude-haiku-5-5, deepseek/deepseek-v4.1-flash (3 calls): tokens not reported. Known cost $0.0110; gas and the on-chain cap are not counted here.

Step record: finish_reason none, continuations 0, repair calls 0, cost $0.0110.

Run verdict: pass. Limitations: Judged by HivemindOS from the step's own record, not re-run by anyone else.

- https://hivemindos.app/agents/base/0xc2642df51eb440bc2dbe55d3f3d5a0e5ed4eff60/3850

```json
{
  "truncated": true,
  "preview": "{\"ok\":true,\"operation\":\"web.search\",\"found\":true,\"result\":{\"results\":[{\"title\":\"Pricing | Upstage AI\",\"url\":\"https://www.upstage.ai/pricing/api\",\"snippet\":\"Agentic LLM built for multi-step real work: tool calling, terminal tasks, and long-document reasoning · Compact model that runs agents at scale: just 3B active parameters for… … Auto mode: Automatically selects Standard or Enhanced per page to optimize cost and accuracy. … AI access for schools, hospitals, and nonprofits We provide eligible institutions with free access to Solar Pro (LLM) and Document Parse for up to one year — helping you explore and adopt AI without cost barriers.\",\"site\":\"upstage.ai\"},{\"title\":\"Upstage Studio | Build No-Code Document Agents\",\"url\":\"https://console.upstage.ai/docs/studio\",\"snippet\":\"Feature: Document Parse (Standard); Rate: $0.01 / page · For a standard workflow of a 10-page document through Parse and Extract, Small covers roughly… … For a standard workflow of a 10-page document through Parse and Extract, Small covers roughly 52 documents a month and Large roughly 600. The Free plan's 100 pages per day is a launch allowance that runs through September 21, 2026. It will then be adjusted to 10 pages per day, and we will announce the change in advance. Shared across your organization. The quota is not split per seat. … Studio is billed as an organization-level subscription. You pay monthly for the number of seats in a paid organization, and the organization receives a shared usage quota that scales with that seat count. No features are gated between plans. Parse · Classify · Extract · … Quota is shared across the organization, and when it runs out, runs stop until the next refill. On a paid plan you can turn on credit overage to keep going.\\\" Scanned documents and photos are handled with OCR. If recognition quality is poor, follow the quality checklist in Parse. … Classify and Instruct do not draw down the quota for node processing during Beta, and we will announce when they move to standard billing. Model usage by Grace conversations and Instruct, however, draws down your organization's quota from September 21, 2026 (UTC), regardless of Beta status.\",\"site\":\"console.upstage.ai\"},{\"title\":\"Document Parse | Upstage Model Specs, Pricing & Versions\",\"url\":\"https://console.upstage.ai/docs/models/document-parse\",\"snippet\":\"$0.03/page Enhanced · Make your documents AI-readable — model specs, pricing, and version history. … Richer HTML and Markdown output in enhanced mode: heading levels – (depth in sub_category), / lists, code blocks with their language, inline text styling, checkboxes, and line breaks within paragraphs. … On document-parse-260930, enhanced mode now uses an end-to-end vision-language model (VLM) parser in place of the previous multi-stage refinement pipeline, and auto mode sends complex pages to this parser. … The document-parse alias now points to document-parse-260930, so enhanced mode on the alias uses this parser. … Figure and chart captions in e",
  "outputs": []
}
```
