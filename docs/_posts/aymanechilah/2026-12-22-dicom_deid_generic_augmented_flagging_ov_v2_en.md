---
layout: model
title: Dicom de-identification with text flagging v2 (OpenVINO)
author: John Snow Labs
name: dicom_deid_generic_augmented_flagging_ov_v2
date: 2026-12-22
tags: [en, licensed]
task: De-identification
language: en
edition: Healthcare NLP 7.0.2
spark_version: 3.0
supported: true
annotator: PipelineModel
article_header:
  type: cover
use_language_switcher: "Python-Scala-Java"
---

## Description

This pipeline de-identifies Dicom files, removing the Protected Health Information (PHI) burned into the images and in the metadata, and keeps the rest of the content for research and analysis. It only runs OCR on the frames that contain text, so the frames without text are processed very fast.

Text flagging: ImageTextDetectorLite flags the frames with text, ImageTextDetectorFast finds the text regions only in those frames, and ImageToTextV4 with the ocr_small_printed_v4_ov model reads them, all in OpenVINO format.

PHI detection and removal: MedicalFlashBertForTokenClassifier finds the PHI in the text (names, dates, ages, IDs, locations, etc.), its regions are covered in the image, and the PHI in the metadata is removed or obfuscated.

{:.btn-box}
<button class="button button-orange" disabled>Live Demo</button>
[Open in Colab](https://github.com/JohnSnowLabs/visual-nlp-workshop/blob/master/jupyter/Dicom/SparkOcrDicomDeidFlaggingV2.ipynb){:.button.button-orange.button-orange-trans.co.button-icon}
[Download](https://s3.amazonaws.com/auxdata.johnsnowlabs.com/clinical/models/dicom_deid_generic_augmented_flagging_ov_v2_en_7.0.2_3.0_1797940898122.zip){:.button.button-orange.button-orange-trans.arr.button-icon.hidden}
[Copy S3 URI](s3://auxdata.johnsnowlabs.com/clinical/models/dicom_deid_generic_augmented_flagging_ov_v2_en_7.0.2_3.0_1797940898122.zip){:.button.button-orange.button-orange-trans.button-icon.button-copy-s3}

## How to use



<div class="tabs-box" markdown="1">
{% include programmingLanguageSelectScalaPythonNLU.html %}
```python
dicom_df = spark.read.format("binaryFile").load(dicom_path)

pipeline = PretrainedPipeline("dicom_deid_generic_augmented_flagging_ov_v2", "en", "clinical/ocr")

result = pipeline.transform(dicom_df).cache()
```
```scala
val dicom_df = spark.read.format("binaryFile").load(dicom_path)

val pipeline = new PretrainedPipeline("dicom_deid_generic_augmented_flagging_ov_v2", "en", "clinical/ocr")

val result = pipeline.transform(dicom_df).cache()
```
</div>

## Results

```bash
+-------------------+-----------+
|Detected PHI       |Entity Type|
+-------------------+-----------+
|Acc: 0545234234325V|UNK        |
|3/2                |DATE       |
|2018               |DATE       |
|Oct 23             |DATE       |
|Mc                 |UNK        |
|John Stiles        |PATIENT    |
|78                 |AGE        |
|05/12/42           |DATE       |
|DCM                |IDNUM      |
|DCM                |HOSPITAL   |
|3498               |IDNUM      |
|2000               |IDNUM      |
+-------------------+-----------+
```

{:.model-param}
## Model Information

{:.table-model}
|---|---|
|Model Name:|dicom_deid_generic_augmented_flagging_ov_v2|
|Type:|pipeline|
|Compatibility:|Healthcare NLP 7.0.2+|
|License:|Licensed|
|Edition:|Official|
|Language:|en|
|Size:|617.0 MB|

## Included Models

- DicomToMetadata
- DicomToImageV3
- ImageTextDetectorLite
- ImageTextDetectorFast
- ImageToTextV4
- DicomDeidentifier
- PipelineModel
- PositionFinder
- DicomDrawRegions
- DicomMetadataDeidentifier