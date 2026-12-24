---
layout: docs
header: true
seotitle: Vision OCR LLMs| John Snow Labs
title: Vision OCR LLMs 
permalink: /docs/en/LLMs/vision_llm
key: docs-medical-llm
modify_date: "2026-12-17"
show_nav: true
sidebar:
    nav: medical-llm
---
Task-optimized OCR models are small enough to run on a single GPU inside your own infrastructure, and they cost a fraction of a general-purpose model per page. They target the tasks that document pipelines depend on: grounding every token to a precise bounding box, and turning a page into schema-valid structured output.
At John Snow Labs, we've built a focused pair of OCR models for exactly those tasks.

**Vision OCR LLM** and **Vision OCR Structured LLM** are benchmarked against three leading closed frontier models (Claude Sonnet 5.5, GPT-6 Luna, and Gemini 4 Hydrogen) across table structure, bounding-box grounding, and structured JSON, and measured for speed and cost per page. Closed frontier models should not run on patient records, ours can.
Licensed for on-premise or private cloud deployment, keeps PII and PHI inside your infrastructure, HIPAA-friendly.

### Vision OCR Offering

| Model Name                | Recommended GPU Memory | Max Sequence Length | Max KV-Cache | Tensor Parallel Sizes | Supported Platforms                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| ------------------------- | ---------------------- | ------------------- | ------------ | --------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Vision-OCR-LLM            | ~6 GB                  | 32K                 | 4 GB         | 1, 2, 4               | [On-Premise](https://nlp.johnsnowlabs.com/docs/en/LLMs/on_prem_deploy) <br> [AWS](https://aws.amazon.com/marketplace/pp/prodview-d7un4r7xpiwje) <br> [Azure](https://marketplace.microsoft.com/en-us/product/virtual-machine/johnsnowlabsinc1646051154808.visual_language_ocr_llm?tab=Overview) <br> [Databricks](https://marketplace.databricks.com/details/c90c05de-8957-443d-8e1d-b73358d82b67/John-Snow-Labs_Vision-OCR-LLM) <br> [Snowflake](https://app.snowflake.com/marketplace/listing/GZTYZ4386LJXB/john-snow-labs-vision-ocr-llm) |
| Vision-OCR-Structured-LLM | ~32 GB                 | 128K                | 17 GB        | 1, 2, 4               | [On-Premise](https://nlp.johnsnowlabs.com/docs/en/LLMs/on_prem_deploy) <br> [AWS](https://aws.amazon.com/marketplace/pp/prodview-rrpnzcxjmhtfy) <br> [Azure](https://marketplace.microsoft.com/en-us/product/virtual-machine/johnsnowlabsinc1646051154808.visual_language_ocr_structured_llm?tab=Overview) <br> [Databricks](https://marketplace.databricks.com/details/e5063101-57bb-4523-baa0-48da9cf6d4ab/John-Snow-Labs_Vision-OCR-Structured) <br> [Snowflake](https://app.snowflake.com/marketplace/listing/GZTYZ4386LJXF/john-snow-labs-vision-ocr-structured-llm) |

*Note: bf16 serving, GB = 10⁹ bytes. Recommended GPU Memory covers measured model weights, KV cache at each model's max context (128K for Vision OCR Structured LLM, 32K for Vision OCR LLM), and ~8% activation/runtime overhead, per [DJL's LMI Deployment Guide](https://docs.djl.ai/master/docs/serving/serving/docs/lmi/deployment_guide/instance-type-selection.html). Typical OCR context (~8K) is far smaller — ~19 GB / ~3 GB, single-GPU.*

- **Vision OCR LLM**: *Grounding specialist.* Word-level OCR with precise bounding boxes, single-GPU. [AWS Marketplace](https://aws.amazon.com/marketplace/pp/prodview-d7un4r7xpiwje?sr=0-3&ref_=beagle&applicationId=AWSMPContessa)
- **Vision OCR Structured LLM**: *Structure specialist.* Document to schema-constrained JSON. [AWS Marketplace](https://aws.amazon.com/marketplace/pp/prodview-rrpnzcxjmhtfy?applicationId=AWSMPContessa&ref_=beagle&sr=0-1)

### Introduction

John Snow Labs' Vision OCR models are small and deploy privately on a single GPU. **Vision OCR LLM** posts the highest table-structure score of the models tested (0.797 TEDS-S) and a grounding score (0.938) in line with the frontier models. Self-hosted on one A100, Vision OCR LLM costs $0.09 to $0.13 per 1,000 pages and Vision OCR Structured LLM $0.36, less than every comparison model. All models run inside your firewall, where the closed frontier cannot, ideal for hospitals and clinics where cost, speed, and privacy matter.

### Table Structure Recognition Performance

TEDS-S (structure-only tree-edit-distance similarity) scores table-structure recovery on a complexity-balanced 50-table slice of PubTabNet.

![Table structure recognition · TEDS-S](/en/LLMs/images/table_structure.png)

{:.table-model-big}
| Model | TEDS-S |
|---|---:|
| **Vision OCR LLM** | **0.797** |
| Claude Sonnet 5.5 | 0.766 |
| GPT-6 Luna | 0.734 |
| Gemini 4 Hydrogen | 0.732 |

> **Highest table-structure score, privately.** Vision OCR LLM posts the highest TEDS-S of the models tested (0.797), 3.1 points ahead of the best of the three frontier models (Claude Sonnet 5.5, 0.766), running single-GPU inside your firewall.

*Dataset: PubTabNet validation set. 50 tables selected by structural complexity — every table scored (spanning cells, row and cell counts), split into 5 complexity quintiles, 10 sampled evenly from each — so the slice spans simple to very dense rather than favoring either. All four models on the identical 50.*

### Bounding-Box Grounding OCR Performance

Grounding is scored on FUNSD as 1 minus canonical CER (the reading-order, region-matched metric). Predicted boxes are first IoU-matched to gold regions (0.78 overlap threshold), then CER measures how accurately it read the text inside those matched regions. Because only matched text is scored, the score must be read together with **coverage**, the share of the page's characters and regions that were scored.

![Bounding-box grounding · 1 minus canonical CER, with coverage](/en/LLMs/images/bbox_grounding.png)

{:.table-model-big}
| Model | 1 − canonical CER | Characters covered | Regions covered |
|---|---:|---:|---:|
| **Vision OCR LLM** | 0.938 | 45.8% | 38.7% |
| Gemini 4 Hydrogen | **0.943** | 39.3% | 34.8% |
| Claude Sonnet 5.5 | 0.942 | 26.7% | 20.3% |
| GPT-6 Luna | 0.917 | 16.7% | 10.5% |

> **Comparable grounding, with the most coverage.** Vision OCR LLM scores 0.938, within 0.02 of the three frontier models (0.917 to 0.943). It also covers the most of the page under this metric: 45.8% of the characters and 38.7% of the regions, against 16.7% to 39.3% of the characters for the others. No model covers the full page.

*Dataset: FUNSD official 2019 test split — all 50 test forms (the complete test set, not a sub-sample), with word-level box + text ground truth. All four models on the identical 50.*

### Structured JSON Extraction

OmniOCR scores schema-constrained document-to-JSON as field accuracy, the task production extraction pipelines are built on.

![Structured JSON extraction · JSON accuracy](/en/LLMs/images/structured_json.png)

{:.table-model-big}
| Model                         | JSON accuracy |
| ----------------------------- | ------------: |
| **Vision OCR Structured LLM** | **0.908**     |
| Gemini 4 Hydrogen             | 0.884         |
| Claude Sonnet 5.5             | 0.873         |
| GPT-6 Luna                    | 0.861         |

*Dataset: OmniOCR (*`getomni-ai/ocr-benchmark`*, pinned revision), test split — the first 100 documents. All four models on the identical 100.*

### How the Models Compare

Plotted against cost per 1,000 pages, Vision OCR LLM sits in the top group on table structure and form grounding at a small fraction of the cost of any comparison model.

![Score against cost per page](/en/LLMs/images/ocr_score_vs_cost.png)

**Vision OCR LLM gives the same or better accuracy at a fraction of the cost.** Self-hosted on one A100, it processes 1,000 pages for $0.09 to $0.13.

- **Tables:** it scores highest (0.797, against 0.732 to 0.766) and costs 13 times less than GPT-6 Luna, about 140 times less than Claude Sonnet 5.5 and about 300 times less than Gemini 4 Hydrogen.
- **Forms:** its score (0.938) is above GPT-6 Luna (0.917) and within 0.005 of Claude Sonnet 5.5 (0.942) and Gemini 4 Hydrogen (0.943), while costing 11 times less than Luna, about 200 times less than Sonnet and about 340 times less than Hydrogen.
- **At volume:** 10 million form pages cost about $1,334 on Vision OCR LLM, against $14,386 on GPT-6 Luna, $265,108 on Claude Sonnet 5.5 and $448,530 on Gemini 4 Hydrogen.

*All models were run on the identical items with the same prompts, image size (1536 px), decoding and scorer. The comparison models used their default reasoning with a 12,288-token output limit. Higher scores are better.*

### Speed

Speed was measured on four GPUs, one page at a time: a page image of about 1,280 pixels and a transcription prompt, with exactly 256 generated tokens (median of 10 runs). Tokens per second is generation speed.

![Generation speed by GPU](/en/LLMs/images/ocr_speed_by_gpu.png)

{:.table-model-big}
| Model | H100 80GB | A100 40GB | RTX A6000 48GB | A10 24GB |
|:---|---:|---:|---:|---:|
| **Vision OCR LLM** | 648.0 | 414.1 | 318.9 | 281.6 |
| **Vision OCR Structured LLM** | 157.6 | 76.6 | 37.1 | 35.8 |

Throughput was measured on one A100 40GB with 64 pages in flight at once and, for latency, one page at a time. Prefix caching and the multimodal processor cache were switched off, so repeated pages cannot inflate the result. The pages come from the three benchmarks, which differ a lot in image size and output length.

{:.table-model-big}
| Model | Pages | Pages per second, 64 at once | Median latency, 64 at once | 90th percentile, 64 at once | Pages per second, one at a time | Median latency, one at a time |
|:---|:---|---:|---:|---:|---:|---:|
| **Vision OCR LLM** | Table pages (PubTabNet) | 6.36 | 7.7 s | 15.1 s | 0.47 | 2.0 s |
| **Vision OCR LLM** | Form pages (FUNSD) | 4.14 | 11.2 s | 19.8 s | 0.43 | 2.2 s |
| **Vision OCR Structured LLM** | Documents (OmniOCR) | 1.53 | 23.1 s | 48.5 s | 0.18 | 5.2 s |

### Cost Analysis

Running a vision OCR model privately means paying for GPU time instead of paying per token. This section compares the estimated cost of processing pages with our two models on a rented A100 with the list-price cost of three frontier models. For the comparison models, cost per page uses the tokens each model actually used on the benchmark pages, reasoning tokens included.

#### Estimated Infrastructure Cost

{:.table-model-big}
| Metric | Vision OCR LLM (table pages) | Vision OCR LLM (form pages) | Vision OCR Structured LLM (documents) |
|:---|---:|---:|---:|
| Reference hardware | 1x A100 (40 GB) | 1x A100 (40 GB) | 1x A100 (40 GB) |
| Throughput (64 concurrent requests) | 6.36 pages/s | 4.14 pages/s | 1.53 pages/s |
| Assumed GPU cost per hour | $1.99 | $1.99 | $1.99 |
| Estimated cost per 1,000 pages | $0.09 | $0.13 | $0.36 |
| Estimated cost per 1 million pages | $87 | $133 | $360 |

#### Comparison with Frontier Models

Cost per 1,000 pages for the same pages, with our model for that task as the reference (1x).

**Table structure pages (PubTabNet)**

{:.table-model-big}
| Model | Basis | Input tokens per page | Output tokens per page | Cost per 1,000 pages | Cost per 1M pages | Relative to ours |
|:---|:---|---:|---:|---:|---:|---:|
| **Vision OCR LLM** | 1x A100 (40 GB), $1.99/h | 370 | 882 | $0.09 | $87 | 1x |
| Claude Sonnet 5.5 | API list price | 280 | 1,160 | $12.16 | $12,158 | ~140x |
| GPT-6 Luna | API list price | 214 | 2,221 | $1.13 | $1,132 | ~13x |
| Gemini 4 Hydrogen | API list price | 1,198 | 3,225 | $25.99 | $25,985 | ~299x |

**Form pages (FUNSD)**

{:.table-model-big}
| Model | Basis | Input tokens per page | Output tokens per page | Cost per 1,000 pages | Cost per 1M pages | Relative to ours |
|:---|:---|---:|---:|---:|---:|---:|
| **Vision OCR LLM** | 1x A100 (40 GB), $1.99/h | 813 | 1,040 | $0.13 | $133 | 1x |
| Gemini 4 Hydrogen | API list price | 1,289 | 5,723 | $44.85 | $44,853 | ~336x |
| Claude Sonnet 5.5 | API list price | 1,199 | 2,411 | $26.51 | $26,511 | ~199x |
| GPT-6 Luna | API list price | 1,087 | 2,660 | $1.44 | $1,439 | ~11x |

**Documents (OmniOCR, JSON extraction)**

{:.table-model-big}
| Model | Basis | Input tokens per page | Output tokens per page | Cost per 1,000 pages | Cost per 1M pages | Relative to ours |
|:---|:---|---:|---:|---:|---:|---:|
| **Vision OCR Structured LLM** | 1x A100 (40 GB), $1.99/h | 2,082 | 624 | $0.36 | $360 | 1x |
| Gemini 4 Hydrogen | API list price | 1,412 | 1,770 | $15.40 | $15,395 | ~43x |
| Claude Sonnet 5.5 | API list price | 2,305 | 707 | $11.68 | $11,678 | ~32x |
| GPT-6 Luna | API list price | 1,956 | 816 | $0.60 | $604 | ~1.7x |

![Cost per 1,000 pages](/en/LLMs/images/ocr_cost_per_1000_pages.png)

**Self-hosted on one A100, Vision OCR LLM costs a small fraction of any comparison model per page. Vision OCR Structured LLM is cheaper too, but by a much smaller margin against GPT-6 Luna.** Gemini 4 Hydrogen costs the most per page because it writes the most output tokens, although Claude Sonnet 5.5 has the higher price per token.

#### Cost Projection by Processing Volume

Assuming linear scaling of pages processed and compute costs:

**Table structure pages**

{:.table-model-big}
| Model | 1 million pages | 10 million pages | 100 million pages |
|:---|---:|---:|---:|
| **Vision OCR LLM** | $87 | $869 | $8,692 |
| Claude Sonnet 5.5 | $12,158 | $121,580 | $1,215,800 |
| GPT-6 Luna | $1,132 | $11,320 | $113,204 |
| Gemini 4 Hydrogen | $25,985 | $259,851 | $2,598,513 |

**Form pages**

{:.table-model-big}
| Model | 1 million pages | 10 million pages | 100 million pages |
|:---|---:|---:|---:|
| **Vision OCR LLM** | $133 | $1,334 | $13,343 |
| Gemini 4 Hydrogen | $44,853 | $448,530 | $4,485,303 |
| Claude Sonnet 5.5 | $26,511 | $265,108 | $2,651,076 |
| GPT-6 Luna | $1,439 | $14,386 | $143,857 |

**Documents (JSON extraction)**

{:.table-model-big}
| Model | 1 million pages | 10 million pages | 100 million pages |
|:---|---:|---:|---:|
| **Vision OCR Structured LLM** | $360 | $3,605 | $36,050 |
| Gemini 4 Hydrogen | $15,395 | $153,955 | $1,539,549 |
| Claude Sonnet 5.5 | $11,678 | $116,775 | $1,167,752 |
| GPT-6 Luna | $604 | $6,038 | $60,378 |

*Note: The GPU hourly rate of $1.99 is an illustrative pricing assumption and is not an official John Snow Labs price. The self-hosted figures are at 64 concurrent requests and leave out idle time, storage and operations. Model prices are API list prices of December 2026 (per million input / output tokens: Claude Sonnet 5.5 $2.00 / $10.00, GPT-6 Luna $0.10 / $0.50, Gemini 4 Hydrogen $1.50 / $7.50). Self-hosted speed and cost are for bf16 weights on an A100.*
