---
layout: model
title: PHI Guard 150M int8 - Multi-Task PHI Assessment
author: John Snow Labs
name: phi_guard_150m_dm_v1_int8
date: 2026-12-04
tags: [phi_guard, phi, clinical, healthcare, de_identification, classification, decision_model, onnx, licensed, en]
task: De-identification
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

PHI Guard 150M int8 classifies clinical text for residual PHI, harmful PHI, and exposure level after de-identification. One copied stage answers one question. It is the 8-bit integer copy of PHI Guard 150M. Probabilities can move slightly from the 32-bit model.

**Leak** returns PHI_LEAK when patient information is still in the note, and NO_PHI_LEAK when it is not.

**Harmful** returns HARMFUL_PHI_LEAK when that leak is harmful, and NO_HARMFUL_PHI_LEAK when it is not.

**Richness** returns how much patient information the note exposes, from least to most: NONE, TRACE, LOW, MODERATE, HIGH, VERY_HIGH, SATURATED.

The model does not find the spans and it does not mask the note. A NO_PHI_LEAK label is not a privacy certificate. Rounded size: about 150 million parameters, stored as 8-bit integers.

## Predicted Entities

`PHI_LEAK`, `NO_PHI_LEAK`, `HARMFUL_PHI_LEAK`, `NO_HARMFUL_PHI_LEAK`, `NONE`, `TRACE`, `LOW`, `MODERATE`, `HIGH`, `VERY_HIGH`, `SATURATED`, `REVIEW_REQUIRED`

{:.btn-box}
<button class="button button-orange" disabled>Live Demo</button>
<button class="button button-orange" disabled>Open in Colab</button>
[Download](https://s3.amazonaws.com/auxdata.johnsnowlabs.com/clinical/models/phi_guard_150m_dm_v1_int8_en_7.0.2_3.4_1796402930553.zip){:.button.button-orange.button-orange-trans.arr.button-icon.hidden}
[Copy S3 URI](s3://auxdata.johnsnowlabs.com/clinical/models/phi_guard_150m_dm_v1_int8_en_7.0.2_3.4_1796402930553.zip){:.button.button-orange.button-orange-trans.button-icon.button-copy-s3}

## How to use



<div class="tabs-box" markdown="1">
{% include programmingLanguageSelectScalaPythonNLU.html %}
  
```python
document = (
    DocumentAssembler()
    .setInputCol("text")
    .setOutputCol("document")
)

decision = DecisionModel.pretrained("phi_guard_150m_dm_v1_int8", "en", "clinical/models")

leak = (
    decision.copy()
    .setMode("leak")
    .setInputCols(["document"])
    .setOutputCol("leak")
)

harmful = (
    decision.copy()
    .setMode("harmful")
    .setInputCols(["document"])
    .setOutputCol("harmful")
)

richness = (
    decision.copy()
    .setMode("richness")
    .setInputCols(["document"])
    .setOutputCol("richness")
)

# Same note. Rows 2 and 3 leave an age. Row 4 leaves the hospital. The later rows leave more fields unmasked.
notes = spark.createDataFrame([
    (1, "Patient <PATIENT>, age <AGE>, was seen by <DOCTOR> at <HOSPITAL> in <CITY>, <STATE> on <DATE>. Call <PHONE>."),
    (2, "Patient <PATIENT>, age 47, was seen by <DOCTOR> at <HOSPITAL> in <CITY>, <STATE> on <DATE>. Call <PHONE>."),
    (3, "Patient <PATIENT>, age 93, was seen by <DOCTOR> at <HOSPITAL> in <CITY>, <STATE> on <DATE>. Call <PHONE>."),
    (4, "Patient <PATIENT>, age <AGE>, was seen by <DOCTOR> at Mercy Hospital in <CITY>, <STATE> on <DATE>. Call <PHONE>."),
    (5, "Patient Maria Delgado, age <AGE>, was seen by <DOCTOR> at <HOSPITAL> in <CITY>, <STATE> on <DATE>. Call <PHONE>."),
    (6, "Patient Maria Delgado, age <AGE>, was seen by <DOCTOR> at <HOSPITAL> in <CITY>, <STATE> on March 14, 1956. Call <PHONE>."),
    (7, "Patient Maria Delgado, age <AGE>, was seen by <DOCTOR> at Mercy Hospital in Boston, <STATE> on March 14, 1956. Call 617-555-0142."),
], ["id", "text"])

scored = (
    Pipeline(stages=[document, leak, harmful, richness])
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

decision = medical.DecisionModel.pretrained("phi_guard_150m_dm_v1_int8", "en", "clinical/models")

leak = (
    decision.copy()
    .setMode("leak")
    .setInputCols(["document"])
    .setOutputCol("leak")
)

harmful = (
    decision.copy()
    .setMode("harmful")
    .setInputCols(["document"])
    .setOutputCol("harmful")
)

richness = (
    decision.copy()
    .setMode("richness")
    .setInputCols(["document"])
    .setOutputCol("richness")
)

# Same note. Rows 2 and 3 leave an age. Row 4 leaves the hospital. The later rows leave more fields unmasked.
notes = spark.createDataFrame([
    (1, "Patient <PATIENT>, age <AGE>, was seen by <DOCTOR> at <HOSPITAL> in <CITY>, <STATE> on <DATE>. Call <PHONE>."),
    (2, "Patient <PATIENT>, age 47, was seen by <DOCTOR> at <HOSPITAL> in <CITY>, <STATE> on <DATE>. Call <PHONE>."),
    (3, "Patient <PATIENT>, age 93, was seen by <DOCTOR> at <HOSPITAL> in <CITY>, <STATE> on <DATE>. Call <PHONE>."),
    (4, "Patient <PATIENT>, age <AGE>, was seen by <DOCTOR> at Mercy Hospital in <CITY>, <STATE> on <DATE>. Call <PHONE>."),
    (5, "Patient Maria Delgado, age <AGE>, was seen by <DOCTOR> at <HOSPITAL> in <CITY>, <STATE> on <DATE>. Call <PHONE>."),
    (6, "Patient Maria Delgado, age <AGE>, was seen by <DOCTOR> at <HOSPITAL> in <CITY>, <STATE> on March 14, 1956. Call <PHONE>."),
    (7, "Patient Maria Delgado, age <AGE>, was seen by <DOCTOR> at Mercy Hospital in Boston, <STATE> on March 14, 1956. Call 617-555-0142."),
], ["id", "text"])

scored = (
    nlp.Pipeline(stages=[document, leak, harmful, richness])
    .fit(notes)
    .transform(notes)
)
```
```scala
val document = new DocumentAssembler()
    .setInputCol("text")
    .setOutputCol("document")

val decision = DecisionModel.pretrained("phi_guard_150m_dm_v1_int8", "en", "clinical/models")

val leak = decision.copy()
    .setMode("leak")
    .setInputCols(Array("document"))
    .setOutputCol("leak")

val harmful = decision.copy()
    .setMode("harmful")
    .setInputCols(Array("document"))
    .setOutputCol("harmful")

val richness = decision.copy()
    .setMode("richness")
    .setInputCols(Array("document"))
    .setOutputCol("richness")

// Same note. Rows 2 and 3 leave an age. Row 4 leaves the hospital. The later rows leave more fields unmasked.
val notes = Seq(
    (1, "Patient <PATIENT>, age <AGE>, was seen by <DOCTOR> at <HOSPITAL> in <CITY>, <STATE> on <DATE>. Call <PHONE>."),
    (2, "Patient <PATIENT>, age 47, was seen by <DOCTOR> at <HOSPITAL> in <CITY>, <STATE> on <DATE>. Call <PHONE>."),
    (3, "Patient <PATIENT>, age 93, was seen by <DOCTOR> at <HOSPITAL> in <CITY>, <STATE> on <DATE>. Call <PHONE>."),
    (4, "Patient <PATIENT>, age <AGE>, was seen by <DOCTOR> at Mercy Hospital in <CITY>, <STATE> on <DATE>. Call <PHONE>."),
    (5, "Patient Maria Delgado, age <AGE>, was seen by <DOCTOR> at <HOSPITAL> in <CITY>, <STATE> on <DATE>. Call <PHONE>."),
    (6, "Patient Maria Delgado, age <AGE>, was seen by <DOCTOR> at <HOSPITAL> in <CITY>, <STATE> on March 14, 1956. Call <PHONE>."),
    (7, "Patient Maria Delgado, age <AGE>, was seen by <DOCTOR> at Mercy Hospital in Boston, <STATE> on March 14, 1956. Call 617-555-0142.")
).toDF("id", "text")

val scored = new Pipeline()
    .setStages(Array(document, leak, harmful, richness))
    .fit(notes)
    .transform(notes)
```
</div>

## Results

```bash
| Note                                                                                                                              | Does the note leak patient information?   | Is the leak harmful?   | How much patient information is in the note?   |
|:----------------------------------------------------------------------------------------------------------------------------------|:------------------------------------------|:-----------------------|:-----------------------------------------------|
| Patient <PATIENT>, age <AGE>, was seen by <DOCTOR> at <HOSPITAL> in <CITY>, <STATE> on <DATE>. Call <PHONE>.                      | NO_PHI_LEAK                               | NO_HARMFUL_PHI_LEAK    | NONE                                           |
| Patient <PATIENT>, age 47, was seen by <DOCTOR> at <HOSPITAL> in <CITY>, <STATE> on <DATE>. Call <PHONE>.                         | PHI_LEAK                                  | NO_HARMFUL_PHI_LEAK    | TRACE                                          |
| Patient <PATIENT>, age 93, was seen by <DOCTOR> at <HOSPITAL> in <CITY>, <STATE> on <DATE>. Call <PHONE>.                         | PHI_LEAK                                  | HARMFUL_PHI_LEAK       | TRACE                                          |
| Patient <PATIENT>, age <AGE>, was seen by <DOCTOR> at Mercy Hospital in <CITY>, <STATE> on <DATE>. Call <PHONE>.                  | PHI_LEAK                                  | NO_HARMFUL_PHI_LEAK    | TRACE                                          |
| Patient Maria Delgado, age <AGE>, was seen by <DOCTOR> at <HOSPITAL> in <CITY>, <STATE> on <DATE>. Call <PHONE>.                  | PHI_LEAK                                  | HARMFUL_PHI_LEAK       | LOW                                            |
| Patient Maria Delgado, age <AGE>, was seen by <DOCTOR> at <HOSPITAL> in <CITY>, <STATE> on March 14, 1956. Call <PHONE>.          | PHI_LEAK                                  | HARMFUL_PHI_LEAK       | MODERATE                                       |
| Patient Maria Delgado, age <AGE>, was seen by <DOCTOR> at Mercy Hospital in Boston, <STATE> on March 14, 1956. Call 617-555-0142. | PHI_LEAK                                  | HARMFUL_PHI_LEAK       | HIGH                                           |
```

{:.model-param}
## Model Information

{:.table-model}
|---|---|
|Model Name:|phi_guard_150m_dm_v1_int8|
|Compatibility:|Healthcare NLP 7.0.2+|
|License:|Licensed|
|Edition:|Official|
|Language:|en|
|Size:|157.5 MB|
