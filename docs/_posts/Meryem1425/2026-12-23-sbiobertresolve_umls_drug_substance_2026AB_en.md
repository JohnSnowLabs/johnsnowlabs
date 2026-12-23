---
layout: model
title: Sentence Entity Resolver for UMLS CUI Codes (Drug & Substance)
author: John Snow Labs
name: sbiobertresolve_umls_drug_substance_2026AB
date: 2026-12-23
tags: [en, entity_resolution, licensed, clinical, umls, drug_substance]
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

This model maps drug and substance mentions to UMLS CUI codes. It is trained on the 2026AB release of the Unified Medical Language System (UMLS) dataset. The training data covers the "Pharmacologic Substance" (T121), "Hazardous or Poisonous Substance" (T131), "Antibiotic" (T195), and "Clinical Drug" (T200) semantic types, comprising approximately 742,000 name-CUI pairs. The model uses `sbiobert_base_cased_mli_onnx` embeddings.

{:.btn-box}
<button class="button button-orange" disabled>Live Demo</button>
<button class="button button-orange" disabled>Open in Colab</button>
[Download](https://s3.amazonaws.com/auxdata.johnsnowlabs.com/clinical/models/sbiobertresolve_umls_drug_substance_2026AB_en_7.0.2_3.4_1798009346524.zip){:.button.button-orange.button-orange-trans.arr.button-icon.hidden}
[Copy S3 URI](s3://auxdata.johnsnowlabs.com/clinical/models/sbiobertresolve_umls_drug_substance_2026AB_en_7.0.2_3.4_1798009346524.zip){:.button.button-orange.button-orange-trans.button-icon.button-copy-s3}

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

ner_model = MedicalNerModel.pretrained("ner_posology_greedy","en","clinical/models")\
    .setInputCols(["sentence","token","embeddings"])\
    .setOutputCol("posology_ner")

ner_converter = NerConverterInternal()\
    .setInputCols(["sentence","token","posology_ner"])\
    .setOutputCol("posology_ner_chunk")\
    .setWhiteList(["DRUG"])

chunk2doc = Chunk2Doc()\
    .setInputCols("posology_ner_chunk")\
    .setOutputCol("ner_chunk_doc")

sbert_embedder = BertSentenceEmbeddings.pretrained("sbiobert_base_cased_mli_onnx","en","clinical/models")\
    .setInputCols(["ner_chunk_doc"])\
    .setOutputCol("sbert_embeddings")\
    .setCaseSensitive(False)

resolver = SentenceEntityResolverModel.pretrained("sbiobertresolve_umls_drug_substance_2026AB","en","clinical/models")\
    .setInputCols(["sbert_embeddings"])\
    .setOutputCol("resolution")\
    .setDistanceFunction("EUCLIDEAN")

pipeline = Pipeline(stages=[
    documentAssembler, sentenceDetector, tokenizer, word_embeddings,
    ner_model, ner_converter, chunk2doc, sbert_embedder, resolver
])

data = spark.createDataFrame([["Concurrent exposure to warfarin and aspirin increased the risk of bleeding complications.The patient reported a hypersensitivity reaction to penicillin during childhood. CYP2D6 polymorphisms may affect the metabolism of codeine and influence therapeutic response."]]).toDF("text")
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

ner_model = medical.NerModel.pretrained("ner_posology_greedy","en","clinical/models")\
    .setInputCols(["sentence","token","embeddings"])\
    .setOutputCol("posology_ner")

ner_converter = medical.NerConverterInternal()\
    .setInputCols(["sentence","token","posology_ner"])\
    .setOutputCol("posology_ner_chunk")\
    .setWhiteList(["DRUG"])

chunk2doc = medical.Chunk2Doc()\
    .setInputCols("posology_ner_chunk")\
    .setOutputCol("ner_chunk_doc")

sbert_embedder = nlp.BertSentenceEmbeddings.pretrained("sbiobert_base_cased_mli_onnx","en","clinical/models")\
    .setInputCols(["ner_chunk_doc"])\
    .setOutputCol("sbert_embeddings")\
    .setCaseSensitive(False)

resolver = medical.SentenceEntityResolverModel.pretrained("sbiobertresolve_umls_drug_substance_2026AB","en","clinical/models")\
    .setInputCols(["sbert_embeddings"])\
    .setOutputCol("resolution")\
    .setDistanceFunction("EUCLIDEAN")

pipeline = nlp.Pipeline(stages=[
    documentAssembler, sentenceDetector, tokenizer, word_embeddings,
    ner_model, ner_converter, chunk2doc, sbert_embedder, resolver
])

data = spark.createDataFrame([["Concurrent exposure to warfarin and aspirin increased the risk of bleeding complications.The patient reported a hypersensitivity reaction to penicillin during childhood. CYP2D6 polymorphisms may affect the metabolism of codeine and influence therapeutic response."]]).toDF("text")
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
    .pretrained("ner_posology_greedy", "en", "clinical/models")
    .setInputCols(Array("sentence", "token", "embeddings"))
    .setOutputCol("posology_ner")

val ner_converter = new NerConverterInternal()
    .setInputCols(Array("sentence", "token", "posology_ner"))
    .setOutputCol("posology_ner_chunk")
    .setWhiteList(Array("DRUG"))

val chunk2doc = new Chunk2Doc()
    .setInputCols("posology_ner_chunk")
    .setOutputCol("ner_chunk_doc")

val sbert_embedder = BertSentenceEmbeddings
    .pretrained("sbiobert_base_cased_mli_onnx", "en", "clinical/models")
    .setInputCols(Array("ner_chunk_doc"))
    .setOutputCol("sbert_embeddings")
    .setCaseSensitive(false)

val resolver = SentenceEntityResolverModel
    .pretrained("sbiobertresolve_umls_drug_substance_2026AB", "en", "clinical/models")
    .setInputCols(Array("sbert_embeddings"))
    .setOutputCol("resolution")
    .setDistanceFunction("EUCLIDEAN")

val pipeline = new Pipeline().setStages(Array(
    documentAssembler, sentenceDetector, tokenizer, word_embeddings,
    ner_model, ner_converter, chunk2doc, sbert_embedder, resolver
))

val data = Seq("Concurrent exposure to warfarin and aspirin increased the risk of bleeding complications.The patient reported a hypersensitivity reaction to penicillin during childhood. CYP2D6 polymorphisms may affect the metabolism of codeine and influence therapeutic response.").toDF("text")
val res = pipeline.fit(data).transform(data)


```
</div>

## Results

```bash
| ner_chunk   | entity   | umls_code   | resolution   | all_k_results                                                                       | all_k_distances                                                                     | all_k_cosine_distances                                                              | all_k_resolutions                                                                   |
|:------------|:---------|:------------|:-------------|:------------------------------------------------------------------------------------|:------------------------------------------------------------------------------------|:------------------------------------------------------------------------------------|:------------------------------------------------------------------------------------|
| warfarin    | DRUG     | C0043031    | warfarin     | C0043031:::C1564392:::C3216124:::C2917452:::C3216123:::C4700122:::C4688338:::C06... | 0.0072:::5.5032:::5.8304:::6.0605:::6.1318:::6.8700:::6.9236:::7.1661:::7.3755::... | 0.0000:::0.0509:::0.0571:::0.0616:::0.0629:::0.0799:::0.0804:::0.0873:::0.0914::... | warfarin:::gen-warfarin:::warfarin pill:::warfarin reversal agent:::warfarin ora... |
| aspirin     | DRUG     | C0004057    | aspirin      | C0004057:::C5874014:::C0085847:::C0719394:::C1330609:::C0732305:::C0721617:::C07... | 0.0074:::4.6518:::4.7051:::5.2105:::5.7007:::5.7392:::6.0872:::6.4556:::6.5427::... | 0.0000:::0.0362:::0.0371:::0.0458:::0.0550:::0.0545:::0.0624:::0.0701:::0.0722::... | aspirin:::aspirin ec:::aspirin like agent:::aspirin coating:::ysp aspirin:::oral... |
| penicillin  | DRUG     | C0030842    | penicillin   | C0030842:::C0368637:::C0030840:::C0070233:::C0030827:::C0733823:::C0072176:::C11... | 0.0068:::3.3166:::3.3276:::3.5088:::4.4490:::4.5843:::4.7198:::5.4106:::5.5222::... | 0.0000:::0.0199:::0.0198:::0.0222:::0.0361:::0.0380:::0.0393:::0.0534:::0.0556::... | penicillin:::penicillin at:::penicillin v:::penicillin n:::penicillin g:::penici... |
| codeine     | DRUG     | C0009214    | codeine      | C0009214:::C1564489:::C0015109:::C1321982:::C0719406:::C0771376:::C1658635:::C18... | 0.0076:::5.7330:::5.9071:::7.0590:::7.3687:::7.8123:::8.2020:::8.4765:::8.5366::... | 0.0000:::0.0542:::0.0572:::0.0823:::0.0870:::0.1010:::0.1087:::0.1178:::0.1163::... | codeine:::codétricine:::codethyline:::codeine hcl:::codehist dh:::codeine anhyd:... |
```

{:.model-param}
## Model Information

{:.table-model}
|---|---|
|Model Name:|sbiobertresolve_umls_drug_substance_2026AB|
|Compatibility:|Healthcare NLP 7.0.2+|
|License:|Licensed|
|Edition:|Official|
|Input Labels:|[bert_embeddings]|
|Output Labels:|[umls_code]|
|Language:|en|
|Size:|2.2 GB|
|Case sensitive:|false|