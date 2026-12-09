# LaegerneHasserisBymidte - HL7 FHIR Implementation Guide: DK Core v3.8.0

## Example Organization: LaegerneHasserisBymidte

Profile: [Danish Core Organization Profile](StructureDefinition-dk-core-organization.md)

Lægerne Hasseris Bymidte (GP (general practitioner) site) (urn:oid:1.2.208.176.1.1#61741000016007)

-------

| | |
| :--- | :--- |
| Type: | GP (general practitioner) site |
| Other Id: | `urn:oid:1.2.208.176.1.4`/77410 |
| Contact Detail | ph: 98182233 |



## Resource Content

```json
{
  "resourceType" : "Organization",
  "id" : "LaegerneHasserisBymidte",
  "meta" : {
    "profile" : ["http://hl7.dk/fhir/core/StructureDefinition/dk-core-organization"]
  },
  "identifier" : [{
    "system" : "urn:oid:1.2.208.176.1.1",
    "value" : "61741000016007"
  },
  {
    "system" : "urn:oid:1.2.208.176.1.4",
    "value" : "77410"
  }],
  "type" : [{
    "coding" : [{
      "system" : "http://snomed.info/sct",
      "version" : "http://snomed.info/sct/554471000005108",
      "code" : "394761003"
    }]
  }],
  "name" : "Lægerne Hasseris Bymidte",
  "telecom" : [{
    "system" : "phone",
    "value" : "98182233"
  }]
}

```
