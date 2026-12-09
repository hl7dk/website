# DK Core Diagnosis Codes - HL7 FHIR Implementation Guide: DK Core v3.8.0

## ValueSet: DK Core Diagnosis Codes 

 **References** 

* [Danish Core Condition Profile](StructureDefinition-dk-core-condition.md)
* [Danish Core Minimal DocumentReference Profile](StructureDefinition-dk-core-minimaldocumentreference.md)
* [Danish Core Observation Profile](StructureDefinition-dk-core-observation.md)
* [Danish Core Person ServiceRequest Profile](StructureDefinition-dk-core-person-servicerequest.md)

### Logical Definition (CLD)

 

### Expansion

-------

 [Description of the above table(s)](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#terminology). 



## Resource Content

```json
{
  "resourceType" : "ValueSet",
  "id" : "dk-core-diagnosis-codes",
  "extension" : [{
    "url" : "http://hl7.org/fhir/StructureDefinition/valueset-supplement",
    "valueCanonical" : "http://hl7.dk/fhir/core/CodeSystem/icd10-da"
  }],
  "url" : "http://hl7.dk/fhir/core/ValueSet/dk-core-diagnosis-codes",
  "version" : "3.8.0",
  "name" : "DkCoreDiagnosisCodes",
  "title" : "DK Core Diagnosis Codes",
  "status" : "active",
  "experimental" : false,
  "date" : "2026-12-09T19:38:05+01:00",
  "publisher" : "HL7 Denmark",
  "contact" : [{
    "name" : "HL7 Denmark",
    "telecom" : [{
      "system" : "url",
      "value" : "http://www.hl7.dk"
    },
    {
      "system" : "email",
      "value" : "dk-affiliate@hl7.dk"
    }]
  }],
  "description" : "Diagnosis codes usable in Denmark: international ICD-10 together with the Danish SKS-specific deviations and extensions to ICD-10 (codes that are not part of plain ICD-10). Excludes the non-codable ICD-10 grouping concepts (chapters and blocks).",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "DK",
      "display" : "Denmark"
    }]
  }],
  "compose" : {
    "include" : [{
      "system" : "http://hl7.org/fhir/sid/icd-10"
    },
    {
      "system" : "http://hl7.dk/fhir/core/CodeSystem/icd10-danish-extensions"
    }],
    "exclude" : [{
      "system" : "http://hl7.org/fhir/sid/icd-10",
      "filter" : [{
        "property" : "kind",
        "op" : "=",
        "value" : "chapter"
      }]
    },
    {
      "system" : "http://hl7.org/fhir/sid/icd-10",
      "filter" : [{
        "property" : "kind",
        "op" : "=",
        "value" : "block"
      }]
    }]
  }
}

```
