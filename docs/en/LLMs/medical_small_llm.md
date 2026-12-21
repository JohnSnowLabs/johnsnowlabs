---
layout: docs
header: true
seotitle: Medical Small LLMs| John Snow Labs
title: Medical Small LLMs 
permalink: /docs/en/LLMs/medical_small_llm
key: docs-medical-llm
modify_date: "2026-12-16"
show_nav: true
sidebar:
    nav: medical-llm
---

<div class="h3-box" markdown="1">

John Snow Labs offers a curated portfolio of **specialized small language models (1B-10B parameters), alongside larger, more capable models**. Designed for real-world deployment, these models are **quantized for efficiency and can run on standard CPU-based hardware without requiring a GPU**, while also supporting GPU acceleration for improved performance. They integrate seamlessly with the **Healthcare NLP library**, just like any other component, and are fully included under the **Healthcare NLP license**.

{:.table-model-big.db}
| Model Name             | Disk Size           | Model Size | Modality   | Available quantizations                                                                                                                                                                                                                               | GPU Memory Required | Token/sec H100 80GB   | Token/sec A100 40GB   | Token/sec RTX A6000 48GB | Token/sec A10 24GB    | Token/sec CPU | Max Context Window | Tasks                                                                        |
| ---------------------- | ------------------- | ---------- | ---------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------- | --------------------- | --------------------- | ------------------------ | --------------------- | ------------- | ------------------ | ---------------------------------------------------------------------------- |
| JSL_MedM_v3            | [8.2G, 14G, 21.9G]  | 14B        | text-only  | [[q4](https://nlp.johnsnowlabs.com/2024/10/06/jsl_medm_q4_v3_en.html), [q8](https://nlp.johnsnowlabs.com/2024/10/08/jsl_medm_q8_v3_en.html), [q16](https://nlp.johnsnowlabs.com/2024/10/23/jsl_medm_q16_v3_en.html)]                                  | 24GB                | [126.4, 115.5, 83.1]  | [82.2, 65.0, 42.7]    | [57.1, 36.9, 21.2]       | [48.4, 33.5, ]        | —             | 32,768             | Summarization, Q&A, RAG, and Chat                                            |
| JSL_MedS_v3            | [2.2G, 3.7G, 5.6G]  | 3.5B       | text-only  | [[q4](https://nlp.johnsnowlabs.com/2024/10/05/jsl_meds_q4_v3_en.html), [q8](https://nlp.johnsnowlabs.com/2024/10/05/jsl_meds_q8_v3_en.html), [q16](https://nlp.johnsnowlabs.com/2024/10/05/jsl_meds_q16_v3_en.html)]                                  | 10GB                | [268.0, 236.1, 190.5] | [186.4, 148.5, 108.6] | [148.5, 108.6, 67.7]     | [127.5, 95.8, 61.2]   | [19.5, —, —]  | 131,072            | Summarization, Q&A, RAG                                                      |
| JSL_MedS_4B_v5         | [2.4G, 4.0G, 6.1G]  | 4B         | text-only  | [[q4](https://nlp.johnsnowlabs.com/2025/08/05/jsl_meds_4b_q4_v5_en.html), [q8](https://nlp.johnsnowlabs.com/2025/08/05/jsl_meds_4b_q8_v5_en.html), [q16](https://nlp.johnsnowlabs.com/2025/08/05/jsl_meds_4b_q16_v5_en.html)]                         | 16GB                | [235.8, 212.4, 194.5] | [152.4, 141.5, 108.4] | [141.5, 104.8, 67.0]     | [121.5, 94.5, 60.3]   | [22.6, —, —]  | 32,768             | Summarization, Q&A, RAG                                                      |
| JSL_MedS_8B_v4         | [4.6G, 7.8G, 12.2G] | 8B         | text-only  | [[q4](https://nlp.johnsnowlabs.com/2025/08/05/jsl_meds_8b_q4_v4_en.html), [q8](https://nlp.johnsnowlabs.com/2025/08/05/jsl_meds_8b_q8_v4_en.html), [q16](https://nlp.johnsnowlabs.com/2025/08/05/jsl_meds_8b_q16_v4_en.html)]                         | 16GB                | [206.1, 188.6, 143.7] | [133.6, 114.2, 75.4]  | [95.9, 65.0, 38.3]       | [86.1, 59.1, 34.8]    | [15.5, —, —]  | 32,768             | Summarization, Q&A, RAG                                                      |
| JSL_MedS_NER_v4        | [2.2G, 3.7G, 6.0]   | 3.5B       | text-only  | [[q4](https://nlp.johnsnowlabs.com/2025/07/01/jsl_meds_ner_q4_v4_en.html), [q8](https://nlp.johnsnowlabs.com/2025/07/01/jsl_meds_ner_q8_v4_en.html), [q16](https://nlp.johnsnowlabs.com/2025/07/01/jsl_meds_ner_q16_v4_en.html)]                      | 10GB                | [268.0, 236.1, 190.5] | [186.4, 148.5, 108.6] | [148.5, 108.6, 67.7]     | [127.5, 95.8, 61.2]   | —             | 131,072            | Extract and link medical named entities                                      |
| JSL_MedS_NER_v5        | 6.0G                | 3.5B       | text-only  | [q16](https://nlp.johnsnowlabs.com/2026/04/09/jsl_meds_ner_q16_v5_en.html)                                                                                                                                                                            | 10GB                | 193.2                 | 108.6                 | 67.7                     | 61.2                  | —             | 131,072            | Clinical trial eligibility parsing                                           |
| JSL_MedS_RAG_v1        | [2.2G, 3.7G, 5.6G]  | 3B         | text-only  | [[q4](https://nlp.johnsnowlabs.com/2024/10/05/jsl_meds_rag_q4_v1_en.html), [q8](https://nlp.johnsnowlabs.com/2024/10/05/jsl_meds_rag_q8_v1_en.html), [q16](https://nlp.johnsnowlabs.com/2024/10/05/jsl_meds_rag_q16_v1_en.html)]                      | 10GB                | [267.3, 236.1, 190.5] | [186.4, 148.5, 108.6] | [148.5, 108.6, 67.7]     | [127.5, 95.8, 61.2]   | —             | 32,768             | LLM component of Retrieval Augmented Generation (RAG)                        |
| JSL_MedS_Text2SOAP_v1  | 2.2G                | 3B         | text-only  | [base](https://nlp.johnsnowlabs.com/2025/04/09/jsl_meds_text2soap_v1_en.html)                                                                                                                                                                         | 10GB                | 255.1                 | 149.2                 | 84.9                     | 77.0                  | —             | 32,768             | Generate structured SOAP (Subjective, Objective, Assessment, Plan) summaries |
| JSL_MedS_VLM_3B_v1     | [2.5G, 3.6G, 5.6G]  | 3B         | multimodal | [[q4](https://nlp.johnsnowlabs.com/2025/08/08/jsl_meds_vlm_3b_q8_v1_en.html), [q8](https://nlp.johnsnowlabs.com/2025/08/08/jsl_meds_vlm_3b_q4_v1_en.html), [q16](https://nlp.johnsnowlabs.com/2025/08/08/jsl_meds_vlm_3b_q16_v1_en.html)]             | 10GB                | [232.2, 224.7, 203.4] | [188.1, 171.1, 134.3] | [141.4, 113.0, 72.6]     | [144.2, 109.7, 71.3]  | —             | 128,000            | Extract and link structured medical named entities                           |
| JSL_MedS_NER_VLM_2B_v2 | [1.5G, 2.1G, 3.3G]  | 2B         | multimodal | [[q4](https://nlp.johnsnowlabs.com/2025/08/10/jsl_meds_ner_vlm_2b_q4_v2_en.html), [q8](https://nlp.johnsnowlabs.com/2025/08/10/jsl_meds_ner_vlm_2b_q8_v2_en.html), [q16](https://nlp.johnsnowlabs.com/2025/08/10/jsl_meds_ner_vlm_2b_q16_v2_en.html)] | 10GB                | [285.9, 288.7, 257.8] | [213.6, 221.3, 192.6] | [193.6, 161.3, 120.5]    | [213.8, 176.3, 122.8] | —             | 32,768             | Extract and link structured medical named entities                           |

**You can explore these models on our** [Colab notebook](https://colab.research.google.com/github/JohnSnowLabs/spark-nlp-workshop/blob/master/healthcare-nlp/36.0.Loading_Medical_and_Open_Source_LLMs.ipynb) **and see how these models can enhance your healthcare workflows.**

## Speed benchmarks

The **Token/sec** columns show how fast each model generates text on a single GPU, one request at a time. They measure the speed one user sees, not the throughput of a busy server, so **higher is faster**. Each cell lists the values for **[q4, q8, q16]**, in that order.

### Speed by GPU

![Generation speed by GPU at q4](/en/LLMs/images/small_llm_speed_by_gpu.png)

Speed follows memory bandwidth. The H100 is the fastest GPU on every model, and 1.5 to 2 times as fast as the A100 on the 14B model. Very small models gain less from a faster GPU, because per-token software overhead then limits them rather than memory speed. JSL_MedS_NER_VLM_2B_v2 at q4, for example, runs at about the same speed on the A10 and the A100.

### Speed by quantization

![Generation speed by quantization on the A100](/en/LLMs/images/small_llm_speed_by_quantization.png)

Lighter quantization is faster, because every generated token has to read all the model's weights from memory. On every GPU, **q16 is the slowest** and q4 is the fastest in almost every case. The exception is the smallest model, JSL_MedS_NER_VLM_2B_v2, whose q4 and q8 speeds are about equal on the H100 and A100 because overhead limits it there.

