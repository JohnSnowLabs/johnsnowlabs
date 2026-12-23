---
layout: model
title: Sentence Entity Resolver for UMLS CUI Codes - General Concepts (BioLORD)
author: John Snow Labs
name: biolordresolve_umls_general_concepts_2026AB
date: 2026-12-23
tags: [en, entity_resolution, licensed, clinical, umls, general_concepts, biolord]
task: Entity Resolution
language: en
edition: Healthcare NLP 7.0.2
spark_version: 3.4
supported: true
annotator: SentenceEntityResolverModel
article_header:
  type: cover
use_language_switcher: "Python-Scala-Java"
---

## Description

This model maps clinical entities to 4 general categories of UMLS CUI codes using `mpnet_embeddings_biolord_2023_c` (BioLORD) MPNet Embeddings. It is trained on the 2026AB release of the Unified Medical Language System (UMLS) dataset. The training data covers "Disease or Syndrome" (T047), "Sign or Symptom" (T184), "Medical Device" (T074), and "Therapeutic or Preventive Procedure" (T061) semantic types, comprising approximately 1,200,000 name-CUI pairs. The BioLORD embedding model is Open Source and does not require the `clinical/models` namespace.

{:.btn-box}
<button class="button button-orange" disabled>Live Demo</button>
<button class="button button-orange" disabled>Open in Colab</button>
[Download](https://s3.amazonaws.com/auxdata.johnsnowlabs.com/clinical/models/biolordresolve_umls_general_concepts_2026AB_en_7.0.2_3.4_1798008907832.zip){:.button.button-orange.button-orange-trans.arr.button-icon.hidden}
[Copy S3 URI](s3://auxdata.johnsnowlabs.com/clinical/models/biolordresolve_umls_general_concepts_2026AB_en_7.0.2_3.4_1798008907832.zip){:.button.button-orange.button-orange-trans.button-icon.button-copy-s3}

## How to use



<div class="tabs-box" markdown="1">
{% include programmingLanguageSelectScalaPythonNLU.html %}
```python

documentAssembler = DocumentAssembler()\
    .setInputCol("text")\
    .setOutputCol("document")

sentenceDetector = SentenceDetectorDLModel.pretrained("sentence_detector_dl_healthcare","en","clinical/models")\
    .setInputCols(["document"])\
    .setOutputCol("sentence")

tokenizer = Tokenizer()\
    .setInputCols(["sentence"])\
    .setOutputCol("token")

word_embeddings = WordEmbeddingsModel.pretrained("embeddings_clinical","en","clinical/models")\
    .setInputCols(["sentence","token"])\
    .setOutputCol("embeddings")

ner_model = MedicalNerModel.pretrained("ner_jsl","en","clinical/models")\
    .setInputCols(["sentence","token","embeddings"])\
    .setOutputCol("ner_jsl")

ner_converter = NerConverterInternal()\
    .setInputCols(["sentence","token","ner_jsl"])\
    .setOutputCol("ner_chunk")\
    .setWhiteList(["Injury_or_Poisoning","Hyperlipidemia","Kidney_Disease","Oncological","Cerebrovascular_Disease","Oxygen_Therapy","Heart_Disease","Obesity","Disease_Syndrome_Disorder","Symptom","Treatment","Diabetes","Procedure","Drug_Ingredient","VS_Finding","Communicable_Disease","Drug_BrandName","Hypertension","Imaging_Technique"])

chunk2doc = Chunk2Doc()\
    .setInputCols("ner_chunk")\
    .setOutputCol("ner_chunk_doc")

mpnet_embedder = MPNetEmbeddings.pretrained("mpnet_embeddings_biolord_2023_c","en")\
    .setInputCols(["ner_chunk_doc"])\
    .setOutputCol("mpnet_embeddings")\
    .setCaseSensitive(False)\
    .setBatchSize(1)

resolver = SentenceEntityResolverModel.pretrained("biolordresolve_umls_general_concepts_2026AB","en","clinical/models")\
    .setInputCols(["mpnet_embeddings"])\
    .setOutputCol("resolution")\
    .setDistanceFunction("EUCLIDEAN")

pipeline = Pipeline(stages=[
    documentAssembler, sentenceDetector, tokenizer, word_embeddings,
    ner_model, ner_converter, chunk2doc, mpnet_embedder, resolver
])

data = spark.createDataFrame([["A 28-year-old female with a history of gestational diabetes mellitus diagnosed with a HTG-induced pancreatitis associated with acute hepatitis and obesity. She complains of a 2-week history of polyuria and vomiting."]]).toDF("text")
result = pipeline.fit(data).transform(data)


```

{:.jsl-block}
```python

documentAssembler = nlp.DocumentAssembler()\
    .setInputCol("text")\
    .setOutputCol("document")

sentenceDetector = nlp.SentenceDetectorDLModel.pretrained("sentence_detector_dl_healthcare","en","clinical/models")\
    .setInputCols(["document"])\
    .setOutputCol("sentence")

tokenizer = nlp.Tokenizer()\
    .setInputCols(["sentence"])\
    .setOutputCol("token")

word_embeddings = nlp.WordEmbeddingsModel.pretrained("embeddings_clinical","en","clinical/models")\
    .setInputCols(["sentence","token"])\
    .setOutputCol("embeddings")

ner_model = medical.NerModel.pretrained("ner_jsl","en","clinical/models")\
    .setInputCols(["sentence","token","embeddings"])\
    .setOutputCol("ner_jsl")

ner_converter = medical.NerConverterInternal()\
    .setInputCols(["sentence","token","ner_jsl"])\
    .setOutputCol("ner_chunk")\
    .setWhiteList(["Injury_or_Poisoning","Hyperlipidemia","Kidney_Disease","Oncological","Cerebrovascular_Disease","Oxygen_Therapy","Heart_Disease","Obesity","Disease_Syndrome_Disorder","Symptom","Treatment","Diabetes","Procedure","Drug_Ingredient","VS_Finding","Communicable_Disease","Drug_BrandName","Hypertension","Imaging_Technique"])

chunk2doc = medical.Chunk2Doc()\
    .setInputCols("ner_chunk")\
    .setOutputCol("ner_chunk_doc")

mpnet_embedder = nlp.MPNetEmbeddings.pretrained("mpnet_embeddings_biolord_2023_c","en")\
    .setInputCols(["ner_chunk_doc"])\
    .setOutputCol("mpnet_embeddings")\
    .setCaseSensitive(False)\
    .setBatchSize(1)

resolver = medical.SentenceEntityResolverModel.pretrained("biolordresolve_umls_general_concepts_2026AB","en","clinical/models")\
    .setInputCols(["mpnet_embeddings"])\
    .setOutputCol("resolution")\
    .setDistanceFunction("EUCLIDEAN")

pipeline = nlp.Pipeline(stages=[
    documentAssembler, sentenceDetector, tokenizer, word_embeddings,
    ner_model, ner_converter, chunk2doc, mpnet_embedder, resolver
])

data = spark.createDataFrame([["A 28-year-old female with a history of gestational diabetes mellitus diagnosed with a HTG-induced pancreatitis associated with acute hepatitis and obesity. She complains of a 2-week history of polyuria and vomiting."]]).toDF("text")
result = pipeline.fit(data).transform(data)


```
```scala

val documentAssembler = new DocumentAssembler()
    .setInputCol("text")
    .setOutputCol("document")

val sentenceDetector = SentenceDetectorDLModel
    .pretrained("sentence_detector_dl_healthcare", "en", "clinical/models")
    .setInputCols(Array("document"))
    .setOutputCol("sentence")

val tokenizer = new Tokenizer()
    .setInputCols("sentence")
    .setOutputCol("token")

val word_embeddings = WordEmbeddingsModel
    .pretrained("embeddings_clinical", "en", "clinical/models")
    .setInputCols(Array("sentence", "token"))
    .setOutputCol("embeddings")

val ner_model = MedicalNerModel
    .pretrained("ner_jsl", "en", "clinical/models")
    .setInputCols(Array("sentence", "token", "embeddings"))
    .setOutputCol("ner_jsl")

val ner_converter = new NerConverterInternal()
    .setInputCols(Array("sentence", "token", "ner_jsl"))
    .setOutputCol("ner_chunk")
    .setWhiteList(Array("Injury_or_Poisoning", "Hyperlipidemia", "Kidney_Disease", "Oncological", "Cerebrovascular_Disease", "Oxygen_Therapy", "Heart_Disease", "Obesity", "Disease_Syndrome_Disorder", "Symptom", "Treatment", "Diabetes", "Procedure", "Drug_Ingredient", "VS_Finding", "Communicable_Disease", "Drug_BrandName", "Hypertension", "Imaging_Technique"))

val chunk2doc = new Chunk2Doc()
    .setInputCols("ner_chunk")
    .setOutputCol("ner_chunk_doc")

val mpnet_embedder = MPNetEmbeddings
    .pretrained("mpnet_embeddings_biolord_2023_c", "en")
    .setInputCols(Array("ner_chunk_doc"))
    .setOutputCol("mpnet_embeddings")
    .setCaseSensitive(false)
    .setBatchSize(1)

val resolver = SentenceEntityResolverModel
    .pretrained("biolordresolve_umls_general_concepts_2026AB", "en", "clinical/models")
    .setInputCols(Array("mpnet_embeddings"))
    .setOutputCol("resolution")
    .setDistanceFunction("EUCLIDEAN")

val pipeline = new Pipeline().setStages(Array(
    documentAssembler, sentenceDetector, tokenizer, word_embeddings,
    ner_model, ner_converter, chunk2doc, mpnet_embedder, resolver
))

val data = Seq("A 28-year-old female with a history of gestational diabetes mellitus diagnosed with a HTG-induced pancreatitis associated with acute hepatitis and obesity. She complains of a 2-week history of polyuria and vomiting.").toDF("text")
val res = pipeline.fit(data).transform(data)


```
</div>

## Results

```bash
| ner_chunk                     | entity                    | umls_code   | resolution                    | all_k_results                                                                       | all_k_distances                                                                     | all_k_cosine_distances                                                              | all_k_resolutions                                                                   |
|:------------------------------|:--------------------------|:------------|:------------------------------|:------------------------------------------------------------------------------------|:------------------------------------------------------------------------------------|:------------------------------------------------------------------------------------|:------------------------------------------------------------------------------------|
| gestational diabetes mellitus | Diabetes                  | C0085207    | gestational diabetes mellitus | C0085207:::C0032969:::C3839604:::C0743106:::C0342306                                | 0.0005:::0.2823:::0.3254:::0.3771:::0.3977                                          | 0.0000:::0.0399:::0.0529:::0.0711:::0.0791                                          | gestational diabetes mellitus:::pregnancy diabetes mellitus:::gestational diabet... |
| HTG-induced pancreatitis      | Disease_Syndrome_Disorder | C0267948    | metabolic pancreatitis        | C0267948:::C2609129:::C0940932:::C5208246:::C4302243:::C1868971:::C6069359:::C51... | 0.7155:::0.7311:::0.7332:::0.7474:::0.7548:::0.7692:::0.7735:::0.7764:::0.7914::... | 0.2560:::0.2673:::0.2688:::0.2793:::0.2848:::0.2958:::0.2991:::0.3014:::0.3132::... | metabolic pancreatitis:::autoimmune pancreatitis:::pancreatitis as a complicatio... |
| hepatitis                     | Disease_Syndrome_Disorder | C0019158    | hepatitis                     | C0019158:::C0019159:::C0040860:::C3160951:::C0858814:::C0744858:::C0744855:::C00... | 0.0005:::0.4504:::0.4606:::0.5465:::0.5596:::0.5738:::0.5913:::0.6215:::0.6281      | 0.0000:::0.1014:::0.1061:::0.1493:::0.1566:::0.1646:::0.1748:::0.1931:::0.1973      | hepatitis:::a hepatitis:::portal hepatitis:::hepatitis flare:::hepatitis symptom... |
| obesity                       | Obesity                   | C0028754    | obesity                       | C0028754:::C2937224:::C0857116:::C1561826:::C4237343:::C1556381:::C0028756:::C15... | 0.0004:::0.3461:::0.3746:::0.3746:::0.4069:::0.4170:::0.4242:::0.4284:::0.4298::... | 0.0000:::0.0599:::0.0702:::0.0702:::0.0828:::0.0870:::0.0900:::0.0918:::0.0924::... | obesity:::constitutional obesity:::gross obesity:::overweight and obesity:::over... |
| polyuria                      | Symptom                   | C0032617    | polyuria                      | C0032617:::C2830339:::C0016708:::C1408032:::C0848390                                | 0.0004:::0.3647:::0.4394:::0.4842:::0.5324                                          | 0.0000:::0.0665:::0.0965:::0.1172:::0.1417                                          | polyuria:::other polyuria:::frequency of urination and polyuria:::urine; secreti... |
| vomiting                      | Symptom                   | C0042963    | vomiting                      | C0042963:::C0856095:::C0027498:::C0027497:::C2202706:::C0232602:::C0221151          | 0.0005:::0.4718:::0.4908:::0.4937:::0.5067:::0.5445:::0.5528                        | 0.0000:::0.1113:::0.1204:::0.1219:::0.1284:::0.1483:::0.1528                        | vomiting:::vomiting aggravated:::nausea vomiting:::nausea:::vomiting characteris... |
```

{:.model-param}
## Model Information

{:.table-model}
|---|---|
|Model Name:|biolordresolve_umls_general_concepts_2026AB|
|Compatibility:|Healthcare NLP 7.0.2+|
|License:|Licensed|
|Edition:|Official|
|Input Labels:|[mpnet_embeddings]|
|Output Labels:|[umls_code]|
|Language:|en|
|Size:|3.5 GB|
|Case sensitive:|false|