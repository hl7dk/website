# John fraktur - HL7 FHIR Implementation Guide: DK Core v3.8.0

## Example Condition: John fraktur



## Resource Content

```json
{
  "resourceType" : "Condition",
  "id" : "JohnFracture",
  "meta" : {
    "profile" : ["http://hl7.dk/fhir/core/StructureDefinition/dk-core-condition"]
  },
  "language" : "da",
  "clinicalStatus" : {
    "coding" : [{
      "system" : "http://terminology.hl7.org/CodeSystem/condition-clinical",
      "code" : "active"
    }]
  },
  "verificationStatus" : {
    "coding" : [{
      "system" : "http://terminology.hl7.org/CodeSystem/condition-ver-status",
      "code" : "confirmed"
    }]
  },
  "category" : [{
    "coding" : [{
      "system" : "http://terminology.hl7.org/CodeSystem/condition-category",
      "code" : "encounter-diagnosis"
    }]
  }],
  "code" : {
    "coding" : [{
      "system" : "http://hl7.org/fhir/sid/icd-10",
      "code" : "S72.1",
      "display" : "Pertrochanteric fracture"
    },
    {
      "system" : "urn:oid:1.2.208.176.2.4.12",
      "code" : "DS721",
      "display" : "Pertrokantær femurfraktur"
    },
    {
      "system" : "urn:oid:1.2.208.176.2.4",
      "code" : "TUL1",
      "display" : "højresidig"
    }],
    "text" : "Pertrokantær femurfraktur, højresidig"
  },
  "subject" : {
    "reference" : "Patient/john"
  },
  "onsetDateTime" : "2022-04-26",
  "recordedDate" : "2022-04-27",
  "recorder" : {
    "reference" : "Practitioner/AbrahamLaege"
  },
  "asserter" : {
    "reference" : "Practitioner/AbrahamLaege"
  }
}

```
