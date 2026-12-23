---
layout: model
title: Mapping ICD10PCS Codes with Their Corresponding UMLS Codes
author: John Snow Labs
name: icd10pcs_umls_mapper_2026AB
date: 2026-12-23
tags: [en, chunk_mapper, licensed, clinical, umls, icd10pcs]
task: Chunk Mapping
language: en
edition: Healthcare NLP 7.0.2
spark_version: 3.4
supported: true
annotator: ChunkMapperModel
article_header:
  type: cover
use_language_switcher: "Python-Scala-Java"
---

## Description

This model maps ICD-10-PCS codes to UMLS codes. It is trained on the 2026AB release of the Unified Medical Language System (UMLS) dataset.

{:.btn-box}
<button class="button button-orange" disabled>Live Demo</button>
<button class="button button-orange" disabled>Open in Colab</button>
[Download](https://s3.amazonaws.com/auxdata.johnsnowlabs.com/clinical/models/icd10pcs_umls_mapper_2026AB_en_7.0.2_3.4_1798008702470.zip){:.button.button-orange.button-orange-trans.arr.button-icon.hidden}
[Copy S3 URI](s3://auxdata.johnsnowlabs.com/clinical/models/icd10pcs_umls_mapper_2026AB_en_7.0.2_3.4_1798008702470.zip){:.button.button-orange.button-orange-trans.button-icon.button-copy-s3}

## How to use



<div class="tabs-box" markdown="1">
{% include programmingLanguageSelectScalaPythonNLU.html %}
```python

document_assembler = DocumentAssembler()\
    .setInputCol("text")\
    .setOutputCol("doc")

doc2chunk = Doc2Chunk()\
    .setInputCols(["doc"])\
    .setOutputCol("ner_chunk")

mapper = ChunkMapperModel.pretrained("icd10pcs_umls_mapper_2026AB","en","clinical/models")\
    .setInputCols(["ner_chunk"])\
    .setOutputCol("mappings")

pipeline = Pipeline(stages=[document_assembler, doc2chunk, mapper])
data = spark.createDataFrame([["BH4CZZZ"],["GZ72ZZZ"],["GZ63ZZZ"]]).toDF("text")
result = pipeline.fit(data).transform(data)


```

{:.jsl-block}
```python

document_assembler = nlp.DocumentAssembler()\
    .setInputCol("text")\
    .setOutputCol("doc")

doc2chunk = nlp.Doc2Chunk()\
    .setInputCols(["doc"])\
    .setOutputCol("ner_chunk")

mapper = medical.ChunkMapperModel.pretrained("icd10pcs_umls_mapper_2026AB","en","clinical/models")\
    .setInputCols(["ner_chunk"])\
    .setOutputCol("mappings")

pipeline = nlp.Pipeline(stages=[document_assembler, doc2chunk, mapper])
data = spark.createDataFrame([["BH4CZZZ"],["GZ72ZZZ"],["GZ63ZZZ"]]).toDF("text")
result = pipeline.fit(data).transform(data)


```
```scala

val documentAssembler = new DocumentAssembler()
  .setInputCol("text")
  .setOutputCol("doc")

val doc2chunk = new Doc2Chunk()
  .setInputCols(Array("doc"))
  .setOutputCol("ner_chunk")

val mapper = ChunkMapperModel.pretrained("icd10pcs_umls_mapper_2026AB","en","clinical/models")
  .setInputCols(Array("ner_chunk"))
  .setOutputCol("mappings")

val pipeline = new Pipeline().setStages(Array(documentAssembler, doc2chunk, mapper))
val data = Seq("BH4CZZZ","GZ72ZZZ","GZ63ZZZ").toDF("text")
val result = pipeline.fit(data).transform(data)


```
</div>

## Results

```bash
| icd10pcs_code   | umls_code   |
|:----------------|:------------|
| BH4CZZZ         | C0011931    |
| GZ72ZZZ         | C0015618    |
| GZ63ZZZ         | C0029565    |
```

{:.model-param}
## Model Information

{:.table-model}
|---|---|
|Model Name:|icd10pcs_umls_mapper_2026AB|
|Compatibility:|Healthcare NLP 7.0.2+|
|License:|Licensed|
|Edition:|Official|
|Input Labels:|[ner_chunk]|
|Output Labels:|[mappings]|
|Language:|en|
|Size:|3.0 MB|