# May June som værge for Torre - HL7 FHIR Implementation Guide: DK Core v3.8.0

## Example RelatedPerson: May June som værge for Torre

Profile: [Danish Core Related Person Profile](StructureDefinition-dk-core-related-person.md)

May June Test Moberg (official) - guardian (urn:oid:1.2.208.176.1.2#DkCentralPersonRegistryCpr#0108629996)

-------

| | | | |
| :--- | :--- | :--- | :--- |
| Gender: | Female | Date of Birth: | 1962-08-01 |
| Patient: | [Torre Test Mosebryggersen (official) Male, DoB: 1990-04-01 ( urn:oid:1.2.208.176.1.2#DkCentralPersonRegistryCpr#0104909989)](Patient-Torre.md) | | |
| Relationship: | guardian | | |



## Resource Content

```json
{
  "resourceType" : "RelatedPerson",
  "id" : "MayJuneGuardianOfTorre",
  "meta" : {
    "profile" : ["http://hl7.dk/fhir/core/StructureDefinition/dk-core-related-person"]
  },
  "identifier" : [{
    "system" : "urn:oid:1.2.208.176.1.2",
    "value" : "0108629996"
  }],
  "patient" : {
    "reference" : "Patient/Torre"
  },
  "relationship" : [{
    "coding" : [{
      "system" : "http://terminology.hl7.org/CodeSystem/v3-RoleCode",
      "code" : "GUARD"
    }]
  }],
  "name" : [{
    "use" : "official",
    "family" : "Moberg",
    "given" : ["May", "June", "Test"]
  }],
  "gender" : "female",
  "birthDate" : "1962-08-01"
}

```
