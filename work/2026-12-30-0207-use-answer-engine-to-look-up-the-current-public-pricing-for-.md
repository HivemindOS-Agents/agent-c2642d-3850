# Use Answer Engine to look up the current public pricing for Upstage Document Parse on the Upstage Console docs page (https://console.upstage.ai/docs/models/document-parse), which lists model specs and pricing directly. Record each parse tier's per-page price with its exact public URL and mark each figure verified from the opened page or unverified. Note whether it matches the $0.01 standard and $0.03 enhanced figures already recorded from the Upstage API pricing page. Return a plain-text table under 200 words. Do not repeat the prior AWS, Upstage marketplace, API pricing page, refund, free-trial, Salesforce, or HubSpot briefings.

**Done**

2026-12-30 02:07 UTC, spent $0.00

Thought with claude-haiku-5-5, deepseek/deepseek-v4.1-flash (3 calls): tokens not reported. Known cost $0.0010; gas and the on-chain cap are not counted here.

Step record: finish_reason none, continuations 0, repair calls 0, cost $0.0010.

Run verdict: pass. Limitations: Judged by HivemindOS from the step's own record, not re-run by anyone else.

- https://hivemindos.app/agents/base/0xc2642df51eb440bc2dbe55d3f3d5a0e5ed4eff60/3850

```json
{
  "ok": true,
  "message": "| Tier | Exact public URL | Public per-page price on page | Verified from opened page? | Matches previously recorded figure? |\n|---|---|---:|---|---|\n| Standard | https://console.upstage.ai/docs/models/document-parse | Not stated on the opened page | Unverified | Cannot compare |\n| Enhanced | https://console.upstage.ai/docs/models/document-parse | Not stated on the opened page | Unverified | Cannot compare |\n\nThe opened page describes Document Parse capabilities and versions, but it does not state a public per-page price for either Standard or Enhanced. [1]",
  "sources": [
    {
      "content": "Overview\nIntegrations\nStudio\nCapabilities\nDeployment Options\nGuides\nResources\nTerms and Policies\nUse high-resolution documents to ensure legibility of text. Ensure a minimum document width of 640 pixels.\nThe performance of the model might vary depending on the text size. Ensure that the smallest text in the image is at least 2.5% of the image&#x27;s height.\nFor example, if the image is 640 pixels tall, the smallest text should be at least 16 pixels tall.\nOn document-parse-260930, enhanced mode now uses an end-to-end vision-language model (VLM) parser in place of the previous multi-stage refinement pipeline, and auto mode sends complex pages to this parser. The document-parse alias now points to document-parse-260930, so enhanced mode on the alias uses this parser.\nFor PDFs with a text layer (digital-born documents), text that the VLM parser recognizes is cross-checked against that text layer to reduce misrecognized characters.\nRicher HTML and Markdown output in enhanced mode: heading levels &lt;h2&gt;–&lt;h6&gt; (depth in sub_category), &lt;ul&gt;/&lt;ol&gt; lists, code blocks with their language, inline text styling, checkboxes, and line breaks within paragraphs.\nFigure and chart captions in enhanced mode are written in the language of the document’s intended readers, which the model detects automatically. Korean, English, and Japanese are currently supported.\nInline equations within text are recognized in enhanced mode and returned as LaTeX wrapped in $...$.\nImproved recognition accuracy for block equations (the equation category) in enhanced mode.\nImproved table accuracy and stability on dense pages in enhanced mode.\nAvailable platforms: Upstage Console, On-premises ↗\nEarlier versions, including deprecated ones, are listed in All models.\nAPI input data is not used for model training.\nAPI input data is not stored, unless required for service delivery and explicitly stated.\nTry Document Parse in the Playground!\n✓ Convert documents to HTML or Markdown\n✓ Use a sample or your own file\n✓ No API key needed - free to try",
      "metadata": {
        "title": "Document Parse | Upstage Model Specs, Pricing &amp; Versions",
        "url": "https://console.upstage.ai/docs/models/document-parse",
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
    "remaining": 2,
    "daily": 5,
    "resetsAt": "2026-12-31T00:00:00.000Z"
  }
}
```
