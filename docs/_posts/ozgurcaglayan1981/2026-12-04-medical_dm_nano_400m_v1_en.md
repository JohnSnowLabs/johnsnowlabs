---
layout: model
title: Medical Decision Model Nano 400M - Clinical Text Classification
author: John Snow Labs
name: medical_dm_nano_400m_v1
date: 2026-12-04
tags: [clinical, healthcare, classification, decision_model, onnx, licensed, en]
task: Text Classification
language: en
edition: Healthcare NLP 7.0.2
spark_version: 3.4
supported: true
annotator: DecisionModel
article_header:
  type: cover
use_language_switcher: "Python-Scala-Java"
---

## Description

Medical Decision Model Nano 400M classifies a clinical note by answering the question you set. Copy the stage once for each question, and use setKind to choose the kind of question.

**Noul** answers No or Yes. The metadata stores raw logits, not the chance that the answer is Yes.

**Choice** returns one of the options you pass. Use it when the answer is a single label from a list, such as the purpose of the note.

The model does not find spans and it does not change the note. Rounded size: about 400 million parameters.

{:.btn-box}
<button class="button button-orange" disabled>Live Demo</button>
<button class="button button-orange" disabled>Open in Colab</button>
[Download](https://s3.amazonaws.com/auxdata.johnsnowlabs.com/clinical/models/medical_dm_nano_400m_v1_en_7.0.2_3.4_1796416916184.zip){:.button.button-orange.button-orange-trans.arr.button-icon.hidden}
[Copy S3 URI](s3://auxdata.johnsnowlabs.com/clinical/models/medical_dm_nano_400m_v1_en_7.0.2_3.4_1796416916184.zip){:.button.button-orange.button-orange-trans.button-icon.button-copy-s3}

## How to use



<div class="tabs-box" markdown="1">
{% include programmingLanguageSelectScalaPythonNLU.html %}
  
```python
document = (
    DocumentAssembler()
    .setInputCol("text")
    .setOutputCol("document")
)

decision = DecisionModel.pretrained("medical_dm_nano_400m_v1", "en", "clinical/models")

yes_no = (
    decision.copy()
    .setKind("noul")
    .setQuestion("Does the note describe a follow-up visit?")
    .setInputCols(["document"])
    .setOutputCol("yes_no")
)

purpose = (
    decision.copy()
    .setKind("choice")
    .setQuestion("What is the purpose of the note?")
    .setOptions(["follow-up visit", "readmission", "medication refill"])
    .setInputCols(["document"])
    .setOutputCol("purpose")
)

# One note, two questions. Row 1 is a follow-up. Row 2 is a readmission. Row 3 is a medication refill.
notes = spark.createDataFrame([
    (1, "Maria Delgado was seen today for a scheduled follow-up of type 2 diabetes. Home glucose readings have stayed in range, and she reports no new symptoms. Continue the current medicines and return in six months."),
    (2, "James Okonkwo was discharged two days ago after pneumonia. He returned tonight with worsening shortness of breath and a fever of 39.1 C, and he was readmitted to the medical ward."),
    (3, "Priya Shah has no lisinopril left and her blood pressure was 168/98 this morning. She asked for a refill today. The nurse will send the prescription this afternoon."),
], ["id", "text"])

scored = (
    Pipeline(stages=[document, yes_no, purpose])
    .fit(notes)
    .transform(notes)
)
```

{:.jsl-block}
```python
document = (
    nlp.DocumentAssembler()
    .setInputCol("text")
    .setOutputCol("document")
)

decision = medical.DecisionModel.pretrained("medical_dm_nano_400m_v1", "en", "clinical/models")

yes_no = (
    decision.copy()
    .setKind("noul")
    .setQuestion("Does the note describe a follow-up visit?")
    .setInputCols(["document"])
    .setOutputCol("yes_no")
)

purpose = (
    decision.copy()
    .setKind("choice")
    .setQuestion("What is the purpose of the note?")
    .setOptions(["follow-up visit", "readmission", "medication refill"])
    .setInputCols(["document"])
    .setOutputCol("purpose")
)

# One note, two questions. Row 1 is a follow-up. Row 2 is a readmission. Row 3 is a medication refill.
notes = spark.createDataFrame([
    (1, "Maria Delgado was seen today for a scheduled follow-up of type 2 diabetes. Home glucose readings have stayed in range, and she reports no new symptoms. Continue the current medicines and return in six months."),
    (2, "James Okonkwo was discharged two days ago after pneumonia. He returned tonight with worsening shortness of breath and a fever of 39.1 C, and he was readmitted to the medical ward."),
    (3, "Priya Shah has no lisinopril left and her blood pressure was 168/98 this morning. She asked for a refill today. The nurse will send the prescription this afternoon."),
], ["id", "text"])

scored = (
    nlp.Pipeline(stages=[document, yes_no, purpose])
    .fit(notes)
    .transform(notes)
)
```
```scala
val document = new DocumentAssembler()
    .setInputCol("text")
    .setOutputCol("document")

val decision = DecisionModel.pretrained("medical_dm_nano_400m_v1", "en", "clinical/models")

val yesNo = decision.copy()
    .setKind("noul")
    .setQuestion("Does the note describe a follow-up visit?")
    .setInputCols(Array("document"))
    .setOutputCol("yes_no")

val purpose = decision.copy()
    .setKind("choice")
    .setQuestion("What is the purpose of the note?")
    .setOptions(Array("follow-up visit", "readmission", "medication refill"))
    .setInputCols(Array("document"))
    .setOutputCol("purpose")

// One note, two questions. Row 1 is a follow-up. Row 2 is a readmission. Row 3 is a medication refill.
val notes = Seq(
    (1, "Maria Delgado was seen today for a scheduled follow-up of type 2 diabetes. Home glucose readings have stayed in range, and she reports no new symptoms. Continue the current medicines and return in six months."),
    (2, "James Okonkwo was discharged two days ago after pneumonia. He returned tonight with worsening shortness of breath and a fever of 39.1 C, and he was readmitted to the medical ward."),
    (3, "Priya Shah has no lisinopril left and her blood pressure was 168/98 this morning. She asked for a refill today. The nurse will send the prescription this afternoon.")
).toDF("id", "text")

val scored = new Pipeline()
    .setStages(Array(document, yesNo, purpose))
    .fit(notes)
    .transform(notes)
```
</div>

## Results

```bash
| Note                                                                                                                                                                                                             | Does the note describe a follow-up visit?   | What is the purpose of the note?   |
|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:--------------------------------------------|:-----------------------------------|
| Maria Delgado was seen today for a scheduled follow-up of type 2 diabetes. Home glucose readings have stayed in range, and she reports no new symptoms. Continue the current medicines and return in six months. | Yes                                         | follow-up visit                    |
| James Okonkwo was discharged two days ago after pneumonia. He returned tonight with worsening shortness of breath and a fever of 39.1 C, and he was readmitted to the medical ward.                              | No                                          | readmission                        |
| Priya Shah has no lisinopril left and her blood pressure was 168/98 this morning. She asked for a refill today. The nurse will send the prescription this afternoon.                                             | No                                          | medication refill                  |
```

{:.model-param}
## Model Information

{:.table-model}
|---|---|
|Model Name:|medical_dm_nano_400m_v1|
|Compatibility:|Healthcare NLP 7.0.2+|
|License:|Licensed|
|Edition:|Official|
|Input Labels:|[document]|
|Output Labels:|[decision]|
|Language:|en|
|Size:|1.6 GB|
