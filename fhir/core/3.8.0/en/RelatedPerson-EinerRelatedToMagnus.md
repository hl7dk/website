# Einer som far til Magnus - HL7 FHIR Implementation Guide: DK Core v3.8.0

## Example RelatedPerson: Einer som far til Magnus

Profile: [Danish Core Related Person Profile](StructureDefinition-dk-core-related-person.md)

Einer Test Lauridsen (official) - father (urn:oid:1.2.208.176.1.2#DkCentralPersonRegistryCpr#0201609995)

-------

| | | | |
| :--- | :--- | :--- | :--- |
| Gender: | Male | Date of Birth: | 1960-01-02 |
| Patient: | [Magnus Test Lauridsen (official) Male, DoB: 1990-04-05 ( urn:oid:1.2.208.176.1.2#DkCentralPersonRegistryCpr#0504909995)](Patient-Magnus.md) | | |
| Relationship: | father | | |



## Resource Content

```json
{
  "resourceType" : "RelatedPerson",
  "id" : "EinerRelatedToMagnus",
  "meta" : {
    "profile" : ["http://hl7.dk/fhir/core/StructureDefinition/dk-core-related-person"]
  },
  "identifier" : [{
    "system" : "urn:oid:1.2.208.176.1.2",
    "value" : "0201609995"
  }],
  "patient" : {
    "reference" : "Patient/Magnus"
  },
  "relationship" : [{
    "coding" : [{
      "system" : "http://terminology.hl7.org/CodeSystem/v3-RoleCode",
      "code" : "FTH"
    }]
  }],
  "name" : [{
    "use" : "official",
    "family" : "Lauridsen",
    "given" : ["Einer", "Test"]
  }],
  "gender" : "male",
  "birthDate" : "1960-01-02"
}

```
