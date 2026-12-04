---
layout: model
title: FlashBERT PHI NER v4 - Subentity De-identification
author: John Snow Labs
name: flashbert_token_classifier_ner_deid_subentity_v4
date: 2026-12-04
tags: [clinical, healthcare, ner, deid, phi, flashbert, licensed, en, onnx]
task: Named Entity Recognition
language: en
edition: Healthcare NLP 7.0.2
spark_version: 3.4
supported: true
engine: onnx
annotator: MedicalFlashBertForTokenClassifier
article_header:
  type: cover
use_language_switcher: "Python-Scala-Java"
---

## Description

FlashBERT PHI NER v4 detects protected health information (PHI) for de-identification. It is a subentity model. Each span gets a granular label, such as patient, doctor, hospital, street, or phone, rather than one generic PHI tag.

The stage reads the clinical note and writes one chunk per entity. It splits the note into words and tokenizes those words with its own tokenizer. Its only input is the document.

Run it on the whole note. A sentence split makes each sentence a separate pass, with less context.

## Predicted Entities

`ACCOUNT`, `AGE`, `CITY`, `COUNTRY`, `DATE`, `DLN`, `DOCTOR`, `EMAIL`, `HOSPITAL`, `IDNUM`, `IP`, `LICENSE`, `LOCATION`, `MEDICALRECORD`, `ORGANIZATION`, `PATIENT`, `PHONE`, `PLATE`, `PROFESSION`, `SSN`, `STATE`, `STREET`, `URL`, `USERNAME`, `VIN`, `ZIP`

{:.btn-box}
<button class="button button-orange" disabled>Live Demo</button>
<button class="button button-orange" disabled>Open in Colab</button>
[Download](https://s3.amazonaws.com/auxdata.johnsnowlabs.com/clinical/models/flashbert_token_classifier_ner_deid_subentity_v4_en_7.0.2_3.4_1796424722244.zip){:.button.button-orange.button-orange-trans.arr.button-icon.hidden}
[Copy S3 URI](s3://auxdata.johnsnowlabs.com/clinical/models/flashbert_token_classifier_ner_deid_subentity_v4_en_7.0.2_3.4_1796424722244.zip){:.button.button-orange.button-orange-trans.button-icon.button-copy-s3}

## How to use



<div class="tabs-box" markdown="1">
{% include programmingLanguageSelectScalaPythonNLU.html %}
  
```python
document = (
    DocumentAssembler()
    .setInputCol("text")
    .setOutputCol("document")
)

phi_ner = (
    MedicalFlashBertForTokenClassifier.pretrained("flashbert_token_classifier_ner_deid_subentity_v4", "en", "clinical/models")
    .setInputCols(["document"])
    .setOutputCol("ner_chunk")
)

pipeline = Pipeline(stages=[
    document,
    phi_ner,
])

# The first note contains a name, a doctor, an age, a profession, a date, a hospital, an id, and a phone. The second note has no patient information.
notes = spark.createDataFrame([
    (1, "Dr. Mary Jones saw John Smith, a 54-year-old teacher, on 2093-01-13 at Mercy Hospital. MRN 4471932. Call 617-555-0142 with questions."),
    (2, "Follow-up in two weeks. Continue the inhaler twice daily."),
], ["id", "text"])

result = (
    pipeline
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

phi_ner = (
    medical.MedicalFlashBertForTokenClassifier.pretrained("flashbert_token_classifier_ner_deid_subentity_v4", "en", "clinical/models")
    .setInputCols(["document"])
    .setOutputCol("ner_chunk")
)

pipeline = nlp.Pipeline(stages=[
    document,
    phi_ner,
])

# The first note contains a name, a doctor, an age, a profession, a date, a hospital, an id, and a phone. The second note has no patient information.
notes = spark.createDataFrame([
    (1, "Dr. Mary Jones saw John Smith, a 54-year-old teacher, on 2093-01-13 at Mercy Hospital. MRN 4471932. Call 617-555-0142 with questions."),
    (2, "Follow-up in two weeks. Continue the inhaler twice daily."),
], ["id", "text"])

result = (
    pipeline
    .fit(notes)
    .transform(notes)
)
```
```scala
val document = new DocumentAssembler()
    .setInputCol("text")
    .setOutputCol("document")

val phiNer = MedicalFlashBertForTokenClassifier.pretrained("flashbert_token_classifier_ner_deid_subentity_v4", "en", "clinical/models")
    .setInputCols(Array("document"))
    .setOutputCol("ner_chunk")

val pipeline = new Pipeline()
    .setStages(Array(document, phiNer))

// The first note contains a name, a doctor, an age, a profession, a date, a hospital, an id, and a phone. The second note has no patient information.
val notes = Seq(
    (1, "Dr. Mary Jones saw John Smith, a 54-year-old teacher, on 2093-01-13 at Mercy Hospital. MRN 4471932. Call 617-555-0142 with questions."),
    (2, "Follow-up in two weeks. Continue the inhaler twice daily.")
).toDF("id", "text")

val result = pipeline.fit(notes).transform(notes)
```
</div>

## Results

```bash
| chunk          | entity     |   confidence |
|:---------------|:-----------|-------------:|
| Mary Jones     | DOCTOR     |        0.999 |
| John Smith     | PATIENT    |        0.998 |
| 54-year-old    | AGE        |        1     |
| teacher        | PROFESSION |        0.996 |
| 2093-01-13     | DATE       |        1     |
| Mercy Hospital | HOSPITAL   |        0.998 |
| 4471932        | ACCOUNT    |        0.615 |
| 617-555-0142   | PHONE      |        0.997 |
```

{:.model-param}
## Model Information

{:.table-model}
|---|---|
|Model Name:|flashbert_token_classifier_ner_deid_subentity_v4|
|Compatibility:|Healthcare NLP 7.0.2+|
|License:|Licensed|
|Edition:|Official|
|Language:|en|
|Size:|604.8 MB|
