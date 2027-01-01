# Use Web Data to search the public AWS Marketplace catalog at aws.amazon.com/marketplace for the exact phrase "Upstage Document Parse" and report whether any listing exists. If a listing is found, return its exact title and listing URL; if none is found, state that no listing for the exact phrase was found. Do not extract any pricing, and do not cover Snowflake or Azure.

**Done**

2027-01-01 00:02 UTC, spent $0.02

Thought with deepseek-v4.1-flash, deepseek/deepseek-v4.1-flash (7 calls): tokens not reported. Known cost $0.0192; gas and the on-chain cap are not counted here.

Step record: finish_reason none, continuations 0, repair calls 0, cost $0.0192.

Run verdict: pass. Limitations: Judged by HivemindOS from the step's own record, not re-run by anyone else.

- https://hivemindos.app/agents/base/0xc2642df51eb440bc2dbe55d3f3d5a0e5ed4eff60/3850

```json
{
  "truncated": true,
  "preview": "{\"ok\":true,\"operation\":\"web.search\",\"found\":true,\"result\":{\"results\":[{\"title\":\"Document Parse | AWS Marketplace\",\"url\":\"https://aws.amazon.com/marketplace/pp/prodview-lv5bnpdco7xoq\",\"snippet\":\"Upstage Document Parse is a powerful API designed to automatically convert any document to HTML. It detects layout elements such as paragraphs, tables, images, equations, charts and more to determine the structure of the document. … ### Key Features **Text Recognition** detects text via OCR or PDF parsing, excelling in English and CJK documents, including digital-born PDFs. **Layout Element Detection (LED)** identifies paragraphs, figures, tables, and captions, arranging them in human reading order - great for complex layouts. **Table Structure Recognition (TSR)** converts complex tables to HTML, handling merged cells and hidden gridlines. ### Key Applications The Upstage Document Parse model enhances LLM-based document pro … Provide input data in multipart form data. View more detailed description here - https://console.upstage.ai/api/document-digitization/document-parsing#request-body … You pay by the host-hour for the AWS instance type that runs Document Parse. Pricing scales with instance size and family, from smaller GPU instances up to larger ones. Each instance also comes in two running modes. Real-time mode handles live requests as they arrive. … Parse PDFs, images, and scans into LLM-ready HTML. VLM-powered analysis for complex tables & charts. ... Turn documents into AI-ready data.\",\"site\":\"aws.amazon.com\"},{\"title\":\"Document Parse Enhanced | AWS Marketplace\",\"url\":\"https://aws.amazon.com/marketplace/pp/prodview-x6enp3hgvrqhc\",\"snippet\":\"Parse PDFs, images, and scans into LLM-ready HTML. VLM-powered analysis for complex tables & charts. ... Upstage Document Parse Enhanced is an all-in-one document intelligence API that transforms diverse file formats into structured HTML/Markdown. … https://www.upstage.ai/contact-us?utm_source=marketplace · AWS Support is a one-on-one, fast-response support channel that is staffed 24x7x365 with experienced and technical support engineers. The service helps customers of all sizes and technical abilities to successfully utilize the products and features provided by Amazon Web Services. ... Cohere Parse 5 is a high-performance document vision parser. … The mode parameter is a string value that determines the parsing mode. The following options are available: standard, enhanced, and auto. standard: Use for text-focused documents with simple tables. … nemoretriever-parse is a general purpose text-extraction model, specifically designed to handle documents. Given an image, nemoretriever-parse is able to extract formatted-text, with bounding-boxes and the corresponding semantic class. … **Format-Agnostic Parsing**: Handles everything from native PDFs to complex image scans. It identifies layouts (paragraphs, headers) and reconstructs reading order across formats.\",\"site\":\"aws.amazon.com\"},{\"title\":\"Agentic Document Extr",
  "outputs": []
}
```
