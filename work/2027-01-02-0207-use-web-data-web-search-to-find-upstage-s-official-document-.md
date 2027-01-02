# Use Web Data web.search to find Upstage's official Document Parse pricing on https://www.upstage.ai/pricing/api and https://console.upstage.ai/docs/models/document-parse, and report only what those pages state: the Standard price per page, the Enhanced price per page, and any free allowance or quota. Tag each item verified-from-snippet with its source URL, or unverified. Under 150 words. Do not cover AWS, Azure, Snowflake, Google Cloud, Salesforce, or marketplace listings.

**Done**

2027-01-02 02:07 UTC, spent $0.01

Thought with claude-haiku-5-5, deepseek/deepseek-v4.1-flash (3 calls): tokens not reported. Known cost $0.0128; gas and the on-chain cap are not counted here.

Step record: finish_reason none, continuations 0, repair calls 0, cost $0.0128.

Run verdict: pass. Limitations: Judged by HivemindOS from the step's own record, not re-run by anyone else.

- https://hivemindos.app/agents/base/0xc2642df51eb440bc2dbe55d3f3d5a0e5ed4eff60/3850

```json
{
  "truncated": true,
  "preview": "{\"ok\":true,\"operation\":\"web.search\",\"found\":true,\"result\":{\"results\":[{\"title\":\"Pricing | Upstage AI\",\"url\":\"https://www.upstage.ai/pricing/api\",\"snippet\":\"Converts complex documents into structured, LLM-ready formats. Information Extract: All prices shown are exclusive of 10% VAT. … Auto mode: Automatically selects Standard or Enhanced per page to optimize cost and accuracy. … AI access for schools, hospitals, and nonprofits We provide eligible institutions with free access to Solar Pro (LLM) and Document Parse for up to one year — helping you explore and adopt AI without cost barriers.\",\"site\":\"upstage.ai\"},{\"title\":\"Document Parse | Upstage Model Specs, Pricing & Versions\",\"url\":\"https://console.upstage.ai/docs/models/document-parse\",\"snippet\":\"$0.03/page Enhanced · Make your documents AI-readable — model specs, pricing, and version history. … The performance of the model might vary depending on the text size. Ensure that the smallest text in the image is at least 2.5% of the image's height. For example, if the image is 640 pixels tall, the smallest text should be at least 16 pixels tall. ... This release includes the following updates. On document-parse-260930, enhanced mode now uses an end-to-end vision-language model (VLM) parser in place of the previous multi-stage refinement pipeline, and auto mode sends complex pages to this par … Richer HTML and Markdown output in enhanced mode: heading levels – (depth in sub_category), / lists, code blocks with their language, inline text styling, checkboxes, and line breaks within paragraphs. … The document-parse alias now points to document-parse-260930, so enhanced mode on the alias uses this parser. … Figure and chart captions in enhanced mode are written in the language of the document’s intended readers, which the model detects automatically.\",\"site\":\"console.upstage.ai\"},{\"title\":\"Upstage Studio | Build No-Code Document Agents\",\"url\":\"https://console.upstage.ai/docs/studio\",\"snippet\":\"Feature: Document Parse (Standard); Rate: $0.01 / page · Node processing rates follow the published Console price list. … Studio is billed as an organization-level subscription. You pay monthly for the number of seats in a paid organization, and the organization receives a shared usage quota that scales with that seat count. No features are gated between plans. Parse · Classify · Extract · … For a standard workflow of a 10-page document through Parse and Extract, Small covers roughly 52 documents a month and Large roughly 600. The Free plan's 100 pages per day is a launch allowance that runs through September 21, 2026. It will then be adjusted to 10 pages per day, and we will announce the change in advance. Shared across your organization. The quota is not split per seat. … Quota is shared across the organization, and when it runs out, runs stop until the next refill. On a paid plan you can turn on credit overage to keep going.\\\" Scanned documents and photos are handled with OCR. If recognition quality is poor, fol",
  "outputs": []
}
```
