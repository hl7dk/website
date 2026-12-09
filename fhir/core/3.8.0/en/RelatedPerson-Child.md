# Example of child as related person - HL7 FHIR Implementation Guide: DK Core v3.8.0

## Example RelatedPerson: Example of child as related person

Profile: [Danish Core Related Person Profile](StructureDefinition-dk-core-related-person.md)

Odd Haugen Test Mosebryggersen (official) - child (urn:oid:1.2.208.176.1.2#DkCentralPersonRegistryCpr#1502799995)

-------

| | | | |
| :--- | :--- | :--- | :--- |
| Gender: | Male | Date of Birth: | 1979-02-15 |
| Patient: | [Schwendlund Test Mosebryggersen(official) Male, DoB: 1958-08-01 ( urn:oid:1.2.208.176.1.2#DkCentralPersonRegistryCpr#0108589995 (use: official))](Patient-283.md) | | |
| Relationship: | child | | |



## Resource Content

```json
{
  "resourceType" : "RelatedPerson",
  "id" : "Child",
  "meta" : {
    "profile" : ["http://hl7.dk/fhir/core/StructureDefinition/dk-core-related-person"]
  },
  "identifier" : [{
    "system" : "urn:oid:1.2.208.176.1.2",
    "value" : "1502799995"
  }],
  "patient" : {
    "reference" : "Patient/283"
  },
  "relationship" : [{
    "coding" : [{
      "system" : "http://terminology.hl7.org/CodeSystem/v3-RoleCode",
      "code" : "CHILD"
    }]
  }],
  "name" : [{
    "use" : "official",
    "family" : "Mosebryggersen",
    "given" : ["Odd Haugen Test"]
  }],
  "gender" : "male",
  "birthDate" : "1979-02-15"
}

```
