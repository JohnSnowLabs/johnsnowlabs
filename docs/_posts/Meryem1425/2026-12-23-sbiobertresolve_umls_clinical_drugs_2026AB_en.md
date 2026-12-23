---
layout: model
title: Sentence Entity Resolver for UMLS CUI Codes (Clinical Drug)
author: John Snow Labs
name: sbiobertresolve_umls_clinical_drugs_2026AB
date: 2026-12-23
tags: [en, entity_resolution, licensed, clinical, umls, clinical_drug]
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

This model maps clinical drug entities to UMLS CUI codes. It is trained on the 2026AB release of the Unified Medical Language System (UMLS) dataset. The training data covers the "Clinical Drug" (T200) semantic type, comprising approximately 347,000 name-CUI pairs. Unlike the broader drug_substance resolver (T121/T131/T195/T200), this model focuses exclusively on dose-formulation strings such as 'metformin 1000 mg oral tablet'. The model uses `sbiobert_base_cased_mli_onnx` embeddings.

{:.btn-box}
<button class="button button-orange" disabled>Live Demo</button>
<button class="button button-orange" disabled>Open in Colab</button>
[Download](https://s3.amazonaws.com/auxdata.johnsnowlabs.com/clinical/models/sbiobertresolve_umls_clinical_drugs_2026AB_en_7.0.2_3.4_1798009157743.zip){:.button.button-orange.button-orange-trans.arr.button-icon.hidden}
[Copy S3 URI](s3://auxdata.johnsnowlabs.com/clinical/models/sbiobertresolve_umls_clinical_drugs_2026AB_en_7.0.2_3.4_1798009157743.zip){:.button.button-orange.button-orange-trans.button-icon.button-copy-s3}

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

resolver = SentenceEntityResolverModel.pretrained("sbiobertresolve_umls_clinical_drugs_2026AB","en","clinical/models")\
    .setInputCols(["sbert_embeddings"])\
    .setOutputCol("resolution")\
    .setDistanceFunction("EUCLIDEAN")

pipeline = Pipeline(stages=[
    documentAssembler, sentenceDetector, tokenizer, word_embeddings,
    ner_model, ner_converter, chunk2doc, sbert_embedder, resolver
])

data = spark.createDataFrame([["The patient was prescribed Metformin 500 mg orally twice daily for the management of type 2 diabetes mellitus. Following the diagnosis of hypertension, Lisinopril 10 mg was initiated once daily and the patient's blood pressure improved within two weeks.For postoperative pain control, the physician ordered Ibuprofen 400 mg every 6 hours as needed, not to exceed 1,600 mg per day."]]).toDF("text")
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

resolver = medical.SentenceEntityResolverModel.pretrained("sbiobertresolve_umls_clinical_drugs_2026AB","en","clinical/models")\
    .setInputCols(["sbert_embeddings"])\
    .setOutputCol("resolution")\
    .setDistanceFunction("EUCLIDEAN")

pipeline = nlp.Pipeline(stages=[
    documentAssembler, sentenceDetector, tokenizer, word_embeddings,
    ner_model, ner_converter, chunk2doc, sbert_embedder, resolver
])

data = spark.createDataFrame([["The patient was prescribed Metformin 500 mg orally twice daily for the management of type 2 diabetes mellitus. Following the diagnosis of hypertension, Lisinopril 10 mg was initiated once daily and the patient's blood pressure improved within two weeks.For postoperative pain control, the physician ordered Ibuprofen 400 mg every 6 hours as needed, not to exceed 1,600 mg per day."]]).toDF("text")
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
    .pretrained("sbiobertresolve_umls_clinical_drugs_2026AB", "en", "clinical/models")
    .setInputCols(Array("sbert_embeddings"))
    .setOutputCol("resolution")
    .setDistanceFunction("EUCLIDEAN")

val pipeline = new Pipeline().setStages(Array(
    documentAssembler, sentenceDetector, tokenizer, word_embeddings,
    ner_model, ner_converter, chunk2doc, sbert_embedder, resolver
))

val data = Seq("The patient was prescribed Metformin 500 mg orally twice daily for the management of type 2 diabetes mellitus. Following the diagnosis of hypertension, Lisinopril 10 mg was initiated once daily and the patient's blood pressure improved within two weeks.For postoperative pain control, the physician ordered Ibuprofen 400 mg every 6 hours as needed, not to exceed 1,600 mg per day.").toDF("text")
val res = pipeline.fit(data).transform(data)


```
</div>

## Results

```bash
| ner_chunk               | entity   | umls_code   | resolution                   | all_k_results                                                                       | all_k_distances                                                                     | all_k_cosine_distances                                                              | all_k_resolutions                                                                   |
|:------------------------|:---------|:------------|:-----------------------------|:------------------------------------------------------------------------------------|:------------------------------------------------------------------------------------|:------------------------------------------------------------------------------------|:------------------------------------------------------------------------------------|
| Metformin 500 mg orally | DRUG     | C0978483    | metformin 500 mg oral tablet | C0978483:::C2719777:::C1329173:::C2719796:::C2719778:::C4281893:::C4282268:::C09... | 4.5325:::5.6210:::6.0536:::6.2020:::6.4206:::6.5833:::6.6590:::7.3169:::7.3460::... | 0.0331:::0.0512:::0.0590:::0.0625:::0.0672:::0.0703:::0.0718:::0.0867:::0.0873::... | metformin 500 mg oral tablet:::metformin hydrochloride 500 mg:::metformin 500 mg... |
| Lisinopril 10 mg        | DRUG     | C0987217    | lisinopril 10 mg             | C0987217:::C1599995:::C1306426:::C1596055:::C0981555:::C2710728:::C0989578:::C09... | 0.0077:::3.6543:::4.2801:::4.6023:::4.8288:::5.5409:::5.7199:::5.8436:::5.9478::... | 0.0000:::0.0234:::0.0315:::0.0363:::0.0402:::0.0540:::0.0549:::0.0598:::0.0597::... | lisinopril 10 mg:::lisinopril 10 mg [prinivil]:::imidapril 10 mg:::lisinopril 10... |
| Ibuprofen 400 mg        | DRUG     | C0992428    | ibuprofen 400 mg             | C0992428:::C1600124:::C0689173:::C0786114:::C2718523:::C0590278:::C0708104:::C27... | 0.0075:::4.0016:::4.1485:::4.2263:::5.7798:::6.3016:::6.4070:::6.4615:::6.5875::... | 0.0000:::0.0258:::0.0278:::0.0293:::0.0553:::0.0653:::0.0664:::0.0693:::0.0716::... | ibuprofen 400 mg:::ibuprofen 400 mg [ibu]:::ibuprofen 400mg tab ud:::ibuprofen 4... |
```

{:.model-param}
## Model Information

{:.table-model}
|---|---|
|Model Name:|sbiobertresolve_umls_clinical_drugs_2026AB|
|Compatibility:|Healthcare NLP 7.0.2+|
|License:|Licensed|
|Edition:|Official|
|Input Labels:|[bert_embeddings]|
|Output Labels:|[umls_code]|
|Language:|en|
|Size:|1.0 GB|
|Case sensitive:|false|