# Else salmonella-artritis (dansk ICD-10-udvidelse) - HL7 FHIR Implementation Guide: DK Core v3.8.0

## Example Condition: Else salmonella-artritis (dansk ICD-10-udvidelse)



## Resource Content

```json
{
  "resourceType" : "Condition",
  "id" : "ElseSalmonellaArthritis",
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
      "code" : "A02.2",
      "display" : "Localized salmonella infections"
    },
    {
      "system" : "http://hl7.dk/fhir/core/CodeSystem/icd10-danish-extensions",
      "code" : "A02.2A",
      "display" : "Salmonella arthritis"
    }],
    "text" : "Salmonella-artritis"
  },
  "subject" : {
    "reference" : "Patient/else"
  },
  "recordedDate" : "2024-03-10"
}

```
