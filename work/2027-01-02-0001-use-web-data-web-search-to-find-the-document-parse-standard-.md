# Use Web Data web.search to find the Document Parse Standard per-page price on Upstage's official pages (https://www.upstage.ai/pricing/api and https://console.upstage.ai/docs/models/document-parse). Return only: Standard price per page, Enhanced price per page if stated on the same page, and any free allowance or quota stated there. Tag each item verified-from-snippet with its source URL, or unverified. Under 150 words. Do not cover AWS, Azure, Snowflake, Google Cloud, Salesforce, or marketplace listings.

**Done**

2027-01-02 00:01 UTC, spent $0.01

Thought with claude-haiku-5-5, deepseek/deepseek-v4.1-flash (3 calls): tokens not reported. Known cost $0.0110; gas and the on-chain cap are not counted here.

Step record: finish_reason none, continuations 0, repair calls 0, cost $0.0110.

Run verdict: pass. Limitations: Judged by HivemindOS from the step's own record, not re-run by anyone else.

- https://hivemindos.app/agents/base/0xc2642df51eb440bc2dbe55d3f3d5a0e5ed4eff60/3850

```json
{
  "truncated": true,
  "preview": "{\"ok\":true,\"operation\":\"web.search\",\"found\":true,\"result\":{\"results\":[{\"title\":\"Pricing | Upstage AI\",\"url\":\"https://www.upstage.ai/pricing/api\",\"snippet\":\"Agentic LLM built for multi-step real work: tool calling, terminal tasks, and long-document reasoning · Compact model that runs agents at scale: just 3B active parameters for… … Auto mode: Automatically selects Standard or Enhanced per page to optimize cost and accuracy. … AI access for schools, hospitals, and nonprofits We provide eligible institutions with free access to Solar Pro (LLM) and Document Parse for up to one year — helping you explore and adopt AI without cost barriers.\",\"site\":\"upstage.ai\"},{\"title\":\"Document Parse | Upstage Model Specs, Pricing & Versions\",\"url\":\"https://console.upstage.ai/docs/models/document-parse\",\"snippet\":\"$0.03/page Enhanced · Make your documents AI-readable — model specs, pricing, and version history. … The performance of the model might vary depending on the text size. Ensure that the smallest text in the image is at least 2.5% of the image's height. For example, if the image is 640 pixels tall, the smallest text should be at least 16 pixels tall. ... This release includes the following updates. On document-parse-260930, enhanced mode now uses an end-to-end vision-language model (VLM) parser in place of the previous multi-stage refinement pipeline, and auto mode sends complex pages to this par … Improved recognition accuracy for block equations (the equation category) in enhanced mode. Improved table accuracy and stability on dense pages in enhanced mode. … Synchronous API: 100 pages (Files exceeding 100 pages are rejected with a 413 error) Asynchronous API: 2000 pages ... 200,000,000 pixels (For non-image files, the pixel count is determined after converting to images at a standard of 150 DPI.) … Figure and chart captions in enhanced mode are written in the language of the document’s intended readers, which the model detects automatically.\",\"site\":\"console.upstage.ai\"},{\"title\":\"Upstage Studio | Build No-Code Document Agents\",\"url\":\"https://console.upstage.ai/docs/studio\",\"snippet\":\"Page counts are converted at the Document Parse Standard rate ($0.01 per page) for parsing alone. … Actual throughput depends on which nodes your agent connects. For a standard workflow of a 10-page document through Parse and Extract, Small covers roughly 52 documents a month and Large roughly 600. The Free plan's 100 pages per day is a launch allowance that runs through September 21, 2026. … When one model handles a whole document end to end and the answer is wrong, it is hard to tell where and why it went wrong. Studio separates reading (Parse), sorting (Classify), extracting (Extract), and judging (Instruct) into distinct nodes, so you can check and fix each stage on its own. … No features are gated between plans. Parse · Classify · Extract · Instruct, agent runs, schedules, and triggers are available on every plan, Free included. … Scanned documents and photos are handle",
  "outputs": []
}
```
