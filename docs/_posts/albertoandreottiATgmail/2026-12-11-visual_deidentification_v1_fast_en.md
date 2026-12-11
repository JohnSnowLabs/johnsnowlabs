---
layout: model
title: Fast PHI flagging Model
author: John Snow Labs
name: visual_deidentification_v1_fast
date: 2026-12-11
tags: [en, licensed]
task: OCR Object Detection
language: en
edition: Visual NLP 5.0.0
spark_version: 3.4
supported: true
annotator: ImageTableDetector
article_header:
  type: cover
use_language_switcher: "Python-Scala-Java"
---

## Description

This is a PHI flagging Decision Model that can detect multiple PHI classes in images, without OCR, in milliseconds.

## Predicted Entities



{:.btn-box}
<button class="button button-orange" disabled>Live Demo</button>
<button class="button button-orange" disabled>Open in Colab</button>
[Download](https://s3.amazonaws.com/auxdata.johnsnowlabs.com/clinical/ocr/visual_deidentification_v1_fast_en_5.0.0_3.4_1796998770603.zip){:.button.button-orange.button-orange-trans.arr.button-icon.hidden}
[Copy S3 URI](s3://auxdata.johnsnowlabs.com/clinical/ocr/visual_deidentification_v1_fast_en_5.0.0_3.4_1796998770603.zip){:.button.button-orange.button-orange-trans.button-icon.button-copy-s3}

## How to use



<div class="tabs-box" markdown="1">
{% include programmingLanguageSelectScalaPythonNLU.html %}
```python
model = ImageObjectDetector.pretrained('visual_deidentification_v1_fast', 'en', 'clinical/ocr')
model.transform(image_df)
```

</div>

{:.model-param}
## Model Information

{:.table-model}
|---|---|
|Model Name:|visual_deidentification_v1_fast|
|Type:|ocr|
|Compatibility:|Visual NLP 5.0.0+|
|License:|Licensed|
|Edition:|Official|
|Output Labels:|[phi_regions]|
|Language:|en|
|Size:|32.9 MB|
|Dependencies:|None|