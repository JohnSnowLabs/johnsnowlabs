---
layout: model
title: Fast PHI flagging Model v2
author: John Snow Labs
name: visual_deidentification_v2_fast
date: 2026-12-18
tags: [en, licensed]
task: OCR Object Detection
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

This is a PHI flagging Decision Model that can detect multiple PHI classes in images, without OCR, in milliseconds. It covers the same PHI classes as visual_deidentification_v1_fast, and adds Sex / gender and Diagnosis.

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
model = ImageObjectDetector.pretrained('visual_deidentification_v2_fast', 'en', 'clinical/ocr')
model.transform(image_df)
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
|Dependencies:|None|
