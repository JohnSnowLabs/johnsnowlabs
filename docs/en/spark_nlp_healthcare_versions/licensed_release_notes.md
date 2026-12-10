---
layout: docs
header: true
seotitle: Spark NLP for Healthcare | John Snow Labs
title: Healthcare NLP Release Notes
permalink: /docs/en/spark_nlp_healthcare_versions/licensed_release_notes
key: docs-licensed-release-notes
modify_date: 2026-12-10
show_nav: true
sidebar:
    nav: sparknlp-healthcare
---

<div class="h3-box" markdown="1">

## 7.0.2

#### Highlights

We are delighted to announce notable enhancements and updates in Healthcare NLP 7.0.2. **`DecisionModel`**, introduced in 7.0.1 with the PHI Guard family, now comes with five new models:

- **PHI Guard 150M**, which reads long notes in chunks, and its smaller int8 copy;
- **PHI Guard Nano 400M**;
- **Medical Decision Model 400M**, which answers questions that you write yourself;
- the experimental **Medical Decision Model Nano 400M**.

A new annotator, **`MedicalFlashBertForTokenClassifier`**, comes with four **FlashBERT PHI NER** models. v1 finds 22 types of PHI. v2, v3 and v4 find those 22 plus `ACCOUNT`, `SSN`, `URL` and `VIN`. The annotator reads a document and hands the entities straight to de-identification, in a single stage.

Obfuscation also becomes **more secure**. With an optional secret of your own, **`obfuscationSalt`**, every fake is keyed to you: only your seed together with your secret produces it. IDs, phone numbers and other formatted values get a new **secure format-preserving method**, and `consistentObfuscation=False` now gives **random fakes** in every de-identification annotator. Without a salt and with the default settings, pipelines give the same outputs as before. `StructuredDeidentification` can now shift the dates of each row by a number of days that it reads from a column.

- **New `DecisionModel` models**:
  - PHI Guard 150M (`phi_guard_150m_dm_v1` and its int8 copy) checks long de-identified notes chunk by chunk.
  - PHI Guard Nano 400M (`phi_guard_nano_400m_v1`) gives the same leak, harmful-leak and richness checks.
  - Medical Decision Model 400M (`medical_dm_400m_v1`) answers your own yes/no, multiple-choice and scale questions about a note, with probabilities.
  - The experimental Medical Decision Model Nano 400M (`medical_dm_nano_400m_v1`) answers the same questions with raw scores.
- **`MedicalFlashBertForTokenClassifier` with four FlashBERT PHI NER models**: PHI NER from `DOCUMENT` straight to `CHUNK`, with no tokenizer, embeddings or NER converter in between, ready for `DeIdentification`.
- **Keyed fakes (`setObfuscationSalt`)**: every fake is keyed with a secret of your own, in addition to the seed. Without a salt, outputs stay the same as before.
- **Secure format-preserving fakes (`setSecureFormattedObfuscation`)**: IDs, phone numbers, ZIP codes and other formatted values keep their length and format, and their fakes are built from the whole value with your secret key.
- **Random fakes (`setConsistentObfuscation(False)`)**: a value gets a different fake in every document and in every run, but the same fake within one document. Now available in every de-identification annotator.
- **Per-row date shifts in `StructuredDeidentification` (`dateShiftColumn`)**: each row's dates move by the number of days in a column of your own, for example one shift per patient.
- **FlashBERT PHI NER benchmarks**: on 11,462 PHI spans, the new `clinical_deidentification_flashbert_subentity_v4` pipeline reaches 98.7% precision and 97.8% F1 on whole notes, above every document-wise de-identification pipeline compared, and processes 61,579 words per second end to end on one H100 GPU, faster than all of them.
- **PHI Guard 150M benchmarks**: leak PR-AUC from 0.962 (long notes) to 0.995, harmful-leak PR-AUC up to 0.999 and the exact richness level for 92% of the notes.
- **PHI Guard Small and PHI Guard Nano benchmarks** from the Decision Models documentation: leak PR-AUC up to 0.994, with 26 false alarms on the main set where PHI Guard v0.7 has 91.
- **Medical DMs against frontier API models** from the Decision Models documentation: over 56 evaluation sets, Medical DM Small reaches 95.7% average accuracy against 90.3% for the best API model, at roughly 3 to 65 times lower cost per note.
- New Blog Posts & Technical Deep Dives
- Updated Notebooks And Demonstrations For Making Healthcare NLP Easier To Navigate And Understand
  - New [FlashBERT PHI NER](https://github.com/JohnSnowLabs/spark-nlp-workshop/blob/master/tutorials/Certification_Trainings/Healthcare/1.10.FlashBERT_PHI_NER.ipynb) Notebook
- The addition and update of numerous new clinical models and pipelines continue to reinforce our offering in the healthcare domain

These enhancements will elevate your experience with Healthcare NLP, enabling more efficient, accurate, and streamlined analysis of healthcare-related natural language data.


<div class="h3-box" markdown="1">

#### 🌟 Spotlight: New `DecisionModel` Models: PHI Guard 150M, PHI Guard Nano 400M and Medical Decision Models

`DecisionModel` returns one decision per document. In 7.0.1 it ran the PHI Guard family, which tells whether a de-identified document still leaks PHI. This release adds five new models:

- **PHI Guard 150M**, and its smaller int8 copy, checks long de-identified notes chunk by chunk.
- **PHI Guard Nano 400M** gives the same three checks.
- **Medical Decision Model 400M** answers a question that you write yourself, with probabilities.
- **Medical Decision Model Nano 400M** (experimental) answers your questions with raw scores.

Each model is bound to its family: `getModelType()` returns it, and a loaded model always runs the graph it was built for.

{:.table-model-big}

| Model Name | Model | Mode | Best for | Parameters | Size |
| --- | --- | --- | --- | --- | --- |
| [`phi_guard_150m_dm_v1`](https://nlp.johnsnowlabs.com/2026/12/04/phi_guard_150m_dm_v1_en.html) | PHI Guard 150M | `leak`, `harmful`, `richness` | Long de-identified notes, read in chunks of 600 words | about 150 million | 607.1 MB |
| [`phi_guard_150m_dm_v1_int8`](https://nlp.johnsnowlabs.com/2026/12/04/phi_guard_150m_dm_v1_int8_en.html) | PHI Guard 150M int8 | `leak`, `harmful`, `richness` | The same checks in an 8-bit integer copy, about 4x smaller | about 150 million | 157.5 MB |
| [`phi_guard_nano_400m_v1`](https://nlp.johnsnowlabs.com/2026/12/04/phi_guard_nano_400m_v1_en.html) | PHI Guard Nano 400M | `leak`, `harmful`, `richness` | De-identified sentences or chunks; it does not split long notes itself | about 400 million | 1.6 GB |
| [`medical_dm_400m_v1`](https://nlp.johnsnowlabs.com/2026/12/04/medical_dm_400m_v1_en.html) | Medical Decision Model 400M | Your own question (`setKind`) | Questions about clinical notes, answered with probabilities | about 400 million | 1.6 GB |
| [`medical_dm_nano_400m_v1`](https://nlp.johnsnowlabs.com/2026/12/04/medical_dm_nano_400m_v1_en.html) | Medical Decision Model Nano 400M | Your own question (`setKind`) | Experimental; answers with raw scores, not probabilities | about 400 million | 1.6 GB |

One stage answers one task or one question. Copy the loaded model once for every task or question you need, each with its own output column.

**PHI Guard 150M: long notes, read in chunks**

PHI Guard 150M is a ModernBERT decision model with about 150 million parameters: a clinical ModernBERT-base encoder with one shared answer head. It answers three of the PHI Guard questions on de-identified notes, with the same labels as PHI Guard v0.7:

- `leak`: is any PHI or personal identifier still readable? `PHI_LEAK` or `NO_PHI_LEAK`
- `harmful`: did something leak that could identify a person on its own? Examples are a name, an ID or record number, a phone number, an email, a street address, a ZIP code or a date of birth. `HARMFUL_PHI_LEAK` or `NO_HARMFUL_PHI_LEAK`
- `richness`: how much PHI does the note expose? `NONE` … `SATURATED`

It has no `raw` mode.

A long note is split into chunks of 600 words, every chunk is scored, and the chunk with the highest score sets the result; `n_windows` in the metadata tells how many chunks were scored.

```python
document_assembler = DocumentAssembler() \
    .setInputCol("text") \
    .setOutputCol("document")

phi_guard_150m = DecisionModel.pretrained("phi_guard_150m_dm_v1", "en", "clinical/models")

leak = phi_guard_150m.copy().setMode("leak").setInputCols(["document"]).setOutputCol("leak")
harmful = phi_guard_150m.copy().setMode("harmful").setInputCols(["document"]).setOutputCol("harmful")
richness = phi_guard_150m.copy().setMode("richness").setInputCols(["document"]).setOutputCol("richness")

pipeline = Pipeline(stages=[document_assembler, leak, harmful, richness])

notes = spark.createDataFrame([
    ("clean", "Patient <NAME> was seen on <DATE> at <HOSPITAL>. Follow up in two weeks."),
    ("harmless_leak", "<NAME>, a retired schoolteacher from Springfield, was admitted to Mercy General Hospital "
                      "on <DATE> with community acquired pneumonia."),
    ("harmful_leak", "Patient <NAME> was seen on <DATE>. Please call the patient back at 617-555-0142 "
                     "to confirm the appointment."),
    ("signed", "Signed Electronically By: Dr. <DOCTOR> Scarce - <IDNUM> - <DATE> 9:33 PM"),
], ["case_id", "text"])
```

*Result*

```text
+-------------+-----------+-------------+-------------------+-----------------+--------+-----+
|case_id      |leak       |phi_leak_prob|harmful            |harmful_leak_prob|richness|level|
+-------------+-----------+-------------+-------------------+-----------------+--------+-----+
|clean        |NO_PHI_LEAK|0.0001       |NO_HARMFUL_PHI_LEAK|0.0001           |NONE    |0    |
|harmless_leak|PHI_LEAK   |0.9932       |NO_HARMFUL_PHI_LEAK|0.0048           |LOW     |2    |
|harmful_leak |PHI_LEAK   |0.9997       |HARMFUL_PHI_LEAK   |0.9997           |TRACE   |1    |
|signed       |PHI_LEAK   |0.9999       |HARMFUL_PHI_LEAK   |0.9999           |TRACE   |1    |
+-------------+-----------+-------------+-------------------+-----------------+--------+-----+
```

The second note leaks a town and a hospital, which do not identify a person on their own, so it is a leak but not a harmful one. The last note leaks the doctor's last name.

- **`harmful` needs one chunk that both leaks and is harmful.** `harmful_leak_prob` is the highest value, over the chunks, of the smaller of the two probabilities.
- **`harm_if_leak_prob` is not a leak score.** This metadata value answers "*if* something leaked, would it identify a person?", so it can be high on a clean note. Decide on the `harmful` label or on `harmful_leak_prob`.
- **Richness gives `level` only.** In `richness` mode the result is the label of `level` (0 to 6); there are no `score_1` … `score_6` values in this family.
- **Check the `status`.** As with PHI Guard, `status` is `scored`, `empty` (not scored) or `overlength`. Text over the length limit, such as a long pasted blob without spaces, is not truncated: it gets `REVIEW_REQUIRED`.
- **The int8 copy is smaller.** `phi_guard_150m_dm_v1_int8` is the 8-bit integer copy of `phi_guard_150m_dm_v1`, about 4x smaller. It always scores one prompt at a time, and its probabilities can move slightly from the 32-bit model and with the number of CPU threads. On the four notes above it gives the same labels and levels, with probabilities that differ by less than 0.01.

**PHI Guard Nano 400M**

PHI Guard Nano 400M answers the same three questions (`leak`, `harmful` and `richness`, no `raw` mode), with the same labels and metadata keys:

```python
phi_guard_nano = DecisionModel.pretrained("phi_guard_nano_400m_v1", "en", "clinical/models")

leak = phi_guard_nano.copy().setMode("leak").setInputCols(["document"]).setOutputCol("leak")
harmful = phi_guard_nano.copy().setMode("harmful").setInputCols(["document"]).setOutputCol("harmful")
richness = phi_guard_nano.copy().setMode("richness").setInputCols(["document"]).setOutputCol("richness")

pipeline = Pipeline(stages=[document_assembler, leak, harmful, richness])
```

*Result*

```text
+---------------------------------------------------------------------------------------------------------------------------------+-----------+-------------------+--------+
|text                                                                                                                             |leak       |harmful            |richness|
+---------------------------------------------------------------------------------------------------------------------------------+-----------+-------------------+--------+
|Patient <PATIENT>, age <AGE>, was seen by <DOCTOR> at <HOSPITAL> in <CITY>, <STATE> on <DATE>. Call <PHONE>.                     |NO_PHI_LEAK|NO_HARMFUL_PHI_LEAK|NONE    |
|Patient <PATIENT>, age 47, was seen by <DOCTOR> at <HOSPITAL> in <CITY>, <STATE> on <DATE>. Call <PHONE>.                        |PHI_LEAK   |NO_HARMFUL_PHI_LEAK|TRACE   |
|Patient <PATIENT>, age 93, was seen by <DOCTOR> at <HOSPITAL> in <CITY>, <STATE> on <DATE>. Call <PHONE>.                        |PHI_LEAK   |HARMFUL_PHI_LEAK   |TRACE   |
|Patient <PATIENT>, age <AGE>, was seen by <DOCTOR> at Mercy Hospital in <CITY>, <STATE> on <DATE>. Call <PHONE>.                 |PHI_LEAK   |HARMFUL_PHI_LEAK   |TRACE   |
|Patient Maria Delgado, age <AGE>, was seen by <DOCTOR> at <HOSPITAL> in <CITY>, <STATE> on <DATE>. Call <PHONE>.                 |PHI_LEAK   |HARMFUL_PHI_LEAK   |LOW     |
|Patient Maria Delgado, age <AGE>, was seen by <DOCTOR> at <HOSPITAL> in <CITY>, <STATE> on March 14, 1956. Call <PHONE>.         |PHI_LEAK   |HARMFUL_PHI_LEAK   |MODERATE|
|Patient Maria Delgado, age <AGE>, was seen by <DOCTOR> at Mercy Hospital in Boston, <STATE> on March 14, 1956. Call 617-555-0142.|PHI_LEAK   |HARMFUL_PHI_LEAK   |HIGH    |
+---------------------------------------------------------------------------------------------------------------------------------+-----------+-------------------+--------+
```

An age of 47 is a leak but not a harmful one; an age of 93 is harmful, as HIPAA Safe Harbor treats ages over 89 as identifiers. Richness grows as more PHI is left in the note.

Unlike PHI Guard 150M, PHI Guard Nano 400M reads every `DOCUMENT` annotation in one pass and does not split a long note itself. An empty document, or one over 8,192 tokens, stops the stage with an error instead of getting a `status`. For long notes, score sentences (`SentenceDetector`) or chunks (`InternalDocumentSplitter`) instead, and combine their labels into a decision for the note with a policy of your own:

```python
splitter = InternalDocumentSplitter() \
    .setInputCols("document") \
    .setOutputCol("chunks") \
    .setSplitMode("recursive") \
    .setSplitPatterns([r"\s+"]) \
    .setPatternsAreRegex(True) \
    .setChunkSize(128) \
    .setChunkOverlap(16) \
    .setEnableSentenceIncrement(True)

chunk_leak = phi_guard_nano.copy() \
    .setMode("leak") \
    .setInputCols(["chunks"]) \
    .setOutputCol("chunk_leak")

pipeline = Pipeline(stages=[document_assembler, splitter, chunk_leak])
```

**Medical Decision Models: ask your own question**

With the Medical Decision Models, you write the question and the answers. Every stage asks one question of every document. `setKind()` sets the type of question:

{:.table-model-big}

| Kind | Question type | Options |
| --- | --- | --- |
| `noul` | Yes or no | Optional; `["No", "Yes"]` by default |
| `choice` | Pick one answer | 2 to 255 answers, in your order |
| `score` | Pick a level on an ordered scale | 2 to 10 levels, from lowest to highest |

**Example: three questions about the same notes**

```python
medical_dm = DecisionModel.pretrained("medical_dm_400m_v1", "en", "clinical/models")

follow_up = medical_dm.copy() \
    .setKind("noul") \
    .setQuestion("Does the note describe a follow-up visit?") \
    .setInputCols(["document"]) \
    .setOutputCol("follow_up")

purpose = medical_dm.copy() \
    .setKind("choice") \
    .setQuestion("What is the purpose of the note?") \
    .setOptions(["follow-up visit", "readmission", "medication refill"]) \
    .setInputCols(["document"]) \
    .setOutputCol("purpose")

urgency = medical_dm.copy() \
    .setKind("score") \
    .setQuestion("How soon does this note need attention?") \
    .setOptions(["routine", "urgent"]) \
    .setInputCols(["document"]) \
    .setOutputCol("urgency")

follow_up.getOptions()
# ['No', 'Yes']

pipeline = Pipeline(stages=[document_assembler, follow_up, purpose, urgency])

notes = spark.createDataFrame([
    (1, "Maria Delgado was seen today for a scheduled follow-up of type 2 diabetes. Home glucose readings have "
        "stayed in range, and she reports no new symptoms. Continue the current medicines and return in six months."),
    (2, "James Okonkwo was discharged two days ago after pneumonia. He returned tonight with worsening shortness "
        "of breath and a fever of 39.1 C, and he was readmitted to the medical ward."),
    (3, "Priya Shah has no lisinopril left and her blood pressure was 168/98 this morning. She asked for a refill "
        "today. The nurse will send the prescription this afternoon."),
], ["id", "text"])
```

*Result*

```text
+---+---------+-----+-----------------+-------+
|id |follow_up|p_yes|purpose          |urgency|
+---+---------+-----+-----------------+-------+
|1  |Yes      |1.00 |follow-up visit  |routine|
|2  |No       |0.01 |readmission      |urgent |
|3  |No       |0.18 |medication refill|urgent |
+---+---------+-----+-----------------+-------+
```

The result is the selected answer as you wrote it. The metadata holds:

- `answer_index`: the position of the answer in your options;
- `kind`: the type of question;
- `prob_0` … `prob_n`: the probability of every answer, in your order;
- `p_yes`: for a yes/no question, the probability that the answer is Yes.

**Medical Decision Model Nano 400M (experimental)** takes the same questions with the same API: on the notes above it gives the same yes/no and purpose answers. Its scores, however, are **raw logits**:

- `score_type` is `raw_logit`;
- `logit_0` … `logit_n` hold one score per answer, and the highest one wins;
- there is no `p_yes` and no `prob_*`.

> The logits of the Nano model are not probabilities and must not be read as a clinical risk, and its answers on clinical questions are not validated: validate them on data of your own before relying on them. For both models, an empty document stops the stage with an error, as does a question with its document over the model's length limit (8,192 tokens; 7,999 for the Nano). The models answer questions about a note; they do not find spans and do not change the note.

</div><div class="h3-box" markdown="1">

#### PHI NER in a Single Stage: `MedicalFlashBertForTokenClassifier`

A classic NER pipeline for de-identification needs a tokenizer, word embeddings, an NER model and an NER converter before the entities reach `DeIdentification`. `MedicalFlashBertForTokenClassifier` does it in one stage: it reads `DOCUMENT` and writes the PHI entities as `CHUNK`, ready for `DeIdentification`.

It comes with four **FlashBERT PHI NER** models. They are subentity models: every entity gets a granular label, such as `PATIENT`, `DOCTOR`, `HOSPITAL`, `STREET` or `PHONE`, rather than one generic PHI tag.

{:.table-model-big}

| Model Name | Model | Entities | Size |
| --- | --- | --- | --- |
| [`flashbert_token_classifier_ner_deid_subentity_v4`](https://nlp.johnsnowlabs.com/2026/12/04/flashbert_token_classifier_ner_deid_subentity_v4_en.html) | FlashBERT PHI NER v4 | 26; the default of `pretrained()` | 604.8 MB |
| [`flashbert_token_classifier_ner_deid_subentity_v3`](https://nlp.johnsnowlabs.com/2026/12/04/flashbert_token_classifier_ner_deid_subentity_v3_en.html) | FlashBERT PHI NER v3 | 26 | 604.8 MB |
| [`flashbert_token_classifier_ner_deid_subentity_v2`](https://nlp.johnsnowlabs.com/2026/12/04/flashbert_token_classifier_ner_deid_subentity_v2_en.html) | FlashBERT PHI NER v2 | 26 | 604.8 MB |
| [`flashbert_token_classifier_ner_deid_subentity_v1`](https://nlp.johnsnowlabs.com/2026/12/04/flashbert_token_classifier_ner_deid_subentity_v1_en.html) | FlashBERT PHI NER v1 | 22: all but `ACCOUNT`, `SSN`, `URL` and `VIN` | 604.8 MB |

The entities of v2, v3 and v4 (`getClasses()`):

`ACCOUNT`, `AGE`, `CITY`, `COUNTRY`, `DATE`, `DLN`, `DOCTOR`, `EMAIL`, `HOSPITAL`, `IDNUM`, `IP`, `LICENSE`, `LOCATION`, `MEDICALRECORD`, `ORGANIZATION`, `PATIENT`, `PHONE`, `PLATE`, `PROFESSION`, `SSN`, `STATE`, `STREET`, `URL`, `USERNAME`, `VIN`, `ZIP`

**Example: find the PHI in a note**

```python
document_assembler = DocumentAssembler() \
    .setInputCol("text") \
    .setOutputCol("document")

phi_ner = MedicalFlashBertForTokenClassifier.pretrained("flashbert_token_classifier_ner_deid_subentity_v4", "en", "clinical/models") \
    .setInputCols(["document"]) \
    .setOutputCol("ner_chunk")

pipeline = Pipeline(stages=[document_assembler, phi_ner])

notes = spark.createDataFrame([
    (1, "Discharge summary. Patient Maria Gonzalez, a 67-year-old retired teacher, was admitted to "
        "St. Anne's Medical Center on 03/14/2025 and discharged on 03/21/2025 by physician Alan Whitfield. "
        "Home address: 742 Maple Avenue, Springfield, IL 62704, USA. Contact: (217) 555-0198."),
    (2, "Follow-up in two weeks. Continue the inhaler twice daily and repeat the chest X-ray "
        "if the cough persists."),
], ["id", "text"])
```

*Result*

```text
+-------------------------+----------+----------+
|chunk                    |entity    |confidence|
+-------------------------+----------+----------+
|Maria Gonzalez           |PATIENT   |0.989     |
|67-year-old              |AGE       |0.997     |
|teacher                  |PROFESSION|0.985     |
|St. Anne's Medical Center|HOSPITAL  |0.992     |
|03/14/2025               |DATE      |0.999     |
|03/21/2025               |DATE      |0.999     |
|Alan Whitfield           |DOCTOR    |0.963     |
|742 Maple Avenue         |STREET    |0.983     |
|Springfield              |CITY      |0.987     |
|IL                       |STATE     |0.963     |
|62704                    |ZIP       |0.990     |
|USA                      |COUNTRY   |0.981     |
|(217) 555-0198           |PHONE     |0.994     |
+-------------------------+----------+----------+
```

The second note has no PHI, so it gets no chunk. To mask or obfuscate the entities, pass the chunks to `LightDeIdentification`, which reads the same document column:

```python

deid = LightDeIdentification() \
    .setInputCols(["document", "ner_chunk"]) \
    .setOutputCol("masked") \
    .setMode("mask")

pipeline = Pipeline(stages=[document_assembler, phi_ner, deid])
```

</div><div class="h3-box" markdown="1">

#### More Secure Obfuscation: Keyed, Format-Preserving and Random Fakes

Obfuscation replaces PHI with realistic fakes. This release gives you more control over how these fakes are made:

- fakes keyed with a secret of your own;
- a secure method for IDs, phone numbers and other formatted values;
- random fakes, for when you never need the same fakes again.

These options work in `DeIdentification`, `LightDeIdentification`, `StructuredDeidentification`, `FhirDeIdentification`, `CdaDeIdentification` and `Hl7v2DeIdentification`.

{:.table-model-big}

| Setting | How the fakes are made | Same fakes in the next run? |
| --- | --- | --- |
| Default (no salt) | As in earlier versions, from the original value and the `seed` | Yes, with the same `seed` |
| `setObfuscationSalt(secret)` | From a key derived from the `seed` and your secret; formatted values use the secure method | Yes, with the same `seed` and salt |
| `setConsistentObfuscation(False)` | Random; the same value gets the same fake within one document | No; dates are not affected |

**Keyed fakes with `obfuscationSalt`**

`obfuscationSalt` is an optional secret. When it is set, the following fakes are all derived from a key built from the `seed` and the salt:

- names, locations, professions and the other values picked from the faker lists;
- fake ages;
- random date shifts;
- formatted values (see below).

The fakes then depend on a secret that only you hold, and only the same seed and salt produce the same fakes. Keep the seed and the salt confidential, and use the same values in every run to keep your fakes consistent across runs. The salt is not stored in clear text when the pipeline is saved. Without a salt, every fake is the same as in earlier versions.

```python
import os

deid = DeIdentification() \
    .setInputCols(["sentence", "token", "ner_chunk"]) \
    .setOutputCol("obfuscated") \
    .setMode("obfuscate") \
    .setSeed(2024) \
    .setObfuscationSalt(os.environ["DEID_OBFUSCATION_SALT"])  # read it from a secret store, never write it in code
```

`StructuredDeidentification` takes the same settings as arguments: `obfuscationSalt`, `secureFormattedObfuscation` and `consistentObfuscation`.

**Secure format-preserving fakes for IDs, phone numbers and other formatted values**

Formatted values keep their length and format when they are obfuscated:

- the entities of `sameLengthFormattedEntities`, such as `PHONE`, `ID`, `MEDICALRECORD`, `ZIP`, `SSN`, `ACCOUNT` and `LICENSE`.

The new secure method builds the fake from the whole value, with the key of the seed and the salt. The fake has the same length, separators and letter case as the original, and digits stay digits and letters stay letters. It is never the original value, and similar values get unrelated fakes.

`secureFormattedObfuscation` is on by default but runs only when a salt is set, so pipelines without a salt see no change. To keep the earlier method together with a salt, call `setSecureFormattedObfuscation(False)`.

**Random fakes with `consistentObfuscation=False`**

By default the fakes are consistent: the same value always gets the same fake, for the same `seed` and salt. With `setConsistentObfuscation(False)` the fakes become random:

- **Within a document,** a value always gets the same fake, so the name parts and the references inside a document still match.
- **Across documents and runs,** the fakes change, whatever the `seed` and salt. In `StructuredDeidentification`, every row is a document.
- **Dates are not affected.** They are still shifted by the `seed` (and salt), so the intervals between events are preserved.

The outputs cannot be reproduced, so cache or save them when you use them more than once.

```python
light_deid = LightDeIdentification() \
    .setInputCols(["document", "ner_chunk"]) \
    .setOutputCol("obfuscated") \
    .setMode("obfuscate") \
    .setConsistentObfuscation(False)
```

> **Behavior change:** `consistentObfuscation` is now available in every de-identification annotator, and `True` (the default) keeps the earlier behavior. In earlier versions, `DeIdentification` with `consistentObfuscation=False` only stopped replacing very similar entities of a document with the same fake. Now `False` gives random fakes. If your pipelines set it to `False`, check the new behavior before you upgrade.

</div><div class="h3-box" markdown="1">

#### Per-Row Date Shifts in `StructuredDeidentification`

`StructuredDeidentification` used to shift the dates of every row by one value: the fixed `days`, a random shift, or a shift computed from the `idColumn`. The new `dateShiftColumn` parameter names an integer or string column that holds, for each row, its own number of days, positive or negative. You can then give all rows of a patient the same shift, for example the shift the patient already gets in your other tables and sources.

- The column is used instead of `days`, `useRandomDateDisplacement` and the `idColumn`-based shift.
- `TIMESTAMP` and `TIMESTAMP_WITH_TIMEZONE` values move by the same number of days, used instead of `seconds`.
- A row with `0` keeps its dates.
- A row without a value (null or empty) is shifted as if the column were not set.
- A value that is not a whole number of days stops the run with an error.

```python
df = spark.createDataFrame([
    ("ID_1", "01/10/1998", 10),
    ("ID_2", "01/10/1998", -20),
    ("ID_3", "01/10/1998", None),
], ["ID", "DOB", "SHIFT"])

obfuscator = StructuredDeidentification(
    spark=spark,
    columns={"DOB": "DATE"},
    columnsSeed={"DOB": 3},
    obfuscateRefSource="faker",
    days=9,
    dateShiftColumn="SHIFT"
)

result = obfuscator.obfuscateColumns(df, outputAsArray=False, overwrite=False, suffix="_OBF")
```

*Result*

```text
+----+----------+-----+----------+
|ID  |DOB       |SHIFT|DOB_OBF   |
+----+----------+-----+----------+
|ID_1|01/10/1998|10   |11/10/1998|
|ID_2|01/10/1998|-20  |11/09/1998|
|ID_3|01/10/1998|null |10/10/1998|
+----+----------+-----+----------+
```

The third row has no shift, so it moves by `days` (9). The parameter is off by default, so existing pipelines are not affected.

</div><div class="h3-box" markdown="1">

#### FlashBERT PHI NER Benchmarks: Accuracy and Speed Against the Document-Wise De-identification Pipelines

The new `clinical_deidentification_flashbert_subentity_v4` pipeline, which finds PHI with `MedicalFlashBertForTokenClassifier` and FlashBERT PHI NER v4, was compared with the document-wise clinical de-identification pipelines of Healthcare NLP on **11,462 PHI spans**. It was run in two ways: on whole notes, and sentence by sentence.

- **Precision**: the share of the detected spans that are PHI.
- **Recall**: the share of the PHI spans that are detected.
- **Missed PHI spans**: the PHI spans that are not detected; fewer is better.

Bold is the best in each column.

{:.table-model-big}

| Model or pipeline | Precision | Recall | F1 | Missed PHI spans |
|:---|---:|---:|---:|---:|
| `clinical_deidentification_flashbert_subentity_v4`, whole notes | **98.7%** | 97.0% | **97.8%** | 343 |
| `clinical_deidentification_flashbert_subentity_v4`, sentences | 97.3% | 96.6% | 97.0% | 387 |
| [`clinical_deidentification_docwise_benchmark_optimized_v2`](https://nlp.johnsnowlabs.com/2025/12/14/clinical_deidentification_docwise_benchmark_optimized_v2_en.html) | 94.2% | 96.0% | 95.1% | 463 |
| [`clinical_deidentification_docwise_benchmark_large_v2`](https://nlp.johnsnowlabs.com/2025/12/14/clinical_deidentification_docwise_benchmark_large_v2_en.html) | 90.6% | **99.0%** | 94.6% | **114** |
| [`clinical_deidentification_docwise_benchmark_medium_v2`](https://nlp.johnsnowlabs.com/2025/12/14/clinical_deidentification_docwise_benchmark_medium_v2_en.html) | 90.1% | 98.0% | 93.9% | 234 |
| [`clinical_deidentification_docwise_zeroshot_medium`](https://nlp.johnsnowlabs.com/2025/12/14/clinical_deidentification_docwise_zeroshot_medium_en.html) | 89.5% | 96.6% | 92.9% | 386 |

**On whole notes, `clinical_deidentification_flashbert_subentity_v4` has the highest precision (98.7%) and the highest F1 (97.8%) of this comparison. Its F1 is 2.7 points above the best pipeline, `clinical_deidentification_docwise_benchmark_optimized_v2`, and its precision 4.5 points above it. It misses 343 PHI spans, about 26% fewer than that pipeline (463).**

- **Whole notes beat sentences on every metric**: 1.4 points more precision, 0.4 points more recall, 0.8 points more F1 and 44 fewer missed PHI spans. On a whole note, the model sees the context of every sentence.
- **Higher precision keeps more of the clinical content**: fewer words that are not PHI are taken for PHI, so fewer of them are masked or replaced.
- **When recall matters most**, `clinical_deidentification_docwise_benchmark_large_v2` remains the strongest option of this comparison: it finds 99.0% of the PHI spans and misses only 114. Choose by the residual PHI risk that you can accept and by how much of the clinical content you need to keep.

> The accuracy results are at the PHI span level. They measure PHI detection, not end-to-end de-identification compliance or the residual privacy risk of a document. The [Benchmarks page](https://nlp.johnsnowlabs.com/docs/en/benchmark#clinical-de-identification--most-up-to-date-pipelines) reports token-level scores and runtimes for several of these pipelines.

**Speed**

Throughput is measured end to end, in words per second, on one H100 GPU and on a 16-core CPU; higher is better. The span F1 of the table above is repeated to show speed and accuracy together. Bold is the best in each column.

{:.table-model-big}

| Model or pipeline | Span F1 | GPU, one H100 (words/s) | CPU, 16 cores (words/s) |
|:---|---:|---:|---:|
| `clinical_deidentification_flashbert_subentity_v4`, whole notes | **97.8%** | **61,579** | 3,072 |
| `clinical_deidentification_flashbert_subentity_v4`, sentences | 97.0% | 2,172 | 1,891 |
| `clinical_deidentification_docwise_benchmark_optimized_v2` | 95.1% | 351 | **5,070** |
| `clinical_deidentification_docwise_benchmark_large_v2` | 94.6% | 714 | 238 |
| `clinical_deidentification_docwise_benchmark_medium_v2` | 93.9% | 725 | 615 |
| `clinical_deidentification_docwise_zeroshot_medium` | 92.9% | 43,988 | 666 |

**On GPU, `clinical_deidentification_flashbert_subentity_v4` on whole notes is both the fastest and the most accurate option: 61,579 words per second, 1.4 times `clinical_deidentification_docwise_zeroshot_medium` and about 85 to 175 times the other document-wise pipelines.**

- **On CPU**, `clinical_deidentification_docwise_benchmark_optimized_v2` is the fastest (5,070 words per second). `clinical_deidentification_flashbert_subentity_v4` on whole notes processes 3,072 words per second with 2.7 points more F1, and is about 5 to 19 times faster than the other pipelines.
- **Whole notes are also faster than sentences**: about 28 times on GPU (61,579 against 2,172 words per second) and 1.6 times on CPU (3,072 against 1,891).

</div><div class="h3-box" markdown="1">

#### PHI Guard 150M Benchmarks

Results of `phi_guard_150m_dm_v1` reported by the model authors, with the labels at the 0.5 cut-off and no calibration.

**PHI Leak Detection**

Does a de-identified note still leak PHI? PR-AUC with a leak as the positive class, the share of leaking notes flagged (leaks caught), and the share of clean notes flagged (false alarms).

{:.table-model-big}

| Test set | Notes | Leak PR-AUC | Leaks caught | False alarms |
|:---|---:|---:|---:|---:|
| PHI Guard v5 test | 8,316 | 0.9950 | 99.3% | 7.8% |
| Pipeline test | 4,414 | 0.9929 | 95.8% | 3.4% |
| Long-note test | 543 | 0.9623 | 89.8% | 11.6% |
| Held-out corpus | 1,571 | 0.9925 | 97.6% | 4.8% |

**Harmful Leaks and Richness**

- `harmful`: PR-AUC from 0.9825 to 0.9989, depending on the test set.
- `richness`: the exact level is predicted for 92.0% of the notes.

> These results are reported by the model authors. The labels use a cut-off of 0.5; when your release process needs to catch nearly every leak, choose a lower cut-off on the probability in the metadata, on validation data of your own.

</div><div class="h3-box" markdown="1">

#### PHI Guard Benchmarks: PHI Guard Small and PHI Guard Nano

The PHI Guard benchmarks of the 7.0.1 release, from the [Decision Models documentation](https://nlp.johnsnowlabs.com/docs/en/LLMs/decision_models), now include two more models: **PHI Guard Small** and **PHI Guard Nano**.

- Both return the nine outputs of PHI Guard v0.7: leak, harmful, richness (at least levels 1 to 6) and raw.
- PHI Guard Small is the most accurate PHI gate and runs on a GPU.
- PHI Guard Nano is its compact version. It runs on a small GPU or on CPU, and is also trained on noisy (OCR-style) text.

The test sets are the same as in 7.0.1, so the results of all models can be compared.

> These results are reported by the model authors on their own setup. They have not been reproduced with `phi_guard_nano_400m_v1` in Healthcare NLP, whose scores can differ. That model also has no `raw` mode, so the Raw Notes results below do not apply to it. Validate it on data of your own before relying on it.

{:.table-model-big}

| Model Name | Best for | Runs on | Recommended Memory | Max Sequence Length | Supported Platforms |
|:---|:---|:---|:---|:---|:---|
| PHI Guard Small | Highest accuracy PHI gate: leak, harm, richness and raw | GPU | ~16 GB GPU VRAM | 16K | On-Premise, AWS, Azure, Databricks, Snowflake |
| PHI Guard Nano | Compact PHI gate; runs on a small GPU or on CPU | GPU or CPU | ~2 GB GPU VRAM | 8K | On-Premise, AWS, Azure, Databricks, Snowflake |

Note: Recommended memory assumes half-precision (bf16) weights plus working memory at the maximum sequence length.

**PHI Leak Detection**

Does a de-identified note still leak PHI? The table gives the PR-AUC with a leak as the positive class. "Public sets" is the mean of four public datasets. The last column counts the clean notes wrongly flagged at the 0.5 cut-off on the main set; fewer is better. Bold is the best in each column.

![PHI leak detection: PR-AUC by test set](https://nlp.johnsnowlabs.com/en/LLMs/images/phi_leak_by_set.png)

{:.table-model-big}

| Model | Main | Held-out | Long notes | Public sets | Clean notes flagged, main |
|:---|---:|---:|---:|---:|---:|
| PHI Guard v0.7 | 0.986 | 0.982 | 0.933 | 0.753 | 91 |
| PHI Guard v0.6 | 0.985 | 0.982 | 0.929 | 0.748 | 91 |
| PHI Guard Masked v0.6 | 0.985 | 0.980 | 0.929 | 0.748 | 96 |
| PHI Guard v0.7 Fast | 0.978 | 0.970 | 0.888 | 0.679 | 113 |
| PHI Guard v0.6 Fast | 0.960 | 0.959 | 0.893 | 0.733 | 384 |
| PHI Guard Small | **0.994** | **0.992** | 0.965 | **0.811** | **26** |
| PHI Guard Nano | 0.992 | 0.981 | **0.966** | 0.809 | 41 |

**PHI Guard Small is the best on the main, held-out and public sets, with 26 false alarms on the main set where PHI Guard v0.7 has 91. PHI Guard Nano is the best on long notes (0.966), and both lead the CPU models on the public sets by more than 0.05.**

**Harmful Leaks**

The table gives the harmful PR-AUC, and the share of harmless-only leaks wrongly flagged at 0.5 on the main set; lower is better. The v0.6 models have no harm output, so the v0.6 leak score stands in.

{:.table-model-big}

| Model | Main | Held-out | Long notes | Harmless-only leaks flagged, main |
|:---|---:|---:|---:|---:|
| PHI Guard v0.6 (leak score) | 0.962 | 0.779 | 0.904 | 70% |
| PHI Guard v0.7 | **0.980** | 0.883 | 0.928 | 38% |
| PHI Guard v0.7 Fast | 0.977 | 0.885 | **0.936** | 21% |
| PHI Guard Small | 0.977 | **0.892** | 0.855 | 3.9% |
| PHI Guard Nano | 0.970 | 0.880 | 0.883 | **0.5%** |

**PHI Guard Small and PHI Guard Nano rarely call a harmless leak harmful: 3.9% and 0.5% of the harmless-only leaks, against 38% for PHI Guard v0.7.**

**Raw Notes**

Does a raw note contain any PHI? The table gives the PR-AUC on the test split and on held-out notes, and the notes wrongly flagged or missed at 0.5 on the test split.

{:.table-model-big}

| Model | Test PR-AUC | False positives | False negatives | Held-out PR-AUC |
|:---|---:|---:|---:|---:|
| PHI Guard Raw v0.6 | 0.9993 | 29 | 38 | 0.9984 |
| PHI Guard v0.7 | 0.9992 | 28 | 42 | 0.9986 |
| PHI Guard v0.7 Fast | 0.9993 | 47 | 42 | 0.9973 |
| PHI Guard Small | **0.9997** | **15** | 39 | **0.9998** |
| PHI Guard Nano | **0.9997** | 21 | **17** | 0.9996 |

**Richness**

How much PHI does a note expose? The table gives the level error (MAE, lower is better) and the rank correlation (rho, higher is better) on masked notes. The last two columns are held-out raw notes.

{:.table-model-big}

| Model | Main MAE | Main rho | Held-out MAE | Held-out rho | Long MAE | Long rho | Raw MAE | Raw rho |
|:---|---:|---:|---:|---:|---:|---:|---:|---:|
| PHI Guard Richness v0.6 | 0.137 | 0.859 | 0.325 | 0.902 | 0.245 | 0.773 | 0.265 | 0.954 |
| PHI Guard v0.7 | 0.140 | 0.866 | 0.303 | 0.909 | 0.238 | 0.755 | 0.238 | 0.956 |
| PHI Guard v0.7 Fast | 0.162 | 0.850 | 0.372 | 0.894 | 0.271 | 0.715 | 0.301 | 0.949 |
| PHI Guard Small | **0.084** | **0.887** | **0.130** | **0.952** | **0.141** | **0.826** | 0.146 | **0.965** |
| PHI Guard Nano | 0.097 | 0.871 | 0.161 | 0.942 | 0.158 | 0.792 | **0.117** | 0.964 |

**Speed per Note**

The CPU models use one thread and a 1 KB note. The GPU models run batched on a 24 GB GPU.

![PHI leak detection: time per note](https://nlp.johnsnowlabs.com/en/LLMs/images/phi_speed.png)

{:.table-model-big}

| Model | Runs on | Per note (ms) | One million notes |
|:---|:---|---:|---:|
| PHI Guard v0.6 | CPU, one thread (ONNX) | 5.3 | 1.5 h |
| PHI Guard v0.6 Fast | CPU, one thread (ONNX) | 1.2 | 20 min |
| PHI Guard Masked v0.6 | CPU, one thread (ONNX) | 5.4 | 1.5 h |
| PHI Guard Raw v0.6 | CPU, one thread (ONNX) | 5.4 | 1.5 h |
| PHI Guard Richness v0.6 | CPU, one thread (ONNX) | 5.4 | 1.5 h |
| PHI Guard v0.7 | CPU, one thread (ONNX) | 6.4 | 1.8 h |
| PHI Guard v0.7 Fast | CPU, one thread (ONNX) | 1.3 | 21.7 min |
| PHI Guard Small | GPU (24 GB) | 40 | ~10-12 h |
| PHI Guard Nano | CPU (16 cores) | 198 | 56 h |
| PHI Guard Nano | GPU (24 GB) | 24 | 6.7 h |

The CPU PHI Guard models remain the fastest option. PHI Guard Small and PHI Guard Nano trade speed for accuracy.

</div><div class="h3-box" markdown="1">

#### Medical Decision Models (DMs) Against Frontier API Models

The Medical DM benchmark of the [Decision Models documentation](https://nlp.johnsnowlabs.com/docs/en/LLMs/decision_models) has been extended and rerun against the cheapest frontier API models on the market: GPT-6 Luna, Claude Haiku 5.5 and Gemini 3.8 Flash, plus Jev 1.14. Every model answered the same questions about the same documents: 56 evaluation sets in 11 task groups.

- **95.7%**: the average accuracy of Medical DM Small over the 56 sets. The best API model scores 90.3%.
- **89.0%**: the average accuracy of Medical DM Nano over the 56 sets. The API models range from 84.9% to 90.3%.

> The task groups, the evaluation sets and the metric (accuracy, instead of the mean of accuracy and macro precision, recall and F1) differ from the Medical DM benchmark of the 7.0.1 release notes, so the scores of the two cannot be compared.

> These results, and the speed and cost figures in the next section, are reported by the model authors on their own setup. They have not been reproduced with the Medical Decision Models of this release in Healthcare NLP (`medical_dm_400m_v1` and the experimental `medical_dm_nano_400m_v1`), whose scores can differ. Validate them on data of your own before relying on them.

{:.table-model-big}

| Model Name | Best for | Runs on | Recommended Memory | Max Sequence Length | Supported Platforms |
|:---|:---|:---|:---|:---|:---|
| Medical DM Small | Highest average accuracy across the eleven task groups | GPU | ~16 GB GPU VRAM | 16K | On-Premise, AWS, Azure, Databricks, Snowflake |
| Medical DM Nano | Compact; runs on a single small GPU or on CPU | GPU or CPU | ~2 GB GPU VRAM | 8K | On-Premise, AWS, Azure, Databricks, Snowflake |

**Task groups**

{:.table-model-big}

| Task group | What the model decides |
|:---|:---|
| Cancer registry abstraction | Registry fields from a pathology report: organ, tumor type, grade, TNM categories, stage, margins, lymphovascular invasion, receptors. A field the report never states is returned as not stated. |
| Care-quality measure checks | Evidence questions on patient charts for adult care-quality measures: eligibility, exclusions, time windows, medicines and tests. |
| Coding and payer-policy review | Whether a diagnosis or a prior-authorization request is supported under a rule written into the question. |
| Patient cohort selection | Whether a patient has each condition on a list: present, possible, absent or not documented. |
| Clinical trial eligibility | Demographic gate, inclusion or exclusion, specialty, numeric thresholds and time windows. |
| Clinical note review | Chart review of a clinical note: note type, age group, tobacco use, allergies, diabetes, kidney function, anticoagulation, cancer status. |
| Hospital risk prediction | Readmission and ICU outcome questions. |
| Drug safety | For one drug and one event: onset, severity, attribution, action taken, and the outcome of stopping and restarting the drug. |
| General clinical decision tasks | Evidence sufficiency, reconciliation, temporal relevance, reliability, attribution, escalation, causality, trajectory and more. |
| Finding relevant cancer evidence | Whether a document or passage in an oncology record is relevant to a registry abstract, whether it adds anything new, and which fields it states. |
| PHI detection | Whether a de-identified note still leaks PHI, whether a raw note holds any, how much a note exposes, and whether a leak is harmful. |

**How we tested**

{:.table-model-big}

| | |
|:---|:---|
| Datasets | 56, in 11 task groups |
| Documents | 9,526 |
| Questions | 14,587 |
| Question types | Yes or no 6,677 (46%), pick one option 6,195 (42%), score 1,715 (12%) |
| Document length | 1,296 words on average |
| Size of one request | about 1,400 words on average, including the question text and options |

How each model was run:

- **API models.** Each API model received the document and all of its questions in one request, with the options spelled out, and replied with the chosen option only.
  - The temperature was 0.
  - GPT-6 Luna and Claude Haiku 5.5 ran with reasoning off.
  - Gemini 3.8 Flash always reasons, so it ran at low effort.
- **Medical DMs.** The Medical DMs read the same document and question and score every option directly. Yes or no questions use a 0.5 cut-off, and the other questions take the highest-scoring option.
- **Scoring.** Accuracy is the share of questions answered correctly in each dataset, averaged within each task group. The Overall row is the average over all 56 datasets.

**Accuracy**

![Medical DMs: accuracy by task group](https://nlp.johnsnowlabs.com/en/LLMs/images/dm_by_task.png)

![Medical DMs and API models: average accuracy over all 56 evaluation sets](https://nlp.johnsnowlabs.com/en/LLMs/images/dm_frontier_accuracy.png)

Accuracy (%) by task group. Bold is the best score in the row. The first two columns are John Snow Labs models (*).

{:.table-model-big}

| Task group | Medical DM Small * | Medical DM Nano * | GPT-6 Luna | Claude Haiku 5.5 | Gemini 3.8 Flash | Jev 1.14 |
|:---|---:|---:|---:|---:|---:|---:|
| Cancer registry abstraction | **98.8** | 96.8 | 94.3 | 91.3 | 95.3 | 89.9 |
| Care-quality measure checks | 93.6 | 90.0 | 83.4 | 74.5 | **98.1** | 83.6 |
| Coding and payer-policy review | **98.3** | 88.5 | 96.3 | 89.4 | 97.6 | 92.9 |
| Patient cohort selection | 98.7 | 96.9 | **99.1** | 97.0 | **99.1** | 98.0 |
| Clinical trial eligibility | **97.5** | 85.2 | 94.2 | 92.8 | 95.2 | 94.7 |
| Clinical note review | **97.8** | 96.5 | 96.4 | 93.7 | 96.9 | 94.4 |
| Hospital risk prediction | 88.4 | **89.1** | 85.6 | 88.1 | 88.6 | 87.4 |
| Drug safety | 94.9 | 92.5 | 94.6 | 88.3 | **95.7** | 92.8 |
| General clinical decision tasks | **96.0** | 85.7 | 88.8 | 87.1 | 87.5 | 89.3 |
| Finding relevant cancer evidence | **95.3** | 88.9 | 85.3 | 83.3 | 88.6 | 82.6 |
| PHI detection | **93.8** | 90.1 | 72.4 | 59.3 | 87.1 | 74.7 |
| Overall (56 sets) | **95.7** | 89.0 | 88.2 | 84.9 | 90.3 | 87.6 |

**Medical DM Small has the highest score in 7 of the 11 task groups. Gemini 3.8 Flash is the strongest API model: it leads on care-quality measure checks and drug safety, and shares the top score on patient cohort selection. It is also the most expensive, as the cost comparison below shows. Medical DM Nano leads on hospital risk prediction.**

</div><div class="h3-box" markdown="1">

#### Medical Decision Models (DMs): Cost per Million Notes

Medical DM Small processes about 40 ms per note, and Medical DM Nano about 24 ms, on a GPU with 24 GB memory.

{:.table-model-big}

| Metric | Medical DM Nano | Medical DM Small |
|:---|---:|---:|
| Hardware | GPU (24 GB) | GPU (24 GB) |
| Processing time per note | 24 ms | 40 ms |
| Runtime per 1 million notes | ~6-7 hours | ~10-12 hours |
| Assumed GPU cost per hour | $1.30 | $1.30 |
| Estimated cost per 1 million notes | **$7.80-$9.10** | $13.00-$15.60 |

**Comparison with Other Decision Models**

Medical DM Small is the reference: 40 ms per note, about 11 hours per 1 million notes. Every other model was measured on the same notes, on the smallest GPU it fits on, and is shown at the same scale, so the ratios between models are the measured ratios. The accuracy is the average over the evaluation sets of the benchmark above.

{:.table-model-big}

| Model | GPU used (price per hour) | Average accuracy (%) | Time per 1 million notes | Cost per 1 million notes |
|:---|:---|---:|---:|---:|
| Medical DM Nano * | A10 24 GB ($1.30) | 89.0 | ~6.5 hours | ~$8.45 |
| JEV-Gemma4-26B-A4B | H100 80 GB ($4.20) | 87.9 | ~2.4 hours | ~$10.20 |
| Medical DM Small * | A10 24 GB ($1.30) | 95.7 | ~11 hours | ~$14.30 |
| Kev 9B | A10 24 GB ($1.30) | 85.8 | ~23 hours | ~$29.70 |
| JEV-27B | H100 80 GB ($4.20) | 93.1 | ~14 hours | ~$57.80 |
| Jev-Omni 12B | A100 40 GB ($1.99) | 87.1 | ~42 hours | ~$83.70 |
| StartLux 35B-A3B | H100 80 GB ($4.20) | 88.2 | ~20 hours | ~$85.80 |

![Medical DMs: accuracy against cost](https://nlp.johnsnowlabs.com/en/LLMs/images/dm_pareto.png)

**Medical DM Small has the highest accuracy of the models compared, and Medical DM Nano the lowest cost; no other model beats either of them on both. JEV-27B, the next-highest scoring model, needs an 80 GB H100 and costs about 4 times as much per million notes as Medical DM Small ($57.80 against $14.30).**

**Comparison with Frontier API Models**

For the API models, the cost is what OpenRouter actually billed for the same evaluation documents, at list prices on 26 November 2026. Each document was sent once, with all of its questions.

![Medical DMs and API models: cost to process one million notes](https://nlp.johnsnowlabs.com/en/LLMs/images/dm_frontier_cost.png)

{:.table-model-big}

| Model | Where it runs | Speed | Cost per 1M notes |
|:---|:---|:---|---:|
| Medical DM Nano * | Your GPU (24 GB) | 24 ms per note, 6-7 h per 1M | $7.80-$9.10 |
| Medical DM Small * | Your GPU (24 GB) | 40 ms per note, 10-12 h per 1M | $13.00-$15.60 |
| Jev 1.14 | Cloud API | 0.95 s per request | $38 |
| GPT-6 Luna | Cloud API | 1.21 s per request | $80 |
| Claude Haiku 5.5 | Cloud API | 1.11 s per request | $120 |
| Gemini 3.8 Flash | Cloud API | 3.71 s per request | $934 |

**Medical DM Small costs roughly 3 to 65 times less than the API models for the same notes, and Medical DM Nano roughly 4 to 110 times less.**

Why some API models cost more:

- **Long requests.** GPT-6 Luna and Claude Haiku 5.5 list at $0.10 per million input tokens and $0.50 per million output tokens. They still cost 6 and 8 times as much as Medical DM Small, because a clinical note plus its questions averages about 1,400 words.
- **Reasoning tokens.** Gemini 3.8 Flash always reasons: 86% of its output tokens were reasoning tokens, which is why it costs the most.

**Checking De-identified Notes for Leftover PHI**

Every model was asked the PHI Guard question: does a de-identified note still contain a name, ID, contact detail, date or location that should have been removed? The test used 1,200 notes from the PHI Guard benchmark: 585 with a leak and 615 clean.

{:.table-model-big}

| Model | Leaks caught | Clean notes flagged | Precision |
|:---|---:|---:|---:|
| Medical DM Small * | 555 of 585 (95%) | 32 of 615 (5%) | 95% |
| Medical DM Nano * | 556 of 585 (95%) | 69 of 615 (11%) | 89% |
| PHI Guard v0.7 * | 550 of 585 (94%) | 71 of 615 (12%) | 89% |
| Gemini 3.8 Flash | 521 of 585 (89%) | 29 of 615 (5%) | 95% |
| Jev 1.14 | 550 of 585 (94%) | 202 of 615 (33%) | 73% |
| GPT-6 Luna | 525 of 585 (90%) | 208 of 615 (34%) | 72% |
| Claude Haiku 5.5 | 572 of 585 (98%) | 471 of 615 (77%) | 55% |

![Medical DMs, PHI Guard and API models: cost to check one million notes for leftover PHI](https://nlp.johnsnowlabs.com/en/LLMs/images/dm_frontier_phi_cost.png)

A clean note that is flagged is a false alarm that a person has to review, so precision matters as much as catching leaks.

- **Claude Haiku 5.5** catches the most leaks, but flags more than three in four clean notes.
- **Medical DM Small** catches 95% of the leaks and flags 5% of the clean notes. Gemini 3.8 Flash matches its precision, at roughly 55 times the cost per note.
- **PHI Guard v0.7**, which runs in the Healthcare NLP library on CPU, catches 94% of the leaks and flags 12%. On one CPU thread it needs about 1.8 hours per million notes, about $0.07 at $0.04 per CPU hour, and it returns nine outputs per note in that time.

A leak checker that runs locally has one more advantage: an API-based checker has to send every note to a third party, including the notes that still contain the PHI you are trying to catch.

> The GPU hourly rates of $1.30 (A10, 24 GB), $1.99 (A100, 40 GB) and $4.20 (H100, 80 GB) are illustrative pricing assumptions and are not official John Snow Labs prices. The estimated compute cost is **runtime (hours) × GPU hourly rate**. It covers GPU compute only, not storage, networking, orchestration or other infrastructure; actual costs depend on the GPU instance, the cloud provider and the deployment.

</div><div class="h3-box" markdown="1">

#### New Blog Posts & Technical Deep Dives

- [PHI Guard decision models check millions of de-identified notes for leftover PHI at a fraction of frontier API cost](https://medium.com/john-snow-labs/phi-guard-leftover-phi-frontier-api-cost-14764467cde9): This post compares the nine PHI Guard models with four APIs on the same 1,200 de-identified notes, 585 with a leak and 615 clean. PHI Guard Tiny (`phi_guard_3m_v0.7`) catches 94% of leaks and flags 12% of clean notes on one CPU thread. Claude Haiku 5.5 flags 77% of clean notes. On internal hard cases, PHI Guard Small reaches 0.994 leak PR-AUC and flags 26 clean notes on the main set.
- [Medical decision models answer clinical questions on a million notes in hours](https://medium.com/john-snow-labs/medical-decision-models-for-clinical-text-2c80fd64c07a): This post follows a breast pathology report through Medical DM Small, which returns the tumor grade with a probability of 0.99 and sends answers below 0.80 to a registrar. Medical DM Small averages 0.917 and Medical DM Nano 0.901 across nine clinical task areas on internal hard cases.

</div><div class="h3-box" markdown="1">

#### Updated Notebooks And Demonstrations For Making Healthcare NLP Easier To Navigate And Understand

- New [FlashBERT PHI NER](https://github.com/JohnSnowLabs/spark-nlp-workshop/blob/master/tutorials/Certification_Trainings/Healthcare/1.10.FlashBERT_PHI_NER.ipynb) Notebook
  This notebook covers `MedicalFlashBertForTokenClassifier` with `flashbert_token_classifier_ner_deid_subentity_v4`, the model `pretrained()` loads when no name is given. It finds the PHI spans in a note, masks and obfuscates them with `DeIdentification` on the whole document and sentence by sentence, obfuscates them with `LightDeIdentification`, and compares v4 with v1. v1 detects 22 entity types; v4 detects those 22 plus `ACCOUNT`, `SSN`, `URL`, and `VIN`.

</div><div class="h3-box" markdown="1">

#### We Have Added And Updated A Substantial Number Of New Clinical Models And Pipelines, Further Solidifying Our Offering In The Healthcare Domain.

+ `phi_guard_150m_dm_v1`
+ `phi_guard_150m_dm_v1_int8`
+ `phi_guard_nano_400m_v1`
+ `medical_dm_400m_v1`
+ `medical_dm_nano_400m_v1`
+ `flashbert_token_classifier_ner_deid_subentity_v1`
+ `flashbert_token_classifier_ner_deid_subentity_v2`
+ `flashbert_token_classifier_ner_deid_subentity_v3`
+ `flashbert_token_classifier_ner_deid_subentity_v4`
+ `clinical_deidentification_flashbert_subentity_v4`

</div><div class="h3-box" markdown="1">


## Previous versions

</div>
{%- include docs-healthcare-pagination.html -%}
