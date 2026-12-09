# John diabetes - HL7 FHIR Implementation Guide: DK Core v3.8.0

## Example Condition: John diabetes



## Resource Content

```json
{
  "resourceType" : "Condition",
  "id" : "JohnDiabetes",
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
      "code" : "E11",
      "display" : "Type 2 diabetes mellitus"
    },
    {
      "system" : "http://hl7.org/fhir/sid/icpc-2",
      "code" : "T90",
      "display" : "Diabetes type 2"
    }]
  },
  "subject" : {
    "reference" : "Patient/john"
  },
  "onsetDateTime" : "2020-02-20",
  "recordedDate" : "2020-03-15",
  "recorder" : {
    "reference" : "Practitioner/AbrahamLaege"
  },
  "asserter" : {
    "reference" : "Practitioner/AbrahamLaege"
  }
}

```
