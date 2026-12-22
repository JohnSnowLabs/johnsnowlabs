---
layout: model
title: OCR small model v4 for printed text (OpenVINO)
author: John Snow Labs
name: ocr_small_printed_v4_ov
date: 2026-12-22
tags: [en, licensed, ocr, text_recognition, openvino]
task: OCR Text Detection & Recognition
language: en
edition: Visual NLP 7.0.3
spark_version: 3.0
supported: true
annotator: ImageToTextV4
article_header:
  type: cover
use_language_switcher: "Python-Scala-Java"
---

## Description

Ocr small model v4 for recognise printed text, for ImageToTextV4 in OpenVINO format. It reads one text line at a time from the text regions found by a text detector, and decodes the characters with CTC. It is a compact model, designed to run fast on CPU, and recognises printed text, digits and symbols. Besides the text, ImageToTextV4 outputs the position of every region, which can be used to locate entities in the image, for example to redact PHI.

## Predicted Entities



{:.btn-box}
<button class="button button-orange" disabled>Live Demo</button>
[Open in Colab](https://colab.research.google.com/github/JohnSnowLabs/visual-nlp-workshop/blob/master/jupyter/Dicom/SparkOcrDicomDeidFlaggingV2.ipynb){:.button.button-orange.button-orange-trans.co.button-icon}
[Download](https://s3.amazonaws.com/auxdata.johnsnowlabs.com/clinical/ocr/ocr_small_printed_v4_ov_en_7.0.3_3.0_1797940785689.zip){:.button.button-orange.button-orange-trans.arr.button-icon.hidden}
[Copy S3 URI](s3://auxdata.johnsnowlabs.com/clinical/ocr/ocr_small_printed_v4_ov_en_7.0.3_3.0_1797940785689.zip){:.button.button-orange.button-orange-trans.button-icon.button-copy-s3}

## How to use



<div class="tabs-box" markdown="1">
{% include programmingLanguageSelectScalaPythonNLU.html %}
```python
binary_to_image = BinaryToImage() \
    .setInputCol("content") \
    .setOutputCol("image") \
    .setImageType(ImageType.TYPE_3BYTE_BGR)

text_detector = ImageTextDetectorFast \
    .pretrained("image_text_detector_fast_ov", "en", "clinical/ocr") \
    .setInputCol("image") \
    .setOutputCol("text_regions")

ocr = ImageToTextV4 \
    .pretrained("ocr_small_printed_v4_ov", "en", "clinical/ocr") \
    .setInputCols(["image", "text_regions"]) \
    .setOutputCol("text")

pipeline = PipelineModel(stages=[
    binary_to_image,
    text_detector,
    ocr
])

imagePath = pkg_resources.resource_filename('sparkocr', 'resources/ocr/images/check.jpg')
image_df = spark.read.format("binaryFile").load(imagePath)

result = pipeline.transform(image_df).cache()
print(result.select("text").collect()[0].text)
```
```scala
val binary_to_image = new BinaryToImage()
    .setInputCol("content")
    .setOutputCol("image")
    .setImageType(ImageType.TYPE_3BYTE_BGR)

val text_detector = ImageTextDetectorFast
    .pretrained("image_text_detector_fast_ov", "en", "clinical/ocr")
    .setInputCol("image")
    .setOutputCol("text_regions")

val ocr = ImageToTextV4
    .pretrained("ocr_small_printed_v4_ov", "en", "clinical/ocr")
    .setInputCols(Array("image", "text_regions"))
    .setOutputCol("text")

val image_df = spark.read.format("binaryFile").load("check.jpg")

val pipeline = new Pipeline().setStages(Array(
    binary_to_image,
    text_detector,
    ocr))

val result = pipeline.fit(image_df).transform(image_df).cache()
result.select("text").show(false)
```
</div>

## Results

```bash
STARBuCkS Store #10208
11302 Euclid Avenue
Cleveland, 0H (216) 229-0749
CHK 664290
12/07/2014 06:43 PM
1912003. Drawer: 2. Reg: 2
Vt Pep Mocha 4.95
Shux Card 4.95
xXxxxxxxxxxx3228
Subtotal. $4.95
Total $4.95
Change Due $0.00
Check Closed
12/07/2014 06:43 PM
SBUX Card x3228 New Balance: 37.45
Card is registered.
```

{:.model-param}
## Model Information

{:.table-model}
|---|---|
|Model Name:|ocr_small_printed_v4_ov|
|Type:|ocr|
|Compatibility:|Visual NLP 7.0.3+|
|License:|Licensed|
|Edition:|Official|
|Language:|en|
|Size:|7.4 MB|

## Benchmarking

```bash
Character error rate (CER) on 9,482 text lines from Dicom images and on 2,464 receipt lines (CORD), and throughput with Spark on 32 CPU cores:

| Dataset | CER | Lines/s |
|---|---|---|
| Dicom text lines | 8.3% | 923 |
| Receipts (CORD) | 6.0% | - |
```