---
layout: model
title: BSN Number Contextual Parser Model
author: John Snow Labs
name: bsn_parser
date: 2026-12-29
tags: [nl, contextualparser, licensed, clinical, bsn]
task: Contextual Parser
language: nl
edition: Healthcare NLP 7.0.2
spark_version: 3.4
supported: true
annotator: ContextualParserModel
article_header:
  type: cover
use_language_switcher: "Python-Scala-Java"
---

## Description

This model extracts BSN number entities from clinical texts.

## Predicted Entities

`BSN`

{:.btn-box}
<button class="button button-orange" disabled>Live Demo</button>
<button class="button button-orange" disabled>Open in Colab</button>
[Download](https://s3.amazonaws.com/auxdata.johnsnowlabs.com/clinical/models/bsn_parser_nl_7.0.2_3.4_1798564457103.zip){:.button.button-orange.button-orange-trans.arr.button-icon.hidden}
[Copy S3 URI](s3://auxdata.johnsnowlabs.com/clinical/models/bsn_parser_nl_7.0.2_3.4_1798564457103.zip){:.button.button-orange.button-orange-trans.button-icon.button-copy-s3}

## How to use



<div class="tabs-box" markdown="1">
{% include programmingLanguageSelectScalaPythonNLU.html %}
```python
document_assembler = DocumentAssembler() \
    .setInputCol("text") \
    .setOutputCol("document")

tokenizer = Tokenizer() \
    .setInputCols(["document"]) \
    .setOutputCol("token")

contextual_parser = ContextualParserModel.pretrained("bsn_parser", "nl", "clinical/models") \
    .setInputCols(["document", "token"]) \
    .setOutputCol("ner_chunk")

pipeline = Pipeline(stages=[
    document_assembler,
    tokenizer,
    contextual_parser
])

text = """BSN: 418273659. Burgerservicenummer van patiënt 527 391 846, 
Ontslagbrief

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

Zijn partner, Maria Jansen, is bereikbaar op 033 456 78 90. Hij kwam met de auto, kenteken AB-123-C, en stond geparkeerd op 52.1561, 5.3878.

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

tokenizer = nlp.Tokenizer() \
    .setInputCols(["document"]) \
    .setOutputCol("token")

contextual_parser = medical.ContextualParserModel.pretrained("bsn_parser", "nl", "clinical/models") \
    .setInputCols(["document", "token"]) \
    .setOutputCol("ner_chunk")

pipeline = nlp.Pipeline(stages=[
    document_assembler,
    tokenizer,
    contextual_parser
])

text = """BSN: 418273659. Burgerservicenummer van patiënt 527 391 846, 
Ontslagbrief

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

Zijn partner, Maria Jansen, is bereikbaar op 033 456 78 90. Hij kwam met de auto, kenteken AB-123-C, en stond geparkeerd op 52.1561, 5.3878.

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

val tokenizer = new Tokenizer()
    .setInputCols(Array("document"))
    .setOutputCol("token")

val contextual_parser = ContextualParserModel.pretrained("bsn_parser", "nl", "clinical/models")
    .setInputCols(Array("document", "token"))
    .setOutputCol("ner_chunk")

val pipeline = new Pipeline().setStages(Array(
    document_assembler,
    tokenizer,
    contextual_parser
))

val text = """BSN: 418273659. Burgerservicenummer van patiënt 527 391 846, 
Ontslagbrief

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

Zijn partner, Maria Jansen, is bereikbaar op 033 456 78 90. Hij kwam met de auto, kenteken AB-123-C, en stond geparkeerd op 52.1561, 5.3878.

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
| chunk       | begin | end | ner_label |
|-------------|-------|-----|-----------|
| 418273659   | 5     | 13  | BSN       |
| 527 391 846 | 48    | 58  | BSN       |
| 123456782   | 147   | 155 | BSN       |
```

{:.model-param}
## Model Information

{:.table-model}
|---|---|
|Model Name:|bsn_parser|
|Compatibility:|Healthcare NLP 7.0.2+|
|License:|Licensed|
|Edition:|Official|
|Input Labels:|[document, token]|
|Output Labels:|[entities]|
|Language:|nl|
|Size:|3.2 KB|
|Case sensitive:|false|