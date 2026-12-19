---
layout: model
title: Clinical Deidentification Pipeline FlashBERT HL7 v1 (Document Wise)
author: John Snow Labs
name: clinical_deidentification_docwise_flashbert_hl7_v1
date: 2026-12-19
tags: [deidentification, deid, en, licensed, clinical, pipeline, docwise, flashbert, hl7, cda, fhir, hipaa]
task: [De-identification, Pipeline Healthcare]
language: en
edition: Healthcare NLP 7.0.2
spark_version: 3.4
supported: true
annotator: PipelineModel
article_header:
  type: cover
use_language_switcher: "Python-Scala-Java"
---

## Description

This pipeline de-identifies the protected health information (PHI) of clinical free text, such as the
narratives of HL7 C-CDA and FHIR documents and clinical notes, document-wise. It finds the 17 HIPAA entities
NAME, STREET, CITY, STATE, ZIP, DATE, AGE, PHONE_FAX_NUMBER, EMAIL, SSN, MRN, HEALTH_PLAN, ACCOUNT_NUMBER, DEVICE_ID, URL, IP_ADDRESS, OTHER_ID with the `flashbert_token_classifier_ner_deid_subentity_v4` model and rule-based annotators
(dates, phone and fax numbers, ZIP codes, ids, addresses, emails, URLs, IP addresses), also in table cells written as
"header : value". Three outputs:
- `masked`: every entity replaced by its label.
- `obfuscated`: fakes (ids and phone numbers of the same format) and shifted dates.
- `hipaa`: HIPAA Safe Harbor: names, addresses, contacts and ids masked by their label, dates as their year, ZIP codes to
their first 3 digits, no exact age over 89, cities replaced by fakes, states kept.
The examples show how to set a seed and a salt of your own, and how to de-identify FHIR resources with
`FhirDeIdentification`, HIPAA rules for the structured fields and the `hipaa` column for the free text.

{:.btn-box}
<button class="button button-orange" disabled>Live Demo</button>
<button class="button button-orange" disabled>Open in Colab</button>
[Download](https://s3.amazonaws.com/auxdata.johnsnowlabs.com/clinical/models/clinical_deidentification_docwise_flashbert_hl7_v1_en_7.0.2_3.4_1797679589737.zip){:.button.button-orange.button-orange-trans.arr.button-icon.hidden}
[Copy S3 URI](s3://auxdata.johnsnowlabs.com/clinical/models/clinical_deidentification_docwise_flashbert_hl7_v1_en_7.0.2_3.4_1797679589737.zip){:.button.button-orange.button-orange-trans.button-icon.button-copy-s3}

## How to use



<div class="tabs-box" markdown="1">
{% include programmingLanguageSelectScalaPythonNLU.html %}
```python
from sparknlp.base import LightPipeline
from sparknlp.pretrained import PretrainedPipeline
from sparknlp_jsl.annotator import FhirDeIdentification

deid_pipeline = PretrainedPipeline("clinical_deidentification_docwise_flashbert_hl7_v1", "en", "clinical/models")

text = """Dr. John Lee saw the patient, Emma Wilson, a 50-year-old woman, on 11/05/2024.
Medical record number: 56467890. Member ID: XKH4471209.
Phone : 444-456-7890 Email : emma.wilson@example.com
Address : 2475 Maple Ave, Springfield, IL 62701"""

deid_result = deid_pipeline.fullAnnotate(text)[0]

for column in ["masked", "obfuscated", "hipaa"]:
    print(f"{column}:\n{deid_result[column][0].result}\n")

# ---- Your own seed and salt ----
# The fakes (names, ids, cities, ages, shifted dates) derive from the seed and the salt: set your own, keep them secret
# and the same between runs, so that a value always gets the same fake. With a salt, the fakes are keyed hashes of the
# values and cannot be reproduced without it.
SEED = 1234567                            # your own number
SALT = "<a long random secret of yours>"  # e.g. from a secret manager
EXTRACTION_DATE = "2026-12-01"            # the date of your data: ages over 89

deid_stages = {stage.getOutputCol(): stage for stage in deid_pipeline.model.stages
               if type(stage).__name__ == "LightDeIdentification"}
for stage in deid_stages.values():
    stage.setSeed(SEED).setObfuscationSalt(SALT)


# a LightPipeline with the new settings
custom_deid = LightPipeline(deid_pipeline.model)
custom_result = custom_deid.fullAnnotate(text)[0]
print(custom_result["hipaa"][0].result)

# ---- FHIR ----
# FhirDeIdentification needs the FHIR de-identification build of Healthcare NLP:
# spark = sparknlp_jsl.start(SECRET, fhir_deid=True)
# SEED, SALT and EXTRACTION_DATE: see "Your own seed and salt" above

# The same seed and salt on the de-identification stages of the pipeline (the free text) as on FhirDeIdentification
# (the structured fields), so that a value gets the same fake in both
for stage in deid_pipeline.model.stages:
    if type(stage).__name__ == "LightDeIdentification":
        stage.setSeed(SEED).setObfuscationSalt(SALT)
# an empty transform(): the parameters set in Python are copied to the stages of the JVM, which FhirDeIdentification
# runs (nothing is computed: no action follows)
deid_pipeline.model.transform(spark.createDataFrame([[""]]).toDF("text"))

# HIPAA Safe Harbor rules of the structured fields (FHIR R4): by path ...
fhir_rules = {
    "id": "ID",                       # resource ids: consistent pseudonyms, the references stay resolvable
    "Patient.birthDate": "DOB",       # the year; 90 or older at the extraction date: the 90-or-older year
    "Patient.photo": "REMOVE",
    "Location.position": "REMOVE",    # latitude and longitude
    "Device.serialNumber": "REMOVE",
    "Device.lotNumber": "REMOVE",
    "Device.udiCarrier": "REMOVE",
    "Device.distinctIdentifier": "REMOVE",
    "Coverage.subscriberId": "REMOVE",  # health plan beneficiary number
}
# ... and by data type, wherever it appears
fhir_data_type_rules = {
    "date": "DATE", "dateTime": "DATE", "instant": "DATE",  # the year (instants need a full date: shifted)
    "HumanName.family": "LAST_NAME",
    "HumanName.given": "FIRST_NAME",
    "HumanName.text": "NAME",
    "ContactPoint": "REMOVE",         # phone and fax numbers, emails, URLs
    "Address.line": "REMOVE",
    "Address.city": "REMOVE",
    "Address.district": "REMOVE",
    "Address.text": "REMOVE",
    "Address.postalCode": "ZIP",      # the first 3 digits; the state is kept
    "Identifier": "REMOVE",           # MRNs, SSNs, member, account and license numbers
    "Reference.reference": "ID",
    "Reference.display": "REMOVE",
    "Attachment.data": "REMOVE",
    "Attachment.url": "REMOVE",
}

fhir_deid = (
    FhirDeIdentification()
    .setFhirVersion("R4")
    .setParserType("JSON")
    .setMode("obfuscate")
    .setSeed(SEED)
    .setObfuscationSalt(SALT)
    .setMappingRules(fhir_rules)
    .setDataTypeRules(fhir_data_type_rules)
    .setDateToYear(True)
    .setAgeReferenceDate(EXTRACTION_DATE)
    .setObfuscateZipByHipaa(True)
    .setObfuscateZipRestrictedPrefixes(["036", "059", "102", "202", "203", "204", "205", "369", "556", "692",
                                        "753", "772", "821", "823", "878", "879", "884", "893"])
    # the free text (narratives, notes, descriptions) by the "hipaa" column of the pipeline; table cells are sent with
    # their header ("Phone : (217) 555-0143")
    .setFreeTextPaths(["text.div", "note.text", "description", "comment", "conclusion"])
    .setFreeTextDataTypes(["Extension.valueString", "Extension.valueMarkdown"])
    .setTableHandling(True)
    .setPipeline(spark, deid_pipeline, "hipaa")
)

fhir_bundle = """{
  "resourceType": "Bundle", "type": "collection",
  "entry": [
    {"resource": {
      "resourceType": "Patient", "id": "pat-001",
      "text": {"status": "generated",
               "div": "<div xmlns='http://www.w3.org/1999/xhtml'><table><tr><th>Name</th><th>Phone</th></tr><tr><td>Maria Lopez</td><td>(217) 555-0143</td></tr></table></div>"},
      "identifier": [{"system": "urn:oid:2.16.840.1.113883.19.5", "value": "4471932"}],
      "name": [{"family": "Lopez", "given": ["Maria"]}],
      "telecom": [{"system": "phone", "value": "(217) 555-0143"}],
      "gender": "female", "birthDate": "1931-08-30",
      "address": [{"line": ["1200 Oak Ridge Rd"], "city": "Springfield", "state": "IL", "postalCode": "62704"}]}},
    {"resource": {
      "resourceType": "Observation", "id": "obs-001", "status": "final",
      "code": {"text": "Progress note"},
      "subject": {"reference": "Patient/pat-001", "display": "Maria Lopez"},
      "effectiveDateTime": "2024-03-14T10:30:00-05:00",
      "note": [{"text": "Ms. Lopez, a 94-year-old woman, was seen by Dr. Alan Brooks on March 15, 2024. Member ID: W123456789. Call 217-555-0199 with questions."}]}}
  ]}"""

print(fhir_deid.deidentify(fhir_bundle))

```

{:.jsl-block}
```python
from johnsnowlabs import nlp
from sparknlp_jsl.annotator import FhirDeIdentification

deid_pipeline = nlp.PretrainedPipeline("clinical_deidentification_docwise_flashbert_hl7_v1", "en", "clinical/models")

text = """Dr. John Lee saw the patient, Emma Wilson, a 50-year-old woman, on 11/05/2024.
Medical record number: 56467890. Member ID: XKH4471209.
Phone : 444-456-7890 Email : emma.wilson@example.com
Address : 2475 Maple Ave, Springfield, IL 62701"""

deid_result = deid_pipeline.fullAnnotate(text)[0]

for column in ["masked", "obfuscated", "hipaa"]:
    print(f"{column}:\n{deid_result[column][0].result}\n")

# ---- Your own seed and salt ----
# The fakes (names, ids, cities, ages, shifted dates) derive from the seed and the salt: set your own, keep them secret
# and the same between runs, so that a value always gets the same fake. With a salt, the fakes are keyed hashes of the
# values and cannot be reproduced without it.
SEED = 1234567                            # your own number
SALT = "<a long random secret of yours>"  # e.g. from a secret manager
EXTRACTION_DATE = "2026-12-01"            # the date of your data: ages over 89

deid_stages = {stage.getOutputCol(): stage for stage in deid_pipeline.model.stages
               if type(stage).__name__ == "LightDeIdentification"}
for stage in deid_stages.values():
    stage.setSeed(SEED).setObfuscationSalt(SALT)


# a LightPipeline with the new settings
custom_deid = nlp.LightPipeline(deid_pipeline.model)
custom_result = custom_deid.fullAnnotate(text)[0]
print(custom_result["hipaa"][0].result)

# ---- FHIR ----
# FhirDeIdentification needs the FHIR de-identification build of Healthcare NLP:
# spark = sparknlp_jsl.start(SECRET, fhir_deid=True)
# SEED, SALT and EXTRACTION_DATE: see "Your own seed and salt" above

# The same seed and salt on the de-identification stages of the pipeline (the free text) as on FhirDeIdentification
# (the structured fields), so that a value gets the same fake in both
for stage in deid_pipeline.model.stages:
    if type(stage).__name__ == "LightDeIdentification":
        stage.setSeed(SEED).setObfuscationSalt(SALT)
# an empty transform(): the parameters set in Python are copied to the stages of the JVM, which FhirDeIdentification
# runs (nothing is computed: no action follows)
deid_pipeline.model.transform(spark.createDataFrame([[""]]).toDF("text"))

# HIPAA Safe Harbor rules of the structured fields (FHIR R4): by path ...
fhir_rules = {
    "id": "ID",                       # resource ids: consistent pseudonyms, the references stay resolvable
    "Patient.birthDate": "DOB",       # the year; 90 or older at the extraction date: the 90-or-older year
    "Patient.photo": "REMOVE",
    "Location.position": "REMOVE",    # latitude and longitude
    "Device.serialNumber": "REMOVE",
    "Device.lotNumber": "REMOVE",
    "Device.udiCarrier": "REMOVE",
    "Device.distinctIdentifier": "REMOVE",
    "Coverage.subscriberId": "REMOVE",  # health plan beneficiary number
}
# ... and by data type, wherever it appears
fhir_data_type_rules = {
    "date": "DATE", "dateTime": "DATE", "instant": "DATE",  # the year (instants need a full date: shifted)
    "HumanName.family": "LAST_NAME",
    "HumanName.given": "FIRST_NAME",
    "HumanName.text": "NAME",
    "ContactPoint": "REMOVE",         # phone and fax numbers, emails, URLs
    "Address.line": "REMOVE",
    "Address.city": "REMOVE",
    "Address.district": "REMOVE",
    "Address.text": "REMOVE",
    "Address.postalCode": "ZIP",      # the first 3 digits; the state is kept
    "Identifier": "REMOVE",           # MRNs, SSNs, member, account and license numbers
    "Reference.reference": "ID",
    "Reference.display": "REMOVE",
    "Attachment.data": "REMOVE",
    "Attachment.url": "REMOVE",
}

fhir_deid = (
    FhirDeIdentification()
    .setFhirVersion("R4")
    .setParserType("JSON")
    .setMode("obfuscate")
    .setSeed(SEED)
    .setObfuscationSalt(SALT)
    .setMappingRules(fhir_rules)
    .setDataTypeRules(fhir_data_type_rules)
    .setDateToYear(True)
    .setAgeReferenceDate(EXTRACTION_DATE)
    .setObfuscateZipByHipaa(True)
    .setObfuscateZipRestrictedPrefixes(["036", "059", "102", "202", "203", "204", "205", "369", "556", "692",
                                        "753", "772", "821", "823", "878", "879", "884", "893"])
    # the free text (narratives, notes, descriptions) by the "hipaa" column of the pipeline; table cells are sent with
    # their header ("Phone : (217) 555-0143")
    .setFreeTextPaths(["text.div", "note.text", "description", "comment", "conclusion"])
    .setFreeTextDataTypes(["Extension.valueString", "Extension.valueMarkdown"])
    .setTableHandling(True)
    .setPipeline(spark, deid_pipeline, "hipaa")
)

fhir_bundle = """{
  "resourceType": "Bundle", "type": "collection",
  "entry": [
    {"resource": {
      "resourceType": "Patient", "id": "pat-001",
      "text": {"status": "generated",
               "div": "<div xmlns='http://www.w3.org/1999/xhtml'><table><tr><th>Name</th><th>Phone</th></tr><tr><td>Maria Lopez</td><td>(217) 555-0143</td></tr></table></div>"},
      "identifier": [{"system": "urn:oid:2.16.840.1.113883.19.5", "value": "4471932"}],
      "name": [{"family": "Lopez", "given": ["Maria"]}],
      "telecom": [{"system": "phone", "value": "(217) 555-0143"}],
      "gender": "female", "birthDate": "1931-08-30",
      "address": [{"line": ["1200 Oak Ridge Rd"], "city": "Springfield", "state": "IL", "postalCode": "62704"}]}},
    {"resource": {
      "resourceType": "Observation", "id": "obs-001", "status": "final",
      "code": {"text": "Progress note"},
      "subject": {"reference": "Patient/pat-001", "display": "Maria Lopez"},
      "effectiveDateTime": "2024-03-14T10:30:00-05:00",
      "note": [{"text": "Ms. Lopez, a 94-year-old woman, was seen by Dr. Alan Brooks on March 15, 2024. Member ID: W123456789. Call 217-555-0199 with questions."}]}}
  ]}"""

print(fhir_deid.deidentify(fhir_bundle))

```
```scala
import com.johnsnowlabs.nlp.LightPipeline
import com.johnsnowlabs.nlp.annotators.deid.LightDeIdentification
import com.johnsnowlabs.nlp.pretrained.PretrainedPipeline

val deid_pipeline = PretrainedPipeline("clinical_deidentification_docwise_flashbert_hl7_v1", "en", "clinical/models")

val text = """Dr. John Lee saw the patient, Emma Wilson, a 50-year-old woman, on 11/05/2024.
Medical record number: 56467890. Member ID: XKH4471209.
Phone : 444-456-7890 Email : emma.wilson@example.com
Address : 2475 Maple Ave, Springfield, IL 62701"""

val deid_result = deid_pipeline.fullAnnotate(text)

// your own seed and salt: keep them secret and the same between runs
val SEED = 1234567
val SALT = "<a long random secret of yours>"
deid_pipeline.model.stages.foreach {
  case stage: LightDeIdentification => stage.setSeed(SEED).setObfuscationSalt(SALT)
  case _ =>
}
val custom_result = new LightPipeline(deid_pipeline.model).fullAnnotate(text)

```
</div>

## Results

```bash
masked
----------------------------------------
Dr. <NAME> saw the patient, <NAME>, a <AGE>woman, on <DATE>.
Medical record number: <MRN>. Member ID: <HEALTH_PLAN>.
Phone : <PHONE_FAX_NUMBER> Email : <EMAIL>
Address : <STREET>, <CITY>, <STATE> <ZIP>

obfuscated
----------------------------------------
Dr. Valerie Aho saw the patient, Johnathon Bunde, a 55-year-oldwoman, on 12/15/2024.
Medical record number: 78689012. Member ID: GTS6693421.
Phone : 666-678-9012 Email : amani@yahoo.com
Address : 6711 South New Braunfels,suite 100, Tomah, KY 84923

hipaa
----------------------------------------
Dr. <NAME> saw the patient, <NAME>, a 50-year-oldwoman, on 12/15/2024.
Medical record number: <MRN>. Member ID: <HEALTH_PLAN>.
Phone : <PHONE_FAX_NUMBER> Email : <EMAIL>
Address : <STREET>, Tomah, IL 627**
```

{:.model-param}
## Model Information

{:.table-model}
|---|---|
|Model Name:|clinical_deidentification_docwise_flashbert_hl7_v1|
|Type:|pipeline|
|Compatibility:|Healthcare NLP 7.0.2+|
|License:|Licensed|
|Edition:|Official|
|Language:|en|
|Size:|606.1 MB|

## Included Models

- DocumentAssembler
- TokenizerModel
- RegexMatcherInternalModel
- RegexMatcherInternalModel
- RegexMatcherInternalModel
- RegexMatcherInternalModel
- ContextualParserModel
- RegexMatcherInternalModel
- TextMatcherInternalModel
- TextMatcherInternalModel
- ContextualParserModel
- ContextualParserModel
- ContextualParserModel
- RegexMatcherInternalModel
- ContextualParserModel
- ContextualParserModel
- ContextualParserModel
- ContextualParserModel
- ContextualParserModel
- RegexMatcherInternalModel
- ContextualParserModel
- ContextualParserModel
- ContextualParserModel
- ContextualParserModel
- MedicalFlashBertForTokenClassifier
- ChunkMergeModel
- ChunkMergeModel
- ChunkMergeModel
- ChunkMergeModel
- ChunkMergeModel
- LightDeIdentification
- LightDeIdentification
- LightDeIdentification