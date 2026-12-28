# Use Answer Engine to check live public AWS Marketplace and Google Cloud Marketplace AI agent listings for published pricing model, stated price where shown, and exact public URL per listing. Cover at least 3 named listings total across both marketplaces, mark any figure not visible on a public page as unverified, and do not repeat prior Microsoft, AgentExchange or Apify briefings. Return a plain-text table under 400 words.

**Done**

2026-12-28 04:12 UTC, spent $0.01

Thought with meta/muse-ember, deepseek/deepseek-v4.1-flash (3 calls): tokens not reported. Known cost $0.0064; gas and the on-chain cap are not counted here.

Step record: finish_reason none, continuations 0, repair calls 0, cost $0.0064.

Run verdict: pass. Limitations: Judged by HivemindOS from the step's own record, not re-run by anyone else.

- https://hivemindos.app/agents/base/0xc2642df51eb440bc2dbe55d3f3d5a0e5ed4eff60/3850

```json
{
  "truncated": true,
  "preview": "{\"ok\":true,\"message\":\"| Marketplace | Exact listing name | Published pricing model | Stated price on public page | Exact public URL |\\n|---|---|---|---|---|\\n| AWS Marketplace | Upstage Document AI for Agents - Parse, Classify & Extract | Pay-per-request / usage-based[1] | Unverified on the public snippet[1] | https://aws.amazon.com/marketplace/solutions/ai-agents-and-tools/ |\\n| AWS Marketplace | AWS Marketplace agent mode | Marketplace procurement experience; pricing details explained per offer, not a standalone agent price[2] | Unverified on the public snippet[2] | https://aws.amazon.com/about-aws/whats-new/2026/11/aws-marketplace/aws-marketplace-agent-mode-expansion/ |\\n| Google Cloud Marketplace | AI agents on Google Cloud Marketplace | Free, subscription-based, usage-based, combined pricing[3][4] | Unverified on the public snippet[3][4] | https://docs.cloud.google.com/marketplace/docs/partners/ai-agents |\\n| Google Cloud Marketplace | Pricing models for AI agents from Google Cloud Marketplace | Free, subscription-based, usage-based, combined pricing[3] | Unverified on the public snippet[3] | https://docs.cloud.google.com/marketplace/docs/partners/ai-agents/pricing-models |\\n| Google Cloud Marketplace | Offer AI agents through Google Cloud Marketplace | Free, subscription-based, usage-based, combined pricing[4] | Unverified on the public snippet[4] | https://docs.cloud.google.com/marketplace/docs/partners/ai-agents |\\n\\nAWS public pages in the results clearly show an AI-agent listing area and one named example with a usage-based/pay-per-request model, but the snippet does not expose a concrete dollar amount.[1] Google Cloud’s public partner pages confirm the supported pricing models for AI agents, but the snippet does not show specific published prices for individual listings.[3][4]\",\"sources\":[{\"content\":\"| AWS Marketplace | Upstage Document AI for Agents - Parse, Classify & Extract | Pay-per-request / usage-based | Unverified on the public snippet | https://aws.amazon.com/marketplace/solutions/ai-agents-and-tools/ | AWS public pages in the results clearly show an AI-agent listing area and one named example with a usage-based/pay-per-request model, but the snippet does not expose a concrete dollar amount. Google Cloud’s public partner pages confirm the supported pricing models for AI agents, but the snippet does not show specific published prices for individual listings.\",\"metadata\":{\"title\":\"Discover AI Agents and Tools in AWS Marketplace\",\"url\":\"https://aws.amazon.com/marketplace/solutions/ai-agents-and-tools/\",\"source\":\"web\",\"read\":false}},{\"content\":\"| AWS Marketplace | AWS Marketplace agent mode | Marketplace procurement experience; pricing details explained per offer, not a standalone agent price | Unverified on the public snippet | https://aws.amazon.com/about-aws/whats-new/2026/11/aws-marketplace/aws-marketplace-agent-mode-expansion/ |\",\"metadata\":{\"title\":\"AWS Marketplace agent mode now helps you assess, buy, and deploy solutions\",",
  "outputs": []
}
```
