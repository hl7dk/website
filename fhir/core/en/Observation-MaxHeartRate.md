# Max's heart rate - HL7 FHIR Implementation Guide: DK Core v3.8.0

## Example Observation: Max's heart rate



## Resource Content

```json
{
  "resourceType" : "Observation",
  "id" : "MaxHeartRate",
  "meta" : {
    "profile" : ["http://hl7.dk/fhir/core/StructureDefinition/dk-core-basic-observation"]
  },
  "language" : "da",
  "status" : "final",
  "category" : [{
    "coding" : [{
      "system" : "http://terminology.hl7.org/CodeSystem/observation-category",
      "code" : "vital-signs"
    }]
  }],
  "code" : {
    "coding" : [{
      "system" : "http://loinc.org",
      "code" : "8867-4"
    },
    {
      "system" : "urn:oid:1.2.208.176.2.4",
      "code" : "ZZ3140"
    }]
  },
  "subject" : {
    "reference" : "Patient/Max"
  },
  "effectiveDateTime" : "2023-08-08T13:30:00.000Z",
  "performer" : [{
    "reference" : "Practitioner/SidselSygeplejerske"
  }],
  "valueQuantity" : {
    "value" : 68,
    "unit" : "slag/minut",
    "system" : "http://unitsofmeasure.org",
    "code" : "/min"
  },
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
