---
layout: model
title: FlashBERT PHI NER v1 - Dutch (flashbert_token_classifier_ner_deid_subentity_v1)
author: John Snow Labs
name: flashbert_token_classifier_ner_deid_subentity_v1
date: 2026-12-30
tags: [licensed, nl, clinical, flashbert, deid, onnx]
task: Named Entity Recognition
language: nl
edition: Healthcare NLP 7.0.3
spark_version: 3.4
supported: true
engine: onnx
annotator: MedicalFlashBertForTokenClassifier
article_header:
  type: cover
use_language_switcher: "Python-Scala-Java"
---

## Description

This FlashBERT NER finds 26 kinds of entities in Dutch clinical text.

## Predicted Entities

`ACCOUNT`, `AGE`, `CITY`, `COUNTRY`, `DATE`, `DLN`, `DOCTOR`, `EMAIL`, `HOSPITAL`, `IDNUM`, `IP`, `LICENSE`, `LOCATION`, `MEDICALRECORD`, `ORGANIZATION`, `PATIENT`, `PHONE`, `PLATE`, `PROFESSION`, `SSN`, `STATE`, `STREET`, `URL`, `USERNAME`, `VIN`, `ZIP`

{:.btn-box}
<button class="button button-orange" disabled>Live Demo</button>
<button class="button button-orange" disabled>Open in Colab</button>
[Download](https://s3.amazonaws.com/auxdata.johnsnowlabs.com/clinical/models/flashbert_token_classifier_ner_deid_subentity_v1_nl_7.0.3_3.4_1798640671773.zip){:.button.button-orange.button-orange-trans.arr.button-icon.hidden}
[Copy S3 URI](s3://auxdata.johnsnowlabs.com/clinical/models/flashbert_token_classifier_ner_deid_subentity_v1_nl_7.0.3_3.4_1798640671773.zip){:.button.button-orange.button-orange-trans.button-icon.button-copy-s3}

## How to use



<div class="tabs-box" markdown="1">
{% include programmingLanguageSelectScalaPythonNLU.html %}
```python
document_assembler = DocumentAssembler() \
    .setInputCol("text") \
    .setOutputCol("document")

ner_model = MedicalFlashBertForTokenClassifier.pretrained("flashbert_token_classifier_ner_deid_subentity_v1", "nl", "clinical/models") \
    .setInputCols(["document"]) \
    .setOutputCol("ner_chunk")

pipeline = Pipeline(stages=[
    document_assembler,
    ner_model
])

text = """Ontslagbrief

Patiënt: Jan de Vries
Geboortedatum: 14-03-1979
Leeftijd: 47 jaar
BSN: 123456782
Patiëntnummer: 58301742
Adres: Berkstraat 12, 3817 KL Amersfoort, Nederland
Telefoon: 06-12345678
E-mail: jan.devries@voorbeeld.nl

Geachte collega,

Op 5 november 2026 zagen wij de heer De Vries op de afdeling cardiologie van het Meander Medisch Centrum in Amersfoort. Hij is geboren in Turkije en werkt als vrachtwagenchauffeur bij Bakker Transport. Hij kwam met pijn op de borst. Het ECG en het bloedonderzoek waren normaal.

Zijn partner, Maria Jansen, is bereikbaar op 06 3456 7890. Hij kwam met de auto, kenteken AB-123-C, en stond geparkeerd op 52.1561, 5.3878.

Administratie
Rijbewijsnummer: 5123456789
Polisnummer: 4902738162
IBAN: NL91 ABNA 0417 1643 00
Website: https://www.voorbeeld.nl/patient
IP-adres: 192.168.1.25

Controle op 12 januari 2027 bij dr. P. Bakker, cardioloog.

Met vriendelijke groet,
Dr. Sophie van Dijk"""

data = spark.createDataFrame([[text]]).toDF("text")

result = pipeline.fit(data).transform(data)
```

{:.jsl-block}
```python
from johnsnowlabs import nlp, medical

document_assembler = nlp.DocumentAssembler() \
    .setInputCol("text") \
    .setOutputCol("document")

ner_model = medical.MedicalFlashBertForTokenClassifier.pretrained("flashbert_token_classifier_ner_deid_subentity_v1", "nl", "clinical/models") \
    .setInputCols(["document"]) \
    .setOutputCol("ner_chunk")

pipeline = nlp.Pipeline(stages=[
    document_assembler,
    ner_model
])

text = """Ontslagbrief

Patiënt: Jan de Vries
Geboortedatum: 14-03-1979
Leeftijd: 47 jaar
BSN: 123456782
Patiëntnummer: 58301742
Adres: Berkstraat 12, 3817 KL Amersfoort, Nederland
Telefoon: 06-12345678
E-mail: jan.devries@voorbeeld.nl

Geachte collega,

Op 5 november 2026 zagen wij de heer De Vries op de afdeling cardiologie van het Meander Medisch Centrum in Amersfoort. Hij is geboren in Turkije en werkt als vrachtwagenchauffeur bij Bakker Transport. Hij kwam met pijn op de borst. Het ECG en het bloedonderzoek waren normaal.

Zijn partner, Maria Jansen, is bereikbaar op 06 3456 7890. Hij kwam met de auto, kenteken AB-123-C, en stond geparkeerd op 52.1561, 5.3878.

Administratie
Rijbewijsnummer: 5123456789
Polisnummer: 4902738162
IBAN: NL91 ABNA 0417 1643 00
Website: https://www.voorbeeld.nl/patient
IP-adres: 192.168.1.25

Controle op 12 januari 2027 bij dr. P. Bakker, cardioloog.

Met vriendelijke groet,
Dr. Sophie van Dijk"""

data = spark.createDataFrame([[text]]).toDF("text")

result = pipeline.fit(data).transform(data)
```
```scala
val document_assembler = new DocumentAssembler()
    .setInputCol("text")
    .setOutputCol("document")

val ner_model = MedicalFlashBertForTokenClassifier.pretrained("flashbert_token_classifier_ner_deid_subentity_v1", "nl", "clinical/models")
    .setInputCols(Array("document"))
    .setOutputCol("ner_chunk")

val pipeline = new Pipeline().setStages(Array(
    document_assembler,
    ner_model
))

val text = """Ontslagbrief

Patiënt: Jan de Vries
Geboortedatum: 14-03-1979
Leeftijd: 47 jaar
BSN: 123456782
Patiëntnummer: 58301742
Adres: Berkstraat 12, 3817 KL Amersfoort, Nederland
Telefoon: 06-12345678
E-mail: jan.devries@voorbeeld.nl

Geachte collega,

Op 5 november 2026 zagen wij de heer De Vries op de afdeling cardiologie van het Meander Medisch Centrum in Amersfoort. Hij is geboren in Turkije en werkt als vrachtwagenchauffeur bij Bakker Transport. Hij kwam met pijn op de borst. Het ECG en het bloedonderzoek waren normaal.

Zijn partner, Maria Jansen, is bereikbaar op 06 3456 7890. Hij kwam met de auto, kenteken AB-123-C, en stond geparkeerd op 52.1561, 5.3878.

Administratie
Rijbewijsnummer: 5123456789
Polisnummer: 4902738162
IBAN: NL91 ABNA 0417 1643 00
Website: https://www.voorbeeld.nl/patient
IP-adres: 192.168.1.25

Controle op 12 januari 2027 bij dr. P. Bakker, cardioloog.

Met vriendelijke groet,
Dr. Sophie van Dijk"""

val data = Seq(text).toDF("text")

val result = pipeline.fit(data).transform(data)
```
</div>

## Results

```bash
| chunk                            | begin | end | ner_label     |
|----------------------------------|-------|-----|---------------|
| Jan de Vries                     | 23    | 34  | PATIENT       |
| 14-03-1979                       | 51    | 60  | DATE          |
| 47 jaar                          | 72    | 78  | AGE           |
| 123456782                        | 85    | 93  | SSN           |
| 58301742                         | 110   | 117 | MEDICALRECORD |
| Berkstraat 12                    | 126   | 138 | STREET        |
| 3817                             | 141   | 144 | ZIP           |
| KL                               | 146   | 147 | CITY          |
| Amersfoort                       | 149   | 158 | CITY          |
| Nederland                        | 161   | 169 | COUNTRY       |
| 06-12345678                      | 181   | 191 | PHONE         |
| jan.devries@voorbeeld.nl         | 201   | 224 | EMAIL         |
| 5 november 2026                  | 248   | 262 | DATE          |
| De Vries                         | 282   | 289 | PATIENT       |
| Meander Medisch Centrum          | 326   | 348 | HOSPITAL      |
| Amersfoort                       | 353   | 362 | HOSPITAL      |
| Turkije                          | 383   | 389 | CITY          |
| vrachtwagenchauffeur             | 404   | 423 | PROFESSION    |
| Bakker Transport                 | 429   | 444 | ORGANIZATION  |
| Maria Jansen                     | 538   | 549 | PATIENT       |
| 06 3456                          | 569   | 575 | PHONE         |
| 7890                             | 577   | 580 | ACCOUNT       |
| 52.1561, 5.3878                  | 647   | 661 | LOCATION      |
| 5123456789                       | 696   | 705 | IDNUM         |
| 4902738162                       | 720   | 729 | IDNUM         |
| NL91 ABNA 0417 1643 00           | 737   | 758 | ACCOUNT       |
| https://www.voorbeeld.nl/patient | 769   | 800 | URL           |
| 192.168.1.25                     | 812   | 823 | IP            |
| 12 januari 2027                  | 838   | 852 | DATE          |
| dr. P. Bakker                    | 858   | 870 | DOCTOR        |
| .                                | 912   | 912 | DOCTOR        |
| Sophie van Dijk                  | 914   | 928 | DOCTOR        |
```

{:.model-param}
## Model Information

{:.table-model}
|---|---|
|Model Name:|flashbert_token_classifier_ner_deid_subentity_v1|
|Compatibility:|Healthcare NLP 7.0.3+|
|License:|Licensed|
|Edition:|Official|
|Input Labels:|[document]|
|Output Labels:|[ner_flashbert_deid_subentity_nl_v1_chunk]|
|Language:|nl|
|Size:|604.9 MB|

## Benchmarking

```bash
label          precision  recall  f1-score  support
AGE            0.98       1.00    0.99      235
CITY           0.97       1.00    0.98      203
COUNTRY        1.00       1.00    1.00      8
DATE           1.00       1.00    1.00      1458
DOCTOR         0.96       0.97    0.96      232
EMAIL          1.00       1.00    1.00      90
HOSPITAL       0.98       1.00    0.99      271
IDNUM          1.00       1.00    1.00      71
MEDICALRECORD  0.99       1.00    1.00      172
ORGANIZATION   0.98       0.98    0.98      51
PATIENT        0.99       0.98    0.98      423
PHONE          1.00       1.00    1.00      251
PROFESSION     0.94       0.96    0.95      114
SSN            1.00       1.00    1.00      27
STREET         1.00       1.00    1.00      136
ZIP            0.99       1.00    1.00      136
micro-avg      0.99       0.99    0.99      3878
macro-avg      0.99       0.99    0.99      3878
weighted-avg   0.99       0.99    0.99      3878
```