---
layout: model
title: FlashBERT PHI NER for DICOM and OCR Text - Subentity De-identification
author: John Snow Labs
name: flashbert_token_classifier_ner_deid_subentity_dicom_ocr
date: 2026-12-22
tags: [clinical, healthcare, ner, deid, phi, dicom, ocr, flashbert, en, licensed, onnx]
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

This model detects PHI for de-identification in text read by OCR from medical images, such as burned-in text on DICOM images and scanned clinical documents. It is a FlashBERT PHI NER model fine-tuned on OCR text of DICOM images and scanned pages. It is a subentity model: each span gets a granular label (patient, doctor, hospital, date, ID) instead of one generic PHI tag.

It reads the whole OCR text of one image and writes one chunk per entity; its only input is the document. Run it on the whole text of an image, not sentence by sentence.

## Predicted Entities

`ACCOUNT`, `AGE`, `CITY`, `COUNTRY`, `DATE`, `DLN`, `DOCTOR`, `EMAIL`, `HOSPITAL`, `IDNUM`, `IP`, `LICENSE`, `LOCATION`, `MEDICALRECORD`, `ORGANIZATION`, `PATIENT`, `PHONE`, `PLATE`, `PROFESSION`, `SSN`, `STATE`, `STREET`, `URL`, `USERNAME`, `VIN`, `ZIP`

{:.btn-box}
<button class="button button-orange" disabled>Live Demo</button>
<button class="button button-orange" disabled>Open in Colab</button>
[Download](https://s3.amazonaws.com/auxdata.johnsnowlabs.com/clinical/models/flashbert_token_classifier_ner_deid_subentity_dicom_ocr_en_7.0.2_3.4_1797946321864.zip){:.button.button-orange.button-orange-trans.arr.button-icon.hidden}
[Copy S3 URI](s3://auxdata.johnsnowlabs.com/clinical/models/flashbert_token_classifier_ner_deid_subentity_dicom_ocr_en_7.0.2_3.4_1797946321864.zip){:.button.button-orange.button-orange-trans.button-icon.button-copy-s3}

## How to use



<div class="tabs-box" markdown="1">
{% include programmingLanguageSelectScalaPythonNLU.html %}
```python
from pyspark.ml import Pipeline
import pyspark.sql.functions as F
from sparknlp.base import DocumentAssembler
from sparknlp_jsl.annotator import MedicalFlashBertForTokenClassifier

document_assembler = DocumentAssembler()\
    .setInputCol("text")\
    .setOutputCol("document")

phi_ner = MedicalFlashBertForTokenClassifier.pretrained("flashbert_token_classifier_ner_deid_subentity_dicom_ocr", "en", "clinical/models")\
    .setInputCols(["document"])\
    .setOutputCol("ner_chunk")

pipeline = Pipeline(stages=[
    document_assembler,
    phi_ner
])

data = spark.createDataFrame([
    (1, """PATIENT: SMITH, JOHN A
ID: 4521873  DOB: 03/14/1962  M
ACC#: CT20231104-0087
SPRINGFIELD GENERAL HOSPITAL
STUDY DATE: 11/04/2023 09:42
REF: DR. EMILY CARTER
PORTABLE  SEMI-ERECT"""),
    (2, """Mr. John Smith, a 61-year-old male, was seen by Dr. Emily Carter at Springfield General Hospital on 11/04/2023.
MRN: 4521873. He lives at 12 Oak Street, Boston, MA 02115 and can be reached at (617) 555-0142."""),
], "id int, text string")

result = pipeline.fit(data).transform(data)

result.select("id", F.explode("ner_chunk").alias("c"))\
      .select(F.col("c.result").alias("chunk"),
              F.col("c.metadata.entity").alias("entity"),
              F.col("c.metadata.confidence").alias("confidence"))\
      .show(truncate=False)
```
```scala
val documentAssembler = new DocumentAssembler()
    .setInputCol("text")
    .setOutputCol("document")

val phiNer = MedicalFlashBertForTokenClassifier.pretrained("flashbert_token_classifier_ner_deid_subentity_dicom_ocr", "en", "clinical/models")
    .setInputCols(Array("document"))
    .setOutputCol("ner_chunk")

val pipeline = new Pipeline().setStages(Array(
    documentAssembler,
    phiNer
))

val data = Seq(
  """PATIENT: SMITH, JOHN A
ID: 4521873  DOB: 03/14/1962  M
ACC#: CT20231104-0087
SPRINGFIELD GENERAL HOSPITAL
STUDY DATE: 11/04/2023 09:42
REF: DR. EMILY CARTER
PORTABLE  SEMI-ERECT""",
  """Mr. John Smith, a 61-year-old male, was seen by Dr. Emily Carter at Springfield General Hospital on 11/04/2023.
MRN: 4521873. He lives at 12 Oak Street, Boston, MA 02115 and can be reached at (617) 555-0142."""
).toDF("text")

val result = pipeline.fit(data).transform(data)
```
</div>

## Results

```bash
+----------------------------+-------------+----------+
|chunk                       |entity       |confidence|
+----------------------------+-------------+----------+
|SMITH, JOHN A               |PATIENT      |1.0       |
|4521873                     |MEDICALRECORD|0.837     |
|03/14/1962                  |DATE         |1.0       |
|CT20231104-0087             |IDNUM        |0.987     |
|SPRINGFIELD GENERAL HOSPITAL|HOSPITAL     |0.999     |
|11/04/2023                  |DATE         |1.0       |
|EMILY CARTER                |DOCTOR       |0.993     |
|John Smith                  |PATIENT      |0.998     |
|61-year-old                 |AGE          |1.0       |
|Emily Carter                |DOCTOR       |0.998     |
|Springfield General Hospital|HOSPITAL     |0.997     |
|11/04/2023                  |DATE         |1.0       |
|4521873                     |MEDICALRECORD|0.698     |
|12 Oak Street               |STREET       |0.991     |
|Boston                      |CITY         |0.998     |
|MA                          |STATE        |0.998     |
|02115                       |ZIP          |0.999     |
|(617) 555-0142              |PHONE        |0.996     |
+----------------------------+-------------+----------+
```

{:.model-param}
## Model Information

{:.table-model}
|---|---|
|Model Name:|flashbert_token_classifier_ner_deid_subentity_dicom_ocr|
|Compatibility:|Healthcare NLP 7.0.2+|
|License:|Licensed|
|Edition:|Official|
|Input Labels:|[document]|
|Output Labels:|[ner_chunk]|
|Language:|en|
|Size:|604.8 MB|