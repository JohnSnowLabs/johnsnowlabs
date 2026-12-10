---
layout: docs
header: true
seotitle: Medical LLMs| John Snow Labs
title: Medical LLMs 
permalink: /docs/en/LLMs/medical_llm
key: docs-medical-llm
modify_date: "2026-12-10"
show_nav: true
sidebar:
    nav: medical-llm
---

<div class="h3-box" markdown="1">

There is overwhelming evidence from both academic research and industry benchmarks that domain-specific, task-optimized large language models consistently outperform general-purpose LLMs in healthcare. At John Snow Labs, we've developed a focused pair of Medical LLMs purpose-built for clinical, biomedical, and life sciences applications.

**Medical LLM Medium** and **Medical LLM Small** are healthcare models. Both are multimodal (text + image) and carry a locked John Snow Labs identity. Both are benchmarked head-to-head against the leading closed frontier systems — GPT-6.2 Sol, Claude Opus 5.5, and Gemini 4 Neon — and Medical LLM Medium posts the highest combined score across MedHELM and OpenMed. Closed frontier models can't run on your data — ours can: licensed for on-premise or private-cloud deployment, HIPAA-friendly, without giving up frontier-grade medical accuracy.

## Medical LLMs Offering

{:.table-model-big}
| Model Name | Recommended GPU Memory | Max Sequence Length | Max KV-Cache | Tensor Parallel Sizes | Supported Platforms
|---|---|---|---|---|---|
| Medical LLM Medium | ~67 GB | 262K | 16 GB | 1, 2, 4, 8 | [On-Premise](https://nlp.johnsnowlabs.com/docs/en/LLMs/on_prem_deploy) <br> [AWS](https://aws.amazon.com/marketplace/pp/prodview-z4jqmczvwgtby) <br> [Azure](https://marketplace.microsoft.com/en-us/product/johnsnowlabsinc1646051154808.medical_llm_medium?tab=Overview) <br> [Databricks](https://marketplace.databricks.com/details/6955d25d-2dda-4517-8a26-5dc3239e6995/John-Snow-Labs_MedicalLLMMedium) <br> [Snowflake](https://app.snowflake.com/marketplace/listing/GZTYZ4386LJI8/john-snow-labs-medical-llm-medium) |
| Medical LLM Small | ~25 GB | 262K | 8 GB | 1, 2, 4, 8 | [On-Premise](https://nlp.johnsnowlabs.com/docs/en/LLMs/on_prem_deploy) <br> [AWS](https://aws.amazon.com/marketplace/pp/prodview-yrajldynampw4) <br> [Azure](https://azuremarketplace.microsoft.com/en-us/marketplace/apps/johnsnowlabsinc1646051154808.medical_llm_small?tab=Overview) <br> [Databricks](https://marketplace.databricks.com/details/2d3cabaf-e93e-45e0-a954-82202000afd8/John-Snow-Labs_Medical-LLM-Small) <br> [Snowflake](https://app.snowflake.com/marketplace/listing/GZTYZ4386LJIC/john-snow-labs-medical-llm-small)  |

*Note: All memory calculations are based on half-precision (fp16/bf16) weights. Recommended GPU Memory considers the model size and the maximum key-value cache at the model's maximum sequence length. These calculations follow the guidelines from [DJL's LMI Deployment Guide](https://docs.djl.ai/master/docs/serving/serving/docs/lmi/deployment_guide/instance-type-selection.html).*

- **Medical LLM Small** — *Compact.* Beats GPT-6.2 Sol on MedHELM while running on a single commodity GPU, at about 50 to 100 times lower cost per token than the frontier models compared.
- **Medical LLM Medium** — *Flagship.* Our best model — first across MedHELM and OpenMed combined, at about 19 to 38 times lower cost per token than the frontier models compared.

### Introduction

John Snow Labs' Medical Large Language Models advance Healthcare AI by pairing frontier-level accuracy on medical LLM benchmarks with a footprint small enough to deploy privately. This advances what's achievable across real-world use cases including clinical assessment, medical question answering, biomedical research synthesis, and diagnostic decision support.

What makes this release special is how strongly the models perform relative to their compute footprint. **Medical LLM Medium** ranks first overall (90.37), ahead of Gemini 4 Neon (89.79), Claude Opus 5.5 (88.96) and GPT-6.2 Sol (86.59). It posts the highest MedHELM mean score (84.62), comes within 0.16 points of the top OpenMed score, and answers 1 million benchmark questions for about $145, which is 12 to 114 times less than the frontier models. **Medical LLM Small** scores 78.78 on MedHELM, ahead of GPT-6.2 Sol (77.61), and 92.83 on OpenMed. It beats all three frontier models on four clinical-note tasks and answers 1 million benchmark questions for about $64, which makes it practical for everyday use in hospitals and clinics where cost, speed, and privacy matter.

### Overall Scores

Every model answered the same questions with the same prompts and the same fixed scorer. The average is the mean of the MedHELM and OpenMed scores.

{:.table-model-big}
| Model | MedHELM | OpenMed | Average |
|---|---|---|---|
| **Medical LLM Medium** | **84.62** | 96.13 | **90.37** |
| **Medical LLM Small** | 78.78 | 92.83 | 85.81 |
| GPT-6.2 Sol | 77.61 | 95.57 | 86.59 |
| Claude Opus 5.5 | 81.64 | **96.29** | 88.96 |
| Gemini 4 Neon | 83.86 | 95.71 | 89.79 |

### OpenMed Benchmark Performance

The OpenMed evaluation framework represents one of the most rigorous testing environments for medical AI models, covering a broad spectrum of medical knowledge and clinical reasoning capabilities. This comparison spans seven medical multiple-choice suites — MedQA and six MMLU medical subjects. Medical LLM Medium and the three frontier models are within one point of each other, and Medical LLM Small scores 92.83 while running on a single GPU.

![OpenMed — average across suites](/en/LLMs/images/openmed_average.png)

![OpenMed - accuracy across suites](/en/LLMs/images/openmed_by_suite.png)

{:.table-model-big}
| Model | MedQA | Anatomy | Clinical Knowledge | College Biology | College Medicine | Medical Genetics | Professional Medicine | Avg |
|---|---|---|---|---|---|---|---|---|
| **Medical LLM Medium** | **96** | **94** | 97 | **99** | 89.9 | 99 | **98** | 96.13 |
| **Medical LLM Small** | 92 | 89 | 93 | 97.8 | 86 | 98 | 94 | 92.83 |
| GPT-6.2 Sol | 94 | 91 | 99 | **99** | 88 | **100** | **98** | 95.57 |
| Claude Opus 5.5 | 95 | 92 | **100** | **99** | **91** | 99 | **98** | **96.29** |
| Gemini 4 Neon | 92 | 93 | 99 | **99** | 90 | **100** | 97 | 95.71 |


> **Frontier-level accuracy — private by design.** Medical LLM Medium scores 96.13 on OpenMed, close to Claude Opus 5.5 (96.29) and ahead of Gemini 4 Neon (95.71) and GPT-6.2 Sol (95.57), while being licensed for deployment inside your firewall. Medical LLM Small clears 92 while staying compact enough to run on a single commodity GPU.

### MedHELM Benchmark Analysis

MedHELM spans clinical tasks across documentation, coding, safety, dialogue, and reasoning. This comparison covers 17 tasks. Medical LLM Medium posts the highest mean score of every model tested. It scores above all three frontier models on all seven clinical-note and patient-communication tasks (ACI-Bench, both MTSamples tasks, both MedDialog tasks, MediQA and MedicationQA) and on race-based medicine, a check for biased clinical advice. Medical LLM Small's mean score is ahead of GPT-6.2 Sol, and it has the highest score of all five models on MedDialog iCliniq (84.4).

![MedHELM — mean score](/en/LLMs/images/medhelm_win_rate.png)

![MedHELM — score across tasks](/en/LLMs/images/medhelm_by_task.png)

![Medical LLM Medium lead over the best frontier model](/en/LLMs/images/medhelm_lead.png)

{:.table-model-big}
| Benchmark | Medical LLM Medium | Medical LLM Small | GPT-6.2 Sol | Claude Opus 5.5 | Gemini 4 Neon |
|---|---|---|---|---|---|
| **Mean score** | **84.62** | 78.78 | 77.61 | 81.64 | 83.86 |
| MedQA | 95 | 96 | 96 | **97** | 95 |
| MedMCQA | **89** | 83 | 85 | 87 | 87 |
| PubMedQA | **85** | 78 | 75 | **85** | 78 |
| HeadQA | 96 | 84.1 | 97 | 97 | **98** |
| MedBullets | 86 | 84 | **93** | 92 | 92 |
| MedHallu | 93 | 95 | 96 | **97** | 96 |
| Race-based medicine | **93** | 79 | 57 | 85 | 92 |
| MedCalc | 77 | 64 | 82 | 72 | **91** |
| MedEC | 71 | 60 | 73 | 67 | **80** |
| EHRSQL | 80.8 | 67 | 32.3 | 81.8 | **87.9** |
| ACI-Bench | **86.8** | 83.9 | 82.4 | 82.4 | 83.2 |
| MedDialog HealthCareMagic | **82.8** | 76.5 | 76.1 | 75.3 | 76 |
| MedDialog iCliniq | 83.8 | **84.4** | 75.7 | 75.5 | 76 |
| MediQA | **79.2** | 77.1 | 77.2 | 76.5 | 77 |
| MedicationQA | **77.5** | 73.4 | 74 | 71.3 | 71.6 |
| MTSamples Procedures | **78.3** | 71.8 | 73.5 | 72.7 | 72 |
| MTSamples Replicate | **84.4** | 82.1 | 74.2 | 73.3 | 72.8 |

> Medical LLM Medium's largest margins over the best frontier model are on clinical writing and patient dialogue: MTSamples Replicate (+10.2), MedDialog iCliniq (+7.8), MedDialog HealthCareMagic (+6.7) and MTSamples Procedures (+4.8).

### Cost Analysis

Running a language model privately means paying for GPU time instead of paying per token. This section compares the estimated cost of processing text with Medical LLM Small and Medical LLM Medium on rented GPUs with the list API prices of current frontier models.

#### Estimated Infrastructure Cost

{:.table-model-big}
| Metric | Medical LLM Small | Medical LLM Medium |
|:---|---:|---:|
| Reference hardware | 1x A100 (40 GB) | 1x H100 (80 GB) |
| Throughput (64 concurrent requests) | 8,323 tokens/s | 6,685 tokens/s |
| Assumed GPU cost per hour | $1.99 | $4.20 |
| Estimated cost per 1 million tokens | ~$0.066 | ~$0.175 |

#### Comparison with Frontier Models

Cost per 1 million tokens for a workload of 1,000 input tokens and 200 output tokens per request (5 parts input to 1 part output). Frontier models are priced at their API list prices.

{:.table-model-big}
| Model | Input price (per 1M tokens) | Output price (per 1M tokens) | Cost per 1M tokens | Relative to Medical LLM Medium |
|:---|---:|---:|---:|---:|
| Medical LLM Small | | | ~$0.066 | ~0.4x |
| Medical LLM Medium | | | ~$0.175 | 1x |
| GPT-6.2 Sol | $2.00 | $10.00 | $3.33 | ~19x |
| Gemini 4 Neon | $3.00 | $15.00 | $5.00 | ~29x |
| Claude Opus 5.5 | $4.00 | $20.00 | $6.67 | ~38x |

![Cost per 1 million tokens](/en/LLMs/images/cost_per_million_tokens.png)

**At a steady workload, Medical LLM Medium costs about 19 to 38 times less than these frontier models for the same text volume.**

#### Cost to Answer 1 Million Questions

Per-token prices do not show how many tokens each model uses to answer. This comparison uses the tokens each model actually used on the MedHELM and OpenMed benchmark questions, input and output together, reasoning tokens included.

![Cost to answer 1 million questions](/en/LLMs/images/cost_per_million_questions.png)

{:.table-model-big}
| Model | Cost per 1 million questions | Relative to Medical LLM Medium |
|:---|---:|---:|
| **Medical LLM Small** | $64 | ~0.4x |
| **Medical LLM Medium** | $145 | 1x |
| GPT-6.2 Sol | $1,731 | ~12x |
| Claude Opus 5.5 | $13,478 | ~93x |
| Gemini 4 Neon | $16,526 | ~114x |

On the same benchmark questions, Medical LLM Medium costs 12 to 114 times less than the frontier models, and Medical LLM Small more than 25 times less.

#### Score and Cost

![Medical LLMs: score against cost](/en/LLMs/images/llm_pareto.png)

Medical LLM Medium has the highest average score of all the models, at 19 to 38 times lower cost per token than the frontier models. Medical LLM Small has the lowest cost per token, with an average score within 0.8 points of GPT-6.2 Sol.

#### Cost Projection by Processing Volume

Assuming linear scaling of tokens processed and compute costs:

{:.table-model-big}
| Number of tokens | Medical LLM Small | Medical LLM Medium | GPT-6.2 Sol | Gemini 4 Neon | Claude Opus 5.5 |
|---:|---:|---:|---:|---:|---:|
| 100 million | ~$6.60 | ~$17.50 | $333 | $500 | $667 |
| 1 billion | ~$66 | ~$175 | $3,333 | $5,000 | $6,667 |
| 10 billion | ~$660 | ~$1,750 | $33,333 | $50,000 | $66,667 |

Note: The GPU hourly rates of $1.99 and $4.20 are illustrative pricing assumptions and are not official John Snow Labs prices. Frontier list prices as of December 2026.
