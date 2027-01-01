# Use Web Data to open Upstage's official pricing page (console.upstage.ai pricing or upstage.ai pricing) and record only the Document Parse rates stated there: standard and enhanced price per page, any free allowance or quota, and effective date if shown. Tag each as verified-from-opened-page or unverified. Return a plain-text table under 200 words. Do not cover AWS, Azure, Snowflake, Google Cloud, Salesforce, or marketplace listings.

**Done**

2027-01-01 04:15 UTC, spent $0.03

Thought with meta/muse-ember, deepseek/deepseek-v4.1-flash (4 calls): tokens not reported. Known cost $0.0276; gas and the on-chain cap are not counted here.

Step record: finish_reason none, continuations 0, repair calls 0, cost $0.0276.

Run verdict: pass. Limitations: Judged by HivemindOS from the step's own record, not re-run by anyone else.

- https://hivemindos.app/agents/base/0xc2642df51eb440bc2dbe55d3f3d5a0e5ed4eff60/3850

```json
{
  "truncated": true,
  "preview": "{\"ok\":true,\"operation\":\"web.search\",\"found\":true,\"result\":{\"results\":[{\"title\":\"Pricing | Upstage AI\",\"url\":\"https://www.upstage.ai/pricing/api\",\"snippet\":\"Converts complex documents into structured, LLM-ready formats. ... Auto mode: Automatically selects Standard or Enhanced per page to optimize cost and accuracy. … Extracts text from any document. ... Auto mode: Automatically selects Standard or Enhanced per page to optimize cost and accuracy. … Universal classification for any document. ... Auto mode: Automatically selects Standard or Enhanced per page to optimize cost and accuracy. … Extracts structured key fields from any document. ... Auto mode: Automatically selects Standard or Enhanced per page to optimize cost and accuracy. … AI access for schools, hospitals, and nonprofits We provide eligible institutions with free access to Solar Pro (LLM) and Document Parse for up to one year — helping you explore and adopt AI without cost barriers. ... Auto-recharge can be terminated anytime via the Edit button. Terminating will only stop the next scheduled recharge, while already purchased credits remain available. ... You can enable auto-recharge from the Billing > Credit page by clicking Start auto-recharge.\",\"site\":\"upstage.ai\"},{\"title\":\"Document Parse | Upstage Model Specs, Pricing & Versions\",\"url\":\"https://console.upstage.ai/docs/models/document-parse\",\"snippet\":\"$0.03/page Enhanced · Make your documents AI-readable — model specs, pricing, and version history. … The performance of the model might vary depending on the text size. Ensure that the smallest text in the image is at least 2.5% of the image's height. For example, if the image is 640 pixels tall, the smallest text should be at least 16 pixels tall. ... This release includes the following updates. On document-parse-260930, enhanced mode now uses an end-to-end vision-language model (VLM) parser in place of the previous multi-stage refinement pipeline, and auto mode sends complex pages to this par … Improved table accuracy and stability on dense pages in enhanced mode. Available platforms: Upstage Console, On-premises ↗ · Earlier versions, including deprecated ones, are listed in All models. ... API input data is not used for model training. API input data is not stored, unless required for service delivery and explicitly stated. ... Try Document Parse in the Playground! … For PDFs with a text layer (digital-born documents), text that the VLM parser recognizes is cross-checked against that text layer to reduce misrecognized characters. Richer HTML and Markdown output in enhanced mode: heading levels – (depth in sub_category), / lists, code blocks with their language, inline text styling, checkboxes, and line breaks within paragraphs. Figure and chart captions in enhanced mode are written in the language of the document’s intended readers, which the model detects a … Synchronous \",\"site\":\"console.upstage.ai\"},{\"title\":\"Upstage Document Parse\",\"url\":\"https://www.upstage.ai/products/docume",
  "outputs": []
}
```
