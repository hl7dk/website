# Example hospital department - HL7 FHIR Implementation Guide: DK Core v3.8.0

## Example Organization: Example hospital department

Profile: [Danish Core Organization Profile](StructureDefinition-dk-core-organization.md)

Ortopædkirurgisk sengeafdeling (Surgical ward) (urn:oid:1.2.208.176.1.1#12345678901)

-------

| | |
| :--- | :--- |
| Type: | Surgical ward |



## Resource Content

```json
{
  "resourceType" : "Organization",
  "id" : "8510eec9-180b-4e9c-95b6-02fad9f853d3",
  "meta" : {
    "profile" : ["http://hl7.dk/fhir/core/StructureDefinition/dk-core-organization"]
  },
  "identifier" : [{
    "system" : "urn:oid:1.2.208.176.1.1",
    "value" : "12345678901"
  }],
  "type" : [{
    "coding" : [{
      "system" : "http://snomed.info/sct",
      "version" : "http://snomed.info/sct/554471000005108",
      "code" : "551611000005102"
    }]
  }],
  "name" : "Ortopædkirurgisk sengeafdeling"
}

```
