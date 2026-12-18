---
layout: model
title: Visual De-identification v2 Fast
author: John Snow Labs
name: visual_deidentification_v2_fast
date: 2026-12-18
tags: [en, licensed, ocr, dicom, phi, de_identification]
task: De-identification
language: en
edition: Visual NLP 7.0.2
spark_version: 3.4
supported: true
annotator: ImageTableDetector
article_header:
  type: cover
use_language_switcher: "Python-Scala-Java"
---

## Description

PHI flagging Decision Model that detects burned-in Protected Health Information (PHI) text in DICOM images directly from the pixels, without an OCR step. It returns the regions of the PHI lines, ready to be masked with DicomDrawRegions.

It flags the following PHI categories:
* Names: patient, physician, technician, including technician initials.
* Identifiers: patient ID, MRN, accession number, Study ID, SSN.
* Dates and times.
* Institution / hospital.
* Age.
* Address, phone number and email address.
* Sex / gender.
* Diagnosis.

This model covers the same categories as visual_deidentification_v1_fast, and adds Sex / gender and Diagnosis.

## Predicted Entities

`NAME`, `IDENTIFIER`, `DATE`, `TIME`, `HOSPITAL`, `AGE`, `ADDRESS`, `PHONE`, `EMAIL`, `GENDER`, `DIAGNOSIS`

{:.btn-box}
<button class="button button-orange" disabled>Live Demo</button>
<button class="button button-orange" disabled>Open in Colab</button>
[Download](https://s3.amazonaws.com/auxdata.johnsnowlabs.com/clinical/ocr/visual_deidentification_v2_fast_en_7.0.2_3.4_1797591058761.zip){:.button.button-orange.button-orange-trans.arr.button-icon.hidden}
[Copy S3 URI](s3://auxdata.johnsnowlabs.com/clinical/ocr/visual_deidentification_v2_fast_en_7.0.2_3.4_1797591058761.zip){:.button.button-orange.button-orange-trans.button-icon.button-copy-s3}

## How to use



<div class="tabs-box" markdown="1">
{% include programmingLanguageSelectScalaPythonNLU.html %}
```python
dicom_to_image = DicomToImageV3() \
    .setInputCols(["content"]) \
    .setOutputCol("image_raw") \
    .setKeepInput(True)

phi_detector = ImageDocumentRegionDetector() \
    .pretrained("visual_deidentification_v2_fast", "en", "clinical/ocr") \
    .setInputCol("image_raw") \
    .setOutputCol("coordinates") \
    .setScoreThreshold(0.25)

draw_regions = DicomDrawRegions() \
    .setInputCol("content") \
    .setInputRegionsCol("coordinates") \
    .setOutputCol("dicom") \
    .setScaleFactor(1) \
    .setAggCols(["path", "content", "coordinates"]) \
    .setIgnoreSchema(True)

pipeline = PipelineModel(stages=[
    dicom_to_image,
    phi_detector,
    draw_regions
])

dicom_path = "path/to/*.dcm"
dicom_df = spark.read.format("binaryFile").load(dicom_path)

result = pipeline.transform(dicom_df)
```
```scala
val dicom_to_image = new DicomToImageV3()
    .setInputCols(Array("content"))
    .setOutputCol("image_raw")
    .setKeepInput(true)

val phi_detector = ImageDocumentRegionDetector
    .pretrained("visual_deidentification_v2_fast", "en", "clinical/ocr")
    .setInputCol("image_raw")
    .setOutputCol("coordinates")
    .setScoreThreshold(0.25)

val draw_regions = new DicomDrawRegions()
    .setInputCol("content")
    .setInputRegionsCol("coordinates")
    .setOutputCol("dicom")
    .setScaleFactor(1)
    .setAggCols(Array("path", "content", "coordinates"))
    .setIgnoreSchema(true)

val pipeline = new PipelineModel().setStages(Array(
    dicom_to_image,
    phi_detector,
    draw_regions))

val dicom_path = "path/to/*.dcm"
val dicom_df = spark.read.format("binaryFile").load(dicom_path)

val result = pipeline.transform(dicom_df)
```
</div>

{:.model-param}
## Model Information

{:.table-model}
|---|---|
|Model Name:|visual_deidentification_v2_fast|
|Type:|ocr|
|Compatibility:|Visual NLP 7.0.2+|
|License:|Licensed|
|Edition:|Official|
|Output Labels:|[phi_regions]|
|Language:|en|
|Size:|32.9 MB|