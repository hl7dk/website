# Max's level of consciousness - HL7 FHIR Implementation Guide: DK Core v3.8.0

## Example Observation: Max's level of consciousness

Profile: [Danish Core Observation Profile](StructureDefinition-dk-core-observation.md)

**status**: Final

**category**: Vital Signs

**code**: Level of consciousness

**subject**: [Mr. Max Test Berggren(official) Male, DoB: 1972-07-01 ( urn:oid:1.2.208.176.1.2#DkCentralPersonRegistryCpr#0107729995)](Patient-Max.md)

**effective**: 2023-08-08 13:30:00+0000

**performer**: [Sidsel Andersen](Practitioner-SidselSygeplejerske.md)

**value**: Responds to pain

**method**: Reported



## Resource Content

```json
{
  "resourceType" : "Observation",
  "id" : "MaxConsciousness",
  "meta" : {
    "profile" : ["http://hl7.dk/fhir/core/StructureDefinition/dk-core-observation"]
  },
  "status" : "final",
  "category" : [{
    "coding" : [{
      "system" : "http://terminology.hl7.org/CodeSystem/observation-category",
      "code" : "vital-signs"
    }]
  }],
  "code" : {
    "coding" : [{
      "system" : "http://snomed.info/sct",
      "version" : "http://snomed.info/sct/554471000005108",
      "code" : "6942003"
    },
    {
      "system" : "http://loinc.org",
      "code" : "80288-4"
    }]
  },
  "subject" : {
    "reference" : "Patient/Max"
  },
  "effectiveDateTime" : "2023-08-08T13:30:00.000Z",
  "performer" : [{
    "reference" : "Practitioner/SidselSygeplejerske"
  }],
  "valueCodeableConcept" : {
    "coding" : [{
      "system" : "http://snomed.info/sct",
      "version" : "http://snomed.info/sct/554471000005108",
      "code" : "450847001"
    }]
  },
  "method" : {
    "coding" : [{
      "system" : "http://snomed.info/sct",
      "version" : "http://snomed.info/sct/554471000005108",
      "code" : "733985002",
      "display" : "Reported"
    }]
  }
}

```
