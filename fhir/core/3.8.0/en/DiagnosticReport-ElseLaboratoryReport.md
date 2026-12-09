# Else's Laboratory report using EHDS value sets - HL7 FHIR Implementation Guide: DK Core v3.8.0

## Example DiagnosticReport: Else's Laboratory report using EHDS value sets



## Resource Content

```json
{
  "resourceType" : "DiagnosticReport",
  "id" : "ElseLaboratoryReport",
  "meta" : {
    "profile" : ["http://hl7.dk/fhir/core/StructureDefinition/dk-core-diagnostic-report"]
  },
  "language" : "da",
  "status" : "final",
  "category" : [{
    "coding" : [{
      "system" : "http://snomed.info/sct",
      "version" : "http://snomed.info/sct/554471000005108",
      "code" : "394596001",
      "display" : "klinisk biokemi"
    }]
  },
  {
    "coding" : [{
      "system" : "http://loinc.org",
      "code" : "18719-5",
      "display" : "Chemistry studies (set)"
    }]
  }],
  "code" : {
    "coding" : [{
      "system" : "http://loinc.org",
      "code" : "11502-2",
      "display" : "Laboratory report"
    }]
  },
  "subject" : {
    "reference" : "Patient/else"
  },
  "effectiveDateTime" : "2023-09-15T10:00:00.000Z",
  "performer" : [{
    "reference" : "Organization/KliniskBiokemiHBY"
  }],
  "result" : [{
    "reference" : "Observation/ElseINR"
  },
  {
    "reference" : "Observation/ElseKalium"
  },
  {
    "reference" : "Observation/ElseNatrium"
  }]
}

```
