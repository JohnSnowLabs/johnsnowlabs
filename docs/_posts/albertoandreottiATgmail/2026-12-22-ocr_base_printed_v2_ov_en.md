---
layout: model
title: ImageToTextV2-OpenVino
author: John Snow Labs
name: ocr_base_printed_v2_ov
date: 2026-12-22
tags: [en, licensed]
task: OCR Text Detection & Recognition
language: en
edition: Visual NLP 7.0.2
spark_version: 3.2
supported: true
annotator: ImageToTextV2
article_header:
  type: cover
use_language_switcher: "Python-Scala-Java"
---

## Description

This is an OpenVino version of the previous ImageToTextV2 OCR engine. It delivers an accuracy rate similar to previous versions, but a speed up of ~5X.

## Predicted Entities



{:.btn-box}
<button class="button button-orange" disabled>Live Demo</button>
<button class="button button-orange" disabled>Open in Colab</button>
[Download](https://s3.amazonaws.com/auxdata.johnsnowlabs.com/clinical/ocr/ocr_base_printed_v2_ov_en_7.0.2_3.2_1797943269356.zip){:.button.button-orange.button-orange-trans.arr.button-icon.hidden}
[Copy S3 URI](s3://auxdata.johnsnowlabs.com/clinical/ocr/ocr_base_printed_v2_ov_en_7.0.2_3.2_1797943269356.zip){:.button.button-orange.button-orange-trans.button-icon.button-copy-s3}

## How to use

ocr = ImageToTextv2().pretrained("ocr_base_printed_v2_ov", "en", "clinical/ocr")
ocr.setInputCols(["image"])
ocr.setOutputCol("text")

result = ocr.transform(image_text_lines_df).collect()
print(result[0].text)

<div class="tabs-box" markdown="1">
{% include programmingLanguageSelectScalaPythonNLU.html %}
```python
ocr = ImageToTextv2().pretrained("ocr_base_printed_v2_ov", "en", "clinical/ocr")
ocr.setInputCols(["image"])
ocr.setOutputCol("text")

result = ocr.transform(image_text_lines_df).collect()
print(result[0].text)
```

</div>

{:.model-param}
## Model Information

{:.table-model}
|---|---|
|Model Name:|ocr_base_printed_v2_ov|
|Type:|ocr|
|Compatibility:|Visual NLP 7.0.2+|
|License:|Licensed|
|Edition:|Official|
|Language:|en|
|Size:|226.6 MB|