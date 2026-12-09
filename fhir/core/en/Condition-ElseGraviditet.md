# Else Graviditet - HL7 FHIR Implementation Guide: DK Core v3.8.0

## Example Condition: Else Graviditet



## Resource Content

```json
{
  "resourceType" : "Condition",
  "id" : "ElseGraviditet",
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
      "code" : "Z34.0",
      "display" : "Supervision of normal first pregnancy"
    }]
  },
  "subject" : {
    "reference" : "Patient/else"
  },
  "recordedDate" : "2021-07-03"
}

```
