# Else's urine dipstick - HL7 FHIR Implementation Guide: DK Core v3.8.0

## Example Observation: Else's urine dipstick



## Resource Content

```json
{
  "resourceType" : "Observation",
  "id" : "ElseUrinStix",
  "meta" : {
    "profile" : ["http://hl7.dk/fhir/core/StructureDefinition/dk-core-observation"]
  },
  "language" : "da",
  "status" : "final",
  "code" : {
    "coding" : [{
      "system" : "http://npu-terminology.org",
      "code" : "NPU03987",
      "display" : "U—Leukocytes; arb.c.(proc.) = ?"
    },
    {
      "system" : "http://snomed.info/sct",
      "version" : "http://snomed.info/sct/554471000005108",
      "code" : "252385000",
      "display" : "måling af leukocytesterase vha. urinstix"
    }]
  },
  "subject" : {
    "reference" : "Patient/else"
  },
  "effectiveDateTime" : "2023-09-12T17:45:00.000Z",
  "performer" : [{
    "reference" : "Practitioner/SidselSygeplejerske"
  }],
  "valueString" : "Påviselige leukocytter",
  "method" : {
    "coding" : [{
      "system" : "http://snomed.info/sct",
      "version" : "http://snomed.info/sct/554471000005108",
      "code" : "272391002",
      "display" : "måling"
    }]
  }
}

```
