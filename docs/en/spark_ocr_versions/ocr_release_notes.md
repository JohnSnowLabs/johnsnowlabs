---
layout: docs
header: true
seotitle: Spark OCR | John Snow Labs
title: Spark OCR release notes
permalink: /docs/en/spark_ocr_versions/ocr_release_notes
key: docs-ocr-release-notes
modify_date: "16-12-2026"
show_nav: true
sidebar:
    nav: sparknlp-healthcare
---

<div class="h3-box" markdown="1">

## 7.0.2

Release date: 16-12-2026

## Visual NLP 7.0.2 Release Notes 🕶️

**We're glad to announce that Visual NLP 7.0.2 has been released! 📢📢📢**

</div><div class="h3-box" markdown="1">

## New Pipelines

`phi_dicom_corners_flagging_openvino`, `phi_dicom_corners_flagging_torch`: these two pipelines are PHI flagging pipelines that use the new VisualDecisionModel annotator.

| Pipeline Name | Time per Image | Hardware | Fscore* |
|---|---:|---|---:|
| `phi_dicom_corners_flagging_openvino` | 75 ms | AMD EPYC | 0.993 |
| `phi_dicom_corners_flagging_torch` | 12 / 16 ms (batch sizes 1 / 16) | NVIDIA RTX 2000 Ada GPU | 0.993 |

</div><div class="h3-box" markdown="1">

## New Decision Models

Two PHI flagging Decision Models:

* `visual_deidentification_v1_fast`: it flags the following PHI categories:
  * Names: Patient, physician, technician, including technician initials.
  * Identifiers: Patient ID, MRN, accession number, Study ID, SSN.
  * Dates and times.
  * Institution / hospital.
  * Age.
  * Address, phone number, and email address.

* `visual_deidentification_v2_fast`: this model covers the same categories as v1, but it adds: Sex / gender, and Diagnosis.

You can see these two models in action here: [SparkOcrDicomVisualDeIdentificationV2Fast.ipynb](https://github.com/JohnSnowLabs/visual-nlp-workshop/blob/master/jupyter/Dicom/SparkOcrDicomVisualDeIdentificationV2Fast.ipynb)


</div><div class="h3-box" markdown="1">

## New Style Matching Option for Obfuscation

New optional Style Matching feature for `ImageDrawRegions`. It fits the input document font, size, stroke, blur and ink colour of each obfuscated box, erases the original ink and draws the new text in that style. The best matching font is picked from a set of predefined fonts. This is a model-free, proprietary algorithm that comes with 15 bundled open fonts, and is also extendable to more fonts.

Below is an example of before/after for a sample document.

### Before

![Style Matching in ImageDrawRegions, before](/assets/images/ocr/before.png)

### After

![Style Matching in ImageDrawRegions, after](/assets/images/ocr/after.png)

### Options

* `setStyleMatching(True|False)`: enables the feature, which works when `patchImages=True`. Defaults to `False`.
* `setStyleFonts()`: adds more fonts for the algorithm to pick from.
* `setMaxParallelBoxes()`: how many boxes are rendered in parallel. Set a value > 1 if you want to leverage parallel processing.

</div><div class="h3-box" markdown="1">

## Compatibility:
Spark-NLP 7.0.2, and Spark-NLP for Healthcare 7.0.2. PySpark `>=3.0.0,<=4.3.0`.

</div><div class="h3-box" markdown="1">

## Previous versions

</div>

{%- include docs-sparckocr-pagination.html -%}
