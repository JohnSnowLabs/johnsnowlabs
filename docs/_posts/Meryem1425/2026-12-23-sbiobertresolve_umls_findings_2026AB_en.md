---
layout: model
title: Sentence Entity Resolver for UMLS CUI Codes (Findings)
author: John Snow Labs
name: sbiobertresolve_umls_findings_2026AB
date: 2026-12-23
tags: [en, entity_resolution, licensed, clinical, umls, findings]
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

This model maps clinical findings to UMLS CUI codes. It is trained on the 2026AB release of the Unified Medical Language System (UMLS) dataset. The training data covers the "Finding" (T033) semantic type, comprising approximately 741,000 name-CUI pairs. The model uses `sbiobert_base_cased_mli_onnx` embeddings.

{:.btn-box}
<button class="button button-orange" disabled>Live Demo</button>
<button class="button button-orange" disabled>Open in Colab</button>
[Download](https://s3.amazonaws.com/auxdata.johnsnowlabs.com/clinical/models/sbiobertresolve_umls_findings_2026AB_en_7.0.2_3.4_1798009509966.zip){:.button.button-orange.button-orange-trans.arr.button-icon.hidden}
[Copy S3 URI](s3://auxdata.johnsnowlabs.com/clinical/models/sbiobertresolve_umls_findings_2026AB_en_7.0.2_3.4_1798009509966.zip){:.button.button-orange.button-orange-trans.button-icon.button-copy-s3}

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

ner_model = MedicalNerModel.pretrained("ner_clinical","en","clinical/models")\
    .setInputCols(["sentence","token","embeddings"])\
    .setOutputCol("clinical_ner")

ner_converter = NerConverterInternal()\
    .setInputCols(["sentence","token","clinical_ner"])\
    .setOutputCol("clinical_ner_chunk")\

chunk2doc = Chunk2Doc()\
    .setInputCols("clinical_ner_chunk")\
    .setOutputCol("ner_chunk_doc")

sbert_embedder = BertSentenceEmbeddings.pretrained("sbiobert_base_cased_mli_onnx","en","clinical/models")\
    .setInputCols(["ner_chunk_doc"])\
    .setOutputCol("sbert_embeddings")\
    .setCaseSensitive(False)

resolver = SentenceEntityResolverModel.pretrained("sbiobertresolve_umls_findings_2026AB","en","clinical/models")\
    .setInputCols(["sbert_embeddings"])\
    .setOutputCol("resolution")\
    .setDistanceFunction("EUCLIDEAN")

pipeline = Pipeline(stages=[
    documentAssembler, sentenceDetector, tokenizer, word_embeddings,
    ner_model, ner_converter, chunk2doc, sbert_embedder, resolver
])

data = spark.createDataFrame([["The patient presented with bilateral pitting edema, marked pallor, and mild jaundice. She reported persistent fatigue, shortness of breath on exertion, and palpitations over the past two weeks. Neurological signs included resting tremor, decreased grip strength, and hyperreflexia in the lower extremities."]]).toDF("text")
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

ner_model = medical.NerModel.pretrained("ner_clinical","en","clinical/models")\
    .setInputCols(["sentence","token","embeddings"])\
    .setOutputCol("clinical_ner")

ner_converter = medical.NerConverterInternal()\
    .setInputCols(["sentence","token","clinical_ner"])\
    .setOutputCol("clinical_ner_chunk")\

chunk2doc = medical.Chunk2Doc()\
    .setInputCols("clinical_ner_chunk")\
    .setOutputCol("ner_chunk_doc")

sbert_embedder = nlp.BertSentenceEmbeddings.pretrained("sbiobert_base_cased_mli_onnx","en","clinical/models")\
    .setInputCols(["ner_chunk_doc"])\
    .setOutputCol("sbert_embeddings")\
    .setCaseSensitive(False)

resolver = medical.SentenceEntityResolverModel.pretrained("sbiobertresolve_umls_findings_2026AB","en","clinical/models")\
    .setInputCols(["sbert_embeddings"])\
    .setOutputCol("resolution")\
    .setDistanceFunction("EUCLIDEAN")

pipeline = nlp.Pipeline(stages=[
    documentAssembler, sentenceDetector, tokenizer, word_embeddings,
    ner_model, ner_converter, chunk2doc, sbert_embedder, resolver
])

data = spark.createDataFrame([["The patient presented with bilateral pitting edema, marked pallor, and mild jaundice. She reported persistent fatigue, shortness of breath on exertion, and palpitations over the past two weeks. Neurological signs included resting tremor, decreased grip strength, and hyperreflexia in the lower extremities."]]).toDF("text")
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
    .pretrained("ner_clinical", "en", "clinical/models")
    .setInputCols(Array("sentence", "token", "embeddings"))
    .setOutputCol("clinical_ner")

val ner_converter = new NerConverterInternal()
    .setInputCols(Array("sentence", "token", "clinical_ner"))
    .setOutputCol("clinical_ner_chunk")

val chunk2doc = new Chunk2Doc()
    .setInputCols("clinical_ner_chunk")
    .setOutputCol("ner_chunk_doc")

val sbert_embedder = BertSentenceEmbeddings
    .pretrained("sbiobert_base_cased_mli_onnx", "en", "clinical/models")
    .setInputCols(Array("ner_chunk_doc"))
    .setOutputCol("sbert_embeddings")
    .setCaseSensitive(false)

val resolver = SentenceEntityResolverModel
    .pretrained("sbiobertresolve_umls_findings_2026AB", "en", "clinical/models")
    .setInputCols(Array("sbert_embeddings"))
    .setOutputCol("resolution")
    .setDistanceFunction("EUCLIDEAN")

val pipeline = new Pipeline().setStages(Array(
    documentAssembler, sentenceDetector, tokenizer, word_embeddings,
    ner_model, ner_converter, chunk2doc, sbert_embedder, resolver
))

val data = Seq("The patient presented with bilateral pitting edema, marked pallor, and mild jaundice. She reported persistent fatigue, shortness of breath on exertion, and palpitations over the past two weeks. Neurological signs included resting tremor, decreased grip strength, and hyperreflexia in the lower extremities.").toDF("text")
val res = pipeline.fit(data).transform(data)


```
</div>

## Results

```bash
| ner_chunk                              | entity   | umls_code   | resolution                             | all_k_results                                                                       | all_k_distances                                                                     | all_k_cosine_distances                                                              | all_k_resolutions                                                                   |
|:---------------------------------------|:---------|:------------|:---------------------------------------|:------------------------------------------------------------------------------------|:------------------------------------------------------------------------------------|:------------------------------------------------------------------------------------|:------------------------------------------------------------------------------------|
| bilateral pitting edema                | PROBLEM  | C2237594    | bilateral pitting edema                | C2237594:::C0333243:::C0474434:::C2237429:::C1720371:::C0239872:::C1720667:::C20... | 0.0052:::5.8147:::5.9590:::5.9753:::6.2358:::6.8247:::6.9327:::6.9695:::7.0264::... | 0.0000:::0.0525:::0.0548:::0.0573:::0.0620:::0.0716:::0.0769:::0.0777:::0.0771::... | bilateral pitting edema:::edema pitted:::edema swelling:::pretibial pitting edem... |
| marked pallor                          | PROBLEM  | C0241137    | pallor                                 | C0241137:::C3808930:::C0858769:::C2216288:::C2032871:::C4060731:::C0239513:::C02... | 4.8115:::4.9065:::4.9639:::6.0762:::6.1752:::6.2752:::6.3401:::6.9669:::7.0988::... | 0.0370:::0.0375:::0.0390:::0.0593:::0.0615:::0.0626:::0.0626:::0.0788:::0.0801::... | pallor:::marked skin pallor:::generalized pallor:::elevation pallor:::localized ... |
| mild jaundice                          | PROBLEM  | C4746972    | jaundice, mild                         | C4746972:::C5543248:::C5543245:::C4748411:::C0022346:::C1865189:::C4016834:::C12... | 4.3314:::6.9525:::8.0175:::8.7215:::8.7354:::8.7903:::9.1887:::9.3154:::9.4595::... | 0.0297:::0.0754:::0.1046:::0.1196:::0.1210:::0.1236:::0.1386:::0.1359:::0.1411::... | jaundice, mild:::jaundice, transient:::jaundice sclerae, transient:::facial edem... |
| persistent fatigue                     | PROBLEM  | C0518656    | chronic fatigue                        | C0518656:::C5933598:::C5776953:::C2673338:::C4229032:::C4062597:::C2586108:::C14... | 4.8829:::5.0609:::5.2013:::5.6231:::5.8474:::5.8863:::5.9858:::6.1057:::6.7464::... | 0.0349:::0.0374:::0.0391:::0.0464:::0.0504:::0.0503:::0.0529:::0.0550:::0.0664::... | chronic fatigue:::physical fatigue:::feeling fatigued:::increased fatigue:::abno... |
| shortness of breath                    | PROBLEM  | C0748646    | intermittent shortness of breath       | C0748646:::C4718286:::C0748648:::C4287837:::C4054481:::C4054523:::C4290027:::C18... | 3.3513:::3.6910:::3.7597:::3.9270:::4.1546:::4.9471:::5.1389:::5.8453:::5.8967::... | 0.0163:::0.0198:::0.0206:::0.0223:::0.0250:::0.0357:::0.0384:::0.0505:::0.0508::... | intermittent shortness of breath:::reports shortness of breath:::shortness of br... |
| palpitations                           | PROBLEM  | C0030252    | palpitations                           | C0030252:::C0849793:::C0425598:::C6013375:::C0237314:::C2032982:::C4727920:::C35... | 0.0068:::4.6483:::5.3841:::5.8418:::5.8660:::6.0394:::6.9117:::7.4600:::7.4660::... | 0.0000:::0.0332:::0.0446:::0.0525:::0.0527:::0.0572:::0.0732:::0.0858:::0.0875::... | palpitations:::abnormal palpitations:::palpitations - bumping:::cardiac palpitat... |
| Neurological signs                     | TEST     | C0422837    | neurological signs symptoms            | C0422837:::C0027854:::C0542115:::C0235027:::C0521654:::C3275580:::C0751377:::C07... | 4.0566:::4.3117:::5.2930:::5.6333:::5.8568:::6.1487:::6.2593:::6.3491:::6.3725::... | 0.0249:::0.0278:::0.0416:::0.0463:::0.0516:::0.0559:::0.0574:::0.0598:::0.0603::... | neurological signs symptoms:::neurological manifestations:::neurologic changes::... |
| resting tremor                         | PROBLEM  | C2186983    | resting tremor in rle                  | C2186983:::C2186987:::C2186988:::C0240492:::C0241510:::C5543596:::C3553930:::C40... | 5.3755:::5.4081:::6.8550:::7.5735:::7.9555:::8.1654:::8.3099:::8.4731:::8.6045::... | 0.0461:::0.0456:::0.0749:::0.0895:::0.0986:::0.1065:::0.1083:::0.1157:::0.1165::... | resting tremor in rle:::resting tremor of head:::frequency of resting tremor of ... |
| decreased grip strength                | PROBLEM  | C3279724    | decreased hand grip strength           | C3279724:::C1698196:::C5436786:::C4479389:::C5933894:::C0231488:::C3550786:::C42... | 3.9856:::5.1893:::6.1295:::6.1859:::6.6705:::6.7473:::6.7823:::7.0017:::7.0126::... | 0.0237:::0.0407:::0.0573:::0.0573:::0.0668:::0.0689:::0.0688:::0.0743:::0.0743::... | decreased hand grip strength:::decreased arm strength:::decreased muscle power::... |
| hyperreflexia in the lower extremities | PROBLEM  | C4015304    | hyperreflexia in the lower extremities | C4015304:::C1836696:::C2674176:::C3670456:::C3549476:::C0240243:::C2047585:::C45... | 0.0066:::2.5880:::4.5676:::6.1907:::6.8615:::7.2944:::7.6975:::7.8805:::7.8848::... | 0.0000:::0.0104:::0.0327:::0.0599:::0.0758:::0.0807:::0.0925:::0.0955:::0.0977::... | hyperreflexia in the lower extremities:::hyperreflexia of the lower limbs:::hype... |
```

{:.model-param}
## Model Information

{:.table-model}
|---|---|
|Model Name:|sbiobertresolve_umls_findings_2026AB|
|Compatibility:|Healthcare NLP 7.0.2+|
|License:|Licensed|
|Edition:|Official|
|Input Labels:|[bert_embeddings]|
|Output Labels:|[umls_code]|
|Language:|en|
|Size:|2.1 GB|
|Case sensitive:|false|