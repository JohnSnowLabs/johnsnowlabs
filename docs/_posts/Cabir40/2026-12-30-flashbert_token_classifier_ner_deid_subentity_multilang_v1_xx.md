---
layout: model
title: FlashBERT PHI NER - Multilingual (flashbert_token_classifier_ner_deid_subentity_multilang_v1)
author: John Snow Labs
name: flashbert_token_classifier_ner_deid_subentity_multilang_v1
date: 2026-12-30
tags: [licensed, xx, clinical, flashbert, multilingual, deid, onnx]
task: Named Entity Recognition
language: xx
edition: Healthcare NLP 7.0.3
spark_version: 3.4
supported: true
engine: onnx
annotator: MedicalFlashBertForTokenClassifier
article_header:
  type: cover
use_language_switcher: "Python-Scala-Java"
---

## Description

This FlashBERT PHI NER finds 22 kinds of entities in clinical text in several languages.

## Predicted Entities

`ACCOUNT`, `AGE`, `CITY`, `COUNTRY`, `DATE`, `DOCTOR`, `EMAIL`, `HOSPITAL`, `IDNUM`, `IP`, `LOCATION`, `MEDICALRECORD`, `ORGANIZATION`, `PATIENT`, `PHONE`, `PLATE`, `PROFESSION`, `SSN`, `STATE`, `STREET`, `URL`, `ZIP`

{:.btn-box}
<button class="button button-orange" disabled>Live Demo</button>
<button class="button button-orange" disabled>Open in Colab</button>
[Download](https://s3.amazonaws.com/auxdata.johnsnowlabs.com/clinical/models/flashbert_token_classifier_ner_deid_subentity_multilang_v1_xx_7.0.3_3.4_1798642145026.zip){:.button.button-orange.button-orange-trans.arr.button-icon.hidden}
[Copy S3 URI](s3://auxdata.johnsnowlabs.com/clinical/models/flashbert_token_classifier_ner_deid_subentity_multilang_v1_xx_7.0.3_3.4_1798642145026.zip){:.button.button-orange.button-orange-trans.button-icon.button-copy-s3}

## How to use



<div class="tabs-box" markdown="1">
{% include programmingLanguageSelectScalaPythonNLU.html %}
```python
document_assembler = DocumentAssembler() \
    .setInputCol("text") \
    .setOutputCol("document")

ner_model = MedicalFlashBertForTokenClassifier.pretrained("flashbert_token_classifier_ner_deid_subentity_multilang_v1", "xx", "clinical/models") \
    .setInputCols(["document"]) \
    .setOutputCol("ner_chunk")

pipeline = Pipeline(stages=[
    document_assembler,
    ner_model
])

text = """English
Dr. Ines Falk saw Tom Berg, a 61-year-old baker, on 2031-04-09 at Lakeside Hospital in Denver, Colorado 80203. The patient reported persistent chest pain and shortness of breath. He was born on 1970-02-14 and lives at 125 Oak Street, Denver.
MRN: 5583021. SSN: 123-45-6789. Phone: (415) 555-0137, e-mail: t.berg@example.org, web: www.example.org, IP: 192.0.2.44.
His wife, Anna Berg, accompanied him to the appointment.

French
Le 14 septembre 2026, le Dr Sophie Laurent a reçu M. Jean Dupont, âgé de 58 ans, au service de cardiologie de l'hôpital Saint-Louis à Paris. Le patient, né le 23 avril 1968 à Lyon, travaille comme comptable chez Martin Services. Il présente une hypertension artérielle et des douleurs thoraciques intermittentes.
Adresse : 24 rue des Lilas, 75019 Paris. Numéro de sécurité sociale (NIR) : 1 68 04 69 123 456 00. Numéro de dossier médical : FR-458721. Téléphone : 06 12 34 56 78. Courriel : jean.dupont@example.org
Son épouse, Claire Dupont, est désignée comme personne à contacter en cas d'urgence. Adresse IP : 192.0.2.45.

Italian
Il 18 ottobre 2026, la dott.ssa Elena Rossi ha visitato il sig. Marco Bianchi, di 54 anni, presso il reparto di neurologia dell'Ospedale Niguarda di Milano. Il paziente, nato il 7 giugno 1972 a Torino, lavora come ingegnere presso Alfa Tecnologie S.r.l. Riferisce cefalea persistente e vertigini.
Indirizzo di residenza: Via Roma 42, 20121 Milano. Codice fiscale: BNCMRC72H07L219X. Numero di cartella clinica: IT-784521. Tessera sanitaria: 80380000000000000000. Telefono: +39 320 123 4567. E-mail: marco.bianchi@example.org.
La moglie, Giulia Verdi, ha accompagnato il paziente. Targa del veicolo: AB123CD. Indirizzo IP: 192.0.2.46.

German
Am 12. November 2026 wurde Herr Thomas Müller, 62 Jahre alt, von Dr. Anna Schneider in der kardiologischen Abteilung der Charité in Berlin untersucht. Der Patient wurde am 15. Februar 1964 in Hamburg geboren und arbeitet als Elektriker bei Weber Elektrotechnik GmbH. Er leidet unter Diabetes mellitus Typ 2 und arterieller Hypertonie.
Wohnanschrift: Gartenstraße 18, 10115 Berlin. Patientennummer: DE-582014. Krankenversichertennummer: A123456789. Steuer-ID: 12345678901. Telefonnummer: +49 151 23456789. E-Mail: thomas.mueller@example.org.
Seine Ehefrau, Sabine Müller, wurde als Notfallkontakt eingetragen. Kfz-Kennzeichen: B-AB 1234. IP-Adresse: 192.0.2.47.

Spanish
El 21 de octubre de 2026, la Dra. Laura García atendió a don Carlos Martínez López, de 59 años, en el servicio de medicina interna del Hospital Universitario La Paz, en Madrid. El paciente nació el 10 de mayo de 1967 en Valencia y trabaja como conductor en Transportes García S.L. Presenta antecedentes de asma y dificultad respiratoria.
Domicilio: Calle Mayor 35, 28013 Madrid. DNI: 12345678X. Número de la Seguridad Social: 28/1234567890. Número de historia clínica: ES-784512. Teléfono: +34 612 345 678. Correo electrónico: carlos.martinez@example.org.
Su esposa, Ana Fernández Ruiz, figura como contacto de emergencia. Matrícula del vehículo: 1234 BCD. Dirección IP: 192.0.2.48.

Dutch:
Op 5 november 2026 zagen wij de heer Peter De Vries, geboren op 12 maart 1965, op de afdeling cardiologie van het Meander Medisch Centrum in Amersfoort. Hij is geboren in Turkije en werkt als vrachtwagenchauffeur bij Bakker Transport. Hij kwam met pijn op de borst. Het ECG en het bloedonderzoek waren normaal.
Adres: Kerkstraat 24, 3811 AB Amersfoort. BSN: 123456789. Patiëntnummer: 7845021. E-mailadres: p.devries@example.org.
Zijn partner, Maria Jansen, is bereikbaar op 06 3456 7890. Hij kwam met de auto, kenteken AB-123-C, en stond geparkeerd op 52.1561, 5.3878.


Turkish
15 Kasım 2026 tarihinde Dr. Ayşe Yılmaz, 57 yaşındaki Mehmet Kaya'yı Ankara Şehir Hastanesi Kardiyoloji Bölümünde muayene etti. Hasta, 8 Mart 1969 tarihinde İzmir'de doğmuştur ve Yıldız Lojistik şirketinde kamyon şoförü olarak çalışmaktadır. Göğüs ağrısı, nefes darlığı ve çarpıntı şikâyetleri bulunmaktadır.
Adres: Atatürk Mahallesi, Cumhuriyet Caddesi No: 24, Çankaya, Ankara 06420. T.C. Kimlik No: 12345678901. Hasta protokol numarası: TR-458721. Telefon: +90 532 123 45 67. E-posta: mehmet.kaya@example.org.
Hastanın eşi Fatma Kaya, acil durumda aranacak kişi olarak kaydedilmiştir. Araç plakası: 06 ABC 123. IP adresi: 192.0.2.49


Portuguese
No dia 9 de setembro de 2026, a Dra. Sofia Almeida observou o Sr. João Ferreira, de 63 anos, no serviço de cardiologia do Hospital de Santa Maria, em Lisboa. O utente nasceu a 17 de janeiro de 1963, no Porto, e trabalha como motorista na empresa Silva Transportes. Apresenta antecedentes de insuficiência cardíaca e hipertensão arterial.
Morada: Rua das Flores, n.º 28, 1200-195 Lisboa. NIF: 123456789. Número de utente do SNS: 987654321. Número de processo clínico: PT-458721. Telefone: +351 912 345 678. Correio eletrónico: joao.ferreira@example.org.
A esposa, Maria Costa, foi indicada como contacto de emergência. Matrícula: AA-12-BC. Endereço IP: 192.0.2.50."""

data = spark.createDataFrame([[text]]).toDF("text")

result = pipeline.fit(data).transform(data)
```

{:.jsl-block}
```python
from johnsnowlabs import nlp, medical

document_assembler = nlp.DocumentAssembler() \
    .setInputCol("text") \
    .setOutputCol("document")

ner_model = medical.MedicalFlashBertForTokenClassifier.pretrained("flashbert_token_classifier_ner_deid_subentity_multilang_v1", "xx", "clinical/models") \
    .setInputCols(["document"]) \
    .setOutputCol("ner_chunk")

pipeline = nlp.Pipeline(stages=[
    document_assembler,
    ner_model
])

text = """English
Dr. Ines Falk saw Tom Berg, a 61-year-old baker, on 2031-04-09 at Lakeside Hospital in Denver, Colorado 80203. The patient reported persistent chest pain and shortness of breath. He was born on 1970-02-14 and lives at 125 Oak Street, Denver.
MRN: 5583021. SSN: 123-45-6789. Phone: (415) 555-0137, e-mail: t.berg@example.org, web: www.example.org, IP: 192.0.2.44.
His wife, Anna Berg, accompanied him to the appointment.

French
Le 14 septembre 2026, le Dr Sophie Laurent a reçu M. Jean Dupont, âgé de 58 ans, au service de cardiologie de l'hôpital Saint-Louis à Paris. Le patient, né le 23 avril 1968 à Lyon, travaille comme comptable chez Martin Services. Il présente une hypertension artérielle et des douleurs thoraciques intermittentes.
Adresse : 24 rue des Lilas, 75019 Paris. Numéro de sécurité sociale (NIR) : 1 68 04 69 123 456 00. Numéro de dossier médical : FR-458721. Téléphone : 06 12 34 56 78. Courriel : jean.dupont@example.org
Son épouse, Claire Dupont, est désignée comme personne à contacter en cas d'urgence. Adresse IP : 192.0.2.45.

Italian
Il 18 ottobre 2026, la dott.ssa Elena Rossi ha visitato il sig. Marco Bianchi, di 54 anni, presso il reparto di neurologia dell'Ospedale Niguarda di Milano. Il paziente, nato il 7 giugno 1972 a Torino, lavora come ingegnere presso Alfa Tecnologie S.r.l. Riferisce cefalea persistente e vertigini.
Indirizzo di residenza: Via Roma 42, 20121 Milano. Codice fiscale: BNCMRC72H07L219X. Numero di cartella clinica: IT-784521. Tessera sanitaria: 80380000000000000000. Telefono: +39 320 123 4567. E-mail: marco.bianchi@example.org.
La moglie, Giulia Verdi, ha accompagnato il paziente. Targa del veicolo: AB123CD. Indirizzo IP: 192.0.2.46.

German
Am 12. November 2026 wurde Herr Thomas Müller, 62 Jahre alt, von Dr. Anna Schneider in der kardiologischen Abteilung der Charité in Berlin untersucht. Der Patient wurde am 15. Februar 1964 in Hamburg geboren und arbeitet als Elektriker bei Weber Elektrotechnik GmbH. Er leidet unter Diabetes mellitus Typ 2 und arterieller Hypertonie.
Wohnanschrift: Gartenstraße 18, 10115 Berlin. Patientennummer: DE-582014. Krankenversichertennummer: A123456789. Steuer-ID: 12345678901. Telefonnummer: +49 151 23456789. E-Mail: thomas.mueller@example.org.
Seine Ehefrau, Sabine Müller, wurde als Notfallkontakt eingetragen. Kfz-Kennzeichen: B-AB 1234. IP-Adresse: 192.0.2.47.

Spanish
El 21 de octubre de 2026, la Dra. Laura García atendió a don Carlos Martínez López, de 59 años, en el servicio de medicina interna del Hospital Universitario La Paz, en Madrid. El paciente nació el 10 de mayo de 1967 en Valencia y trabaja como conductor en Transportes García S.L. Presenta antecedentes de asma y dificultad respiratoria.
Domicilio: Calle Mayor 35, 28013 Madrid. DNI: 12345678X. Número de la Seguridad Social: 28/1234567890. Número de historia clínica: ES-784512. Teléfono: +34 612 345 678. Correo electrónico: carlos.martinez@example.org.
Su esposa, Ana Fernández Ruiz, figura como contacto de emergencia. Matrícula del vehículo: 1234 BCD. Dirección IP: 192.0.2.48.

Dutch:
Op 5 november 2026 zagen wij de heer Peter De Vries, geboren op 12 maart 1965, op de afdeling cardiologie van het Meander Medisch Centrum in Amersfoort. Hij is geboren in Turkije en werkt als vrachtwagenchauffeur bij Bakker Transport. Hij kwam met pijn op de borst. Het ECG en het bloedonderzoek waren normaal.
Adres: Kerkstraat 24, 3811 AB Amersfoort. BSN: 123456789. Patiëntnummer: 7845021. E-mailadres: p.devries@example.org.
Zijn partner, Maria Jansen, is bereikbaar op 06 3456 7890. Hij kwam met de auto, kenteken AB-123-C, en stond geparkeerd op 52.1561, 5.3878.


Turkish
15 Kasım 2026 tarihinde Dr. Ayşe Yılmaz, 57 yaşındaki Mehmet Kaya'yı Ankara Şehir Hastanesi Kardiyoloji Bölümünde muayene etti. Hasta, 8 Mart 1969 tarihinde İzmir'de doğmuştur ve Yıldız Lojistik şirketinde kamyon şoförü olarak çalışmaktadır. Göğüs ağrısı, nefes darlığı ve çarpıntı şikâyetleri bulunmaktadır.
Adres: Atatürk Mahallesi, Cumhuriyet Caddesi No: 24, Çankaya, Ankara 06420. T.C. Kimlik No: 12345678901. Hasta protokol numarası: TR-458721. Telefon: +90 532 123 45 67. E-posta: mehmet.kaya@example.org.
Hastanın eşi Fatma Kaya, acil durumda aranacak kişi olarak kaydedilmiştir. Araç plakası: 06 ABC 123. IP adresi: 192.0.2.49


Portuguese
No dia 9 de setembro de 2026, a Dra. Sofia Almeida observou o Sr. João Ferreira, de 63 anos, no serviço de cardiologia do Hospital de Santa Maria, em Lisboa. O utente nasceu a 17 de janeiro de 1963, no Porto, e trabalha como motorista na empresa Silva Transportes. Apresenta antecedentes de insuficiência cardíaca e hipertensão arterial.
Morada: Rua das Flores, n.º 28, 1200-195 Lisboa. NIF: 123456789. Número de utente do SNS: 987654321. Número de processo clínico: PT-458721. Telefone: +351 912 345 678. Correio eletrónico: joao.ferreira@example.org.
A esposa, Maria Costa, foi indicada como contacto de emergência. Matrícula: AA-12-BC. Endereço IP: 192.0.2.50."""

data = spark.createDataFrame([[text]]).toDF("text")

result = pipeline.fit(data).transform(data)
```
```scala
val document_assembler = new DocumentAssembler()
    .setInputCol("text")
    .setOutputCol("document")

val ner_model = MedicalFlashBertForTokenClassifier.pretrained("flashbert_token_classifier_ner_deid_subentity_multilang_v1", "xx", "clinical/models")
    .setInputCols(Array("document"))
    .setOutputCol("ner_chunk")

val pipeline = new Pipeline().setStages(Array(
    document_assembler,
    ner_model
))

val text = """English
Dr. Ines Falk saw Tom Berg, a 61-year-old baker, on 2031-04-09 at Lakeside Hospital in Denver, Colorado 80203. The patient reported persistent chest pain and shortness of breath. He was born on 1970-02-14 and lives at 125 Oak Street, Denver.
MRN: 5583021. SSN: 123-45-6789. Phone: (415) 555-0137, e-mail: t.berg@example.org, web: www.example.org, IP: 192.0.2.44.
His wife, Anna Berg, accompanied him to the appointment.

French
Le 14 septembre 2026, le Dr Sophie Laurent a reçu M. Jean Dupont, âgé de 58 ans, au service de cardiologie de l'hôpital Saint-Louis à Paris. Le patient, né le 23 avril 1968 à Lyon, travaille comme comptable chez Martin Services. Il présente une hypertension artérielle et des douleurs thoraciques intermittentes.
Adresse : 24 rue des Lilas, 75019 Paris. Numéro de sécurité sociale (NIR) : 1 68 04 69 123 456 00. Numéro de dossier médical : FR-458721. Téléphone : 06 12 34 56 78. Courriel : jean.dupont@example.org
Son épouse, Claire Dupont, est désignée comme personne à contacter en cas d'urgence. Adresse IP : 192.0.2.45.

Italian
Il 18 ottobre 2026, la dott.ssa Elena Rossi ha visitato il sig. Marco Bianchi, di 54 anni, presso il reparto di neurologia dell'Ospedale Niguarda di Milano. Il paziente, nato il 7 giugno 1972 a Torino, lavora come ingegnere presso Alfa Tecnologie S.r.l. Riferisce cefalea persistente e vertigini.
Indirizzo di residenza: Via Roma 42, 20121 Milano. Codice fiscale: BNCMRC72H07L219X. Numero di cartella clinica: IT-784521. Tessera sanitaria: 80380000000000000000. Telefono: +39 320 123 4567. E-mail: marco.bianchi@example.org.
La moglie, Giulia Verdi, ha accompagnato il paziente. Targa del veicolo: AB123CD. Indirizzo IP: 192.0.2.46.

German
Am 12. November 2026 wurde Herr Thomas Müller, 62 Jahre alt, von Dr. Anna Schneider in der kardiologischen Abteilung der Charité in Berlin untersucht. Der Patient wurde am 15. Februar 1964 in Hamburg geboren und arbeitet als Elektriker bei Weber Elektrotechnik GmbH. Er leidet unter Diabetes mellitus Typ 2 und arterieller Hypertonie.
Wohnanschrift: Gartenstraße 18, 10115 Berlin. Patientennummer: DE-582014. Krankenversichertennummer: A123456789. Steuer-ID: 12345678901. Telefonnummer: +49 151 23456789. E-Mail: thomas.mueller@example.org.
Seine Ehefrau, Sabine Müller, wurde als Notfallkontakt eingetragen. Kfz-Kennzeichen: B-AB 1234. IP-Adresse: 192.0.2.47.

Spanish
El 21 de octubre de 2026, la Dra. Laura García atendió a don Carlos Martínez López, de 59 años, en el servicio de medicina interna del Hospital Universitario La Paz, en Madrid. El paciente nació el 10 de mayo de 1967 en Valencia y trabaja como conductor en Transportes García S.L. Presenta antecedentes de asma y dificultad respiratoria.
Domicilio: Calle Mayor 35, 28013 Madrid. DNI: 12345678X. Número de la Seguridad Social: 28/1234567890. Número de historia clínica: ES-784512. Teléfono: +34 612 345 678. Correo electrónico: carlos.martinez@example.org.
Su esposa, Ana Fernández Ruiz, figura como contacto de emergencia. Matrícula del vehículo: 1234 BCD. Dirección IP: 192.0.2.48.

Dutch:
Op 5 november 2026 zagen wij de heer Peter De Vries, geboren op 12 maart 1965, op de afdeling cardiologie van het Meander Medisch Centrum in Amersfoort. Hij is geboren in Turkije en werkt als vrachtwagenchauffeur bij Bakker Transport. Hij kwam met pijn op de borst. Het ECG en het bloedonderzoek waren normaal.
Adres: Kerkstraat 24, 3811 AB Amersfoort. BSN: 123456789. Patiëntnummer: 7845021. E-mailadres: p.devries@example.org.
Zijn partner, Maria Jansen, is bereikbaar op 06 3456 7890. Hij kwam met de auto, kenteken AB-123-C, en stond geparkeerd op 52.1561, 5.3878.


Turkish
15 Kasım 2026 tarihinde Dr. Ayşe Yılmaz, 57 yaşındaki Mehmet Kaya'yı Ankara Şehir Hastanesi Kardiyoloji Bölümünde muayene etti. Hasta, 8 Mart 1969 tarihinde İzmir'de doğmuştur ve Yıldız Lojistik şirketinde kamyon şoförü olarak çalışmaktadır. Göğüs ağrısı, nefes darlığı ve çarpıntı şikâyetleri bulunmaktadır.
Adres: Atatürk Mahallesi, Cumhuriyet Caddesi No: 24, Çankaya, Ankara 06420. T.C. Kimlik No: 12345678901. Hasta protokol numarası: TR-458721. Telefon: +90 532 123 45 67. E-posta: mehmet.kaya@example.org.
Hastanın eşi Fatma Kaya, acil durumda aranacak kişi olarak kaydedilmiştir. Araç plakası: 06 ABC 123. IP adresi: 192.0.2.49


Portuguese
No dia 9 de setembro de 2026, a Dra. Sofia Almeida observou o Sr. João Ferreira, de 63 anos, no serviço de cardiologia do Hospital de Santa Maria, em Lisboa. O utente nasceu a 17 de janeiro de 1963, no Porto, e trabalha como motorista na empresa Silva Transportes. Apresenta antecedentes de insuficiência cardíaca e hipertensão arterial.
Morada: Rua das Flores, n.º 28, 1200-195 Lisboa. NIF: 123456789. Número de utente do SNS: 987654321. Número de processo clínico: PT-458721. Telefone: +351 912 345 678. Correio eletrónico: joao.ferreira@example.org.
A esposa, Maria Costa, foi indicada como contacto de emergência. Matrícula: AA-12-BC. Endereço IP: 192.0.2.50."""

val data = Seq(text).toDF("text")

val result = pipeline.fit(data).transform(data)
```
</div>

## Results

```bash
| chunk                         | begin | end  | ner_label     |
|-------------------------------|-------|------|---------------|
| Ines Falk                     | 12    | 20   | DOCTOR        |
| Tom Berg                      | 26    | 33   | PATIENT       |
| 61-year-old                   | 38    | 48   | AGE           |
| baker                         | 50    | 54   | PROFESSION    |
| 2031-04-09                    | 60    | 69   | DATE          |
| Lakeside Hospital             | 74    | 90   | HOSPITAL      |
| Denver                        | 95    | 100  | CITY          |
| Colorado                      | 103   | 110  | STATE         |
| 80203                         | 112   | 116  | ZIP           |
| 1970-02-14                    | 202   | 211  | DATE          |
| 125 Oak Street                | 226   | 239  | STREET        |
| Denver                        | 242   | 247  | CITY          |
| 5583021                       | 255   | 261  | MEDICALRECORD |
| 123-45-6789                   | 269   | 279  | MEDICALRECORD |
| (415) 555-0137                | 289   | 302  | PHONE         |
| t.berg@example.org            | 313   | 330  | EMAIL         |
| www.example.org               | 338   | 352  | URL           |
| 192.0.2.44                    | 359   | 368  | IP            |
| Anna Berg                     | 381   | 389  | PATIENT       |
| Le                            | 436   | 437  | DATE          |
| 14 septembre 2026             | 439   | 455  | DATE          |
| Dr Sophie Laurent             | 461   | 477  | DOCTOR        |
| Jean Dupont                   | 489   | 499  | PATIENT       |
| 58                            | 509   | 510  | AGE           |
| ans                           | 512   | 514  | DATE          |
| Saint-Louis                   | 556   | 566  | HOSPITAL      |
| Paris                         | 570   | 574  | LOCATION      |
| le                            | 592   | 593  | DATE          |
| 23 avril 1968                 | 595   | 607  | DATE          |
| Lyon                          | 611   | 614  | CITY          |
| comptable                     | 633   | 641  | PROFESSION    |
| Martin Services               | 648   | 662  | ORGANIZATION  |
| 24 rue des Lilas              | 759   | 774  | STREET        |
| 75019                         | 777   | 781  | ZIP           |
| Paris                         | 783   | 787  | CITY          |
| 1 68 04 69 123                | 825   | 838  | PHONE         |
| 456                           | 840   | 842  | ACCOUNT       |
| 00                            | 844   | 845  | PHONE         |
| FR-458721                     | 876   | 884  | MEDICALRECORD |
| 06 12 34 56 78                | 899   | 912  | PHONE         |
| jean.dupont@example.org       | 926   | 948  | EMAIL         |
| Claire Dupont                 | 962   | 974  | PATIENT       |
| 192.0.2.45                    | 1048  | 1057 | IP            |
| Il                            | 1069  | 1070 | DATE          |
| 18 ottobre 2026               | 1072  | 1086 | DATE          |
| Elena Rossi                   | 1101  | 1111 | DOCTOR        |
| Marco Bianchi                 | 1133  | 1145 | PATIENT       |
| 54 anni                       | 1151  | 1157 | AGE           |
| Niguarda                      | 1206  | 1213 | HOSPITAL      |
| Milano                        | 1218  | 1223 | HOSPITAL      |
| 7 giugno 1972                 | 1247  | 1259 | DATE          |
| Torino                        | 1263  | 1268 | CITY          |
| ingegnere                     | 1283  | 1291 | PROFESSION    |
| Alfa Tecnologie S.r.l         | 1300  | 1320 | ORGANIZATION  |
| Via Roma 42                   | 1390  | 1400 | STREET        |
| 20121                         | 1403  | 1407 | ZIP           |
| Milano                        | 1409  | 1414 | CITY          |
| BNCMRC72H07L219X              | 1433  | 1448 | MEDICALRECORD |
| IT-784521                     | 1479  | 1487 | MEDICALRECORD |
| 80380000000000000000          | 1509  | 1528 | IDNUM         |
| +39 320 123 4567              | 1541  | 1556 | PHONE         |
| marco.bianchi@example.org     | 1567  | 1591 | EMAIL         |
| Giulia Verdi                  | 1605  | 1616 | PATIENT       |
| AB123CD                       | 1667  | 1673 | PLATE         |
| 192.0.2.46                    | 1690  | 1699 | IP            |
| 12. November 2026             | 1713  | 1729 | DATE          |
| Thomas Müller                 | 1742  | 1754 | PATIENT       |
| 62 Jahre                      | 1757  | 1764 | AGE           |
| Dr. Anna Schneider            | 1775  | 1792 | DOCTOR        |
| Charité                       | 1831  | 1837 | HOSPITAL      |
| Berlin                        | 1842  | 1847 | HOSPITAL      |
| 15. Februar 1964              | 1882  | 1897 | DATE          |
| Hamburg                       | 1902  | 1908 | LOCATION      |
| Elektriker                    | 1935  | 1944 | PROFESSION    |
| Weber Elektrotechnik GmbH     | 1950  | 1974 | ORGANIZATION  |
| Gartenstraße 18               | 2060  | 2074 | STREET        |
| 10115                         | 2077  | 2081 | ZIP           |
| Berlin                        | 2083  | 2088 | CITY          |
| DE-582014                     | 2108  | 2116 | MEDICALRECORD |
| A123456789                    | 2146  | 2155 | MEDICALRECORD |
| 12345678901                   | 2169  | 2179 | IDNUM         |
| +49 151 23456789              | 2197  | 2212 | PHONE         |
| thomas.mueller@example.org    | 2223  | 2248 | EMAIL         |
| Sabine Müller                 | 2266  | 2278 | PATIENT       |
| B-AB                          | 2336  | 2339 | PLATE         |
| 1234                          | 2341  | 2344 | ACCOUNT       |
| 192.0.2.47                    | 2359  | 2368 | IP            |
| 21 de octubre de 2026         | 2383  | 2403 | DATE          |
| . Laura García                | 2412  | 2425 | DOCTOR        |
| Carlos Martínez López         | 2441  | 2461 | PATIENT       |
| 59 años                       | 2467  | 2473 | AGE           |
| Hospital Universitario La Paz | 2515  | 2543 | HOSPITAL      |
| Madrid                        | 2549  | 2554 | LOCATION      |
| 10 de mayo de 1967            | 2578  | 2595 | DATE          |
| Valencia                      | 2600  | 2607 | LOCATION      |
| conductor                     | 2624  | 2632 | PROFESSION    |
| Transportes García S.L        | 2637  | 2658 | ORGANIZATION  |
| Calle Mayor 35                | 2729  | 2742 | STREET        |
| 28013                         | 2745  | 2749 | ZIP           |
| Madrid                        | 2751  | 2756 | CITY          |
| 12345678X                     | 2764  | 2772 | SSN           |
| 28/1234567890                 | 2806  | 2818 | IDNUM         |
| ES-784512                     | 2849  | 2857 | IDNUM         |
| +34 612 345 678               | 2870  | 2884 | PHONE         |
| carlos.martinez@example.org   | 2907  | 2933 | EMAIL         |
| Ana Fernández Ruiz            | 2947  | 2964 | PATIENT       |
| 1234 BCD                      | 3027  | 3034 | ZIP           |
| 192.0.2.48                    | 3051  | 3060 | IP            |
| 5 november 2026               | 3074  | 3088 | DATE          |
| Peter De Vries                | 3108  | 3121 | PATIENT       |
| 12 maart 1965                 | 3135  | 3147 | DATE          |
| Meander Medisch Centrum       | 3185  | 3207 | HOSPITAL      |
| Amersfoort                    | 3212  | 3221 | LOCATION      |
| vrachtwagenchauffeur          | 3263  | 3282 | PROFESSION    |
| Bakker Transport              | 3288  | 3303 | ORGANIZATION  |
| Kerkstraat 24                 | 3389  | 3401 | STREET        |
| 3811 AB                       | 3404  | 3410 | ZIP           |
| Amersfoort                    | 3412  | 3421 | CITY          |
| 123456789                     | 3429  | 3437 | SSN           |
| 7845021                       | 3455  | 3461 | MEDICALRECORD |
| p.devries@example.org         | 3477  | 3497 | EMAIL         |
| Maria Jansen                  | 3514  | 3525 | PATIENT       |
| 06 3456 7890                  | 3545  | 3556 | PHONE         |
| AB-123-C                      | 3590  | 3597 | PLATE         |
| 52.1561, 5.3878               | 3623  | 3637 | LOCATION      |
| 15 Kasım 2026                 | 3650  | 3662 | DATE          |
| . Ayşe Yılmaz                 | 3676  | 3688 | DOCTOR        |
| 57 yaşındaki                  | 3691  | 3702 | AGE           |
| Mehmet Kaya'yı                | 3704  | 3717 | PATIENT       |
| Ankara Şehir Hastanesi        | 3719  | 3740 | HOSPITAL      |
| 8 Mart 1969                   | 3785  | 3795 | DATE          |
| Yıldız Lojistik               | 3829  | 3843 | ORGANIZATION  |
| kamyon şoförü                 | 3856  | 3868 | PROFESSION    |
| Atatürk Mahallesi             | 3966  | 3982 | STREET        |
| Cumhuriyet Caddesi            | 3985  | 4002 | STREET        |
| 24                            | 4008  | 4009 | STREET        |
| Çankaya                       | 4012  | 4018 | CITY          |
| Ankara                        | 4021  | 4026 | CITY          |
| 06420                         | 4028  | 4032 | ZIP           |
| 12345678901                   | 4051  | 4061 | IDNUM         |
| TR-458721                     | 4089  | 4097 | IDNUM         |
| +90 532 123 45 67             | 4109  | 4125 | PHONE         |
| mehmet.kaya@example.org       | 4137  | 4159 | EMAIL         |
| Fatma Kaya                    | 4175  | 4184 | PATIENT       |
| 06 ABC 123                    | 4251  | 4260 | STREET        |
| 192.0.2.49                    | 4274  | 4283 | IP            |
| 9 de setembro de 2026         | 4305  | 4325 | DATE          |
| . Sofia Almeida               | 4333  | 4347 | DOCTOR        |
| João Ferreira                 | 4364  | 4376 | PATIENT       |
| 63 anos                       | 4382  | 4388 | AGE           |
| Hospital de Santa Maria       | 4420  | 4442 | HOSPITAL      |
| Lisboa                        | 4448  | 4453 | LOCATION      |
| 17 de janeiro de 1963         | 4474  | 4494 | DATE          |
| Porto                         | 4500  | 4504 | CITY          |
| motorista                     | 4523  | 4531 | PROFESSION    |
| Silva Transportes             | 4544  | 4560 | ORGANIZATION  |
| Rua das Flores                | 4644  | 4657 | STREET        |
| 1200-195                      | 4668  | 4675 | ZIP           |
| Lisboa                        | 4677  | 4682 | CITY          |
| 123456789                     | 4690  | 4698 | MEDICALRECORD |
| 987654321                     | 4726  | 4734 | MEDICALRECORD |
| PT-458721                     | 4765  | 4773 | IDNUM         |
| +351 912 345 678              | 4786  | 4801 | PHONE         |
| joao.ferreira@example.org     | 4824  | 4848 | EMAIL         |
| Maria Costa                   | 4861  | 4871 | PATIENT       |
| AA-12-BC                      | 4927  | 4934 | PLATE         |
| 192.0.2.50                    | 4950  | 4959 | IP            |
```

{:.model-param}
## Model Information

{:.table-model}
|---|---|
|Model Name:|flashbert_token_classifier_ner_deid_subentity_multilang_v1|
|Compatibility:|Healthcare NLP 7.0.3+|
|License:|Licensed|
|Edition:|Official|
|Input Labels:|[document]|
|Output Labels:|[ner_flashbert_deid_subentity_multilang_v1_chunk]|
|Language:|xx|
|Size:|1.2 GB|