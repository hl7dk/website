# ElsePainVRS - HL7 FHIR Implementation Guide: DK Core v3.8.0

## Example Observation: ElsePainVRS



## Resource Content

```json
{
  "resourceType" : "Observation",
  "id" : "ElsePainVRS",
  "meta" : {
    "profile" : ["http://hl7.dk/fhir/core/StructureDefinition/dk-core-observation"]
  },
  "language" : "da",
  "status" : "final",
  "code" : {
    "coding" : [{
      "system" : "http://snomed.info/sct",
      "version" : "http://snomed.info/sct/554471000005108",
      "code" : "1144798005",
      "display" : "smerteintensitetsscore på verbal smerteskala"
    }]
  },
  "subject" : {
    "reference" : "Patient/else"
  },
  "effectiveDateTime" : "2020-06-01",
  "performer" : [{
    "reference" : "Practitioner/SidselSygeplejerske"
  }],
  "valueCodeableConcept" : {
    "coding" : [{
      "system" : "http://localSystem.dk",
      "code" : "d253770d-ce0b-4320-9806-b8fbe9e5af8a",
      "userSelected" : true
    },
    {
      "system" : "http://snomed.info/sct",
      "version" : "http://snomed.info/sct/554471000005108",
      "code" : "76948002",
      "display" : "Svære smerter"
    }]
  }
}

```
