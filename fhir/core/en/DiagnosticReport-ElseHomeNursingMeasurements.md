# Else's TOBS measurements and urin stix - HL7 FHIR Implementation Guide: DK Core v3.8.0

## Example DiagnosticReport: Else's TOBS measurements and urin stix



## Resource Content

```json
{
  "resourceType" : "DiagnosticReport",
  "id" : "ElseHomeNursingMeasurements",
  "meta" : {
    "profile" : ["http://hl7.dk/fhir/core/StructureDefinition/dk-core-diagnostic-report"]
  },
  "language" : "da",
  "status" : "final",
  "category" : [{
    "coding" : [{
      "system" : "http://snomed.info/sct",
      "version" : "http://snomed.info/sct/554471000005108",
      "code" : "658161000005107",
      "display" : "hjemmesygepleje"
    }]
  }],
  "code" : {
    "coding" : [{
      "system" : "http://loinc.org",
      "code" : "11506-3",
      "display" : "Progress note"
    }]
  },
  "subject" : {
    "reference" : "Patient/else"
  },
  "effectiveDateTime" : "2023-09-12T17:45:00.000Z",
  "performer" : [{
    "reference" : "Practitioner/SidselSygeplejerske"
  }],
  "result" : [{
    "reference" : "Observation/ElseConsciousness"
  },
  {
    "reference" : "Observation/ElseBloodPressure"
  },
  {
    "reference" : "Observation/ElseBodyTemperature"
  },
  {
    "reference" : "Observation/ElseHeartRate"
  },
  {
    "reference" : "Observation/ElseRespirationRate"
  },
  {
    "reference" : "Observation/ElsesTOBSscore"
  },
  {
    "reference" : "Observation/ElseUrinStix"
  }],
  "conclusion" : "Elses lidt høje TOBS og leukocytter i urin gør det nødvendigt med lægetilsyn snarest."
}

```
