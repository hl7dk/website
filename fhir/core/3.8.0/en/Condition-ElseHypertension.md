# Else essentiel hypertension (ICD-10) - HL7 FHIR Implementation Guide: DK Core v3.8.0

## Example Condition: Else essentiel hypertension (ICD-10)



## Resource Content

```json
{
  "resourceType" : "Condition",
  "id" : "ElseHypertension",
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
      "code" : "I10",
      "display" : "Essential (primary) hypertension"
    }],
    "text" : "Forhøjet blodtryk"
  },
  "subject" : {
    "reference" : "Patient/else"
  },
  "recordedDate" : "2024-02-14"
}

```
