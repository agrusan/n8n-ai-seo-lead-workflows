# Production n8n Workflows: AI, SEO, CrUX Traffic, RAG & Crypto

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)
[![Developer Portal](https://img.shields.io/badge/Portal-aidet.pro%2Fapis-0055da.svg)](https://aidet.pro/apis/)

5 ready-to-import **n8n** workflow templates powered by live RapidAPI endpoints (all include a Free tier — no credit card needed to start testing).

## Included Workflows

| File | Workflow | APIs Used |
|---|---|---|
| `workflows/01-lead-enrichment-seo-traffic-email.json` | **Lead Enrichment (SEO + CrUX Traffic + Email)** | [SEO Extractor](https://rapidapi.com/aaggrruu/api/website-seo-meta-schema-extractor), [CrUX Traffic](https://rapidapi.com/aaggrruu/api/website-traffic-crux-rank-estimator), [Email Validator](https://rapidapi.com/aaggrruu/api/email-domain-deliverability-validator1) |
| `workflows/02-ai-content-moderation-pipeline.json` | **AI Content Moderation Pipeline** | [AI Content & Audio Detector](https://rapidapi.com/aaggrruu/api/ai-content-image-audio-detector) |
| `workflows/03-rag-webpage-to-markdown-chunker.json` | **RAG Webpage Ingestion & Chunking** | [Webpage to Clean Markdown & LLM Reader](https://rapidapi.com/aaggrruu/api/webpage-to-clean-markdown-llm-reader) |
| `workflows/04-competitor-traffic-seo-monitor.json` | **Weekly Competitor CrUX Traffic Monitor** | [Website Traffic & CrUX Rank Estimator](https://rapidapi.com/aaggrruu/api/website-traffic-crux-rank-estimator) |
| `workflows/05-crypto-qr-and-wallet-verifier.json` | **Crypto Wallet Validator & Payment QR** | [Crypto Toolkit](https://rapidapi.com/aaggrruu/api/crypto-address-validator-hash-jwt-toolkit), [Pro QR Generator](https://rapidapi.com/aaggrruu/api/pro-qr-code-generator-url-crypto-telegram-wifi) |

## Setup in 60 Seconds

1. In n8n, open **Workflows → Import from File** and select any JSON from `workflows/`.
2. Subscribe to the Free plan on the linked RapidAPI pages above and copy your `X-RapidAPI-Key`.
3. Paste your key into the `rapidapi_key` field in the workflow's input node and click **Execute workflow**.

> More REST APIs, OpenAPI 3.0 schemas, Python & Node.js examples: **[aidet.pro/apis](https://aidet.pro/apis/)** · **[awesome-dev-ai-apis](https://github.com/agrusan/awesome-dev-ai-apis)**
