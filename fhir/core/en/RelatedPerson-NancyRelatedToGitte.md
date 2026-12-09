# Nancy som bedstemor til Gitte - HL7 FHIR Implementation Guide: DK Core v3.8.0

## Example RelatedPerson: Nancy som bedstemor til Gitte

Profile: [Danish Core Related Person Profile](StructureDefinition-dk-core-related-person.md)

Nancy Ann Test Berggren (official) - grandparent (urn:oid:1.2.208.176.1.2#DkCentralPersonRegistryCpr#2512489996)

-------

| | | | |
| :--- | :--- | :--- | :--- |
| Gender: | Female | Date of Birth: | 1948-12-25 |
| Patient: | [Gitte Nancy Test Berggren (official) Female, DoB: 2010-05-05 ( urn:oid:1.2.208.176.1.2#DkCentralPersonRegistryCpr#0505109990)](Patient-GitteNancy.md) | | |
| Relationship: | grandparent | | |



## Resource Content

```json
{
  "resourceType" : "RelatedPerson",
  "id" : "NancyRelatedToGitte",
  "meta" : {
    "profile" : ["http://hl7.dk/fhir/core/StructureDefinition/dk-core-related-person"]
  },
  "identifier" : [{
    "system" : "urn:oid:1.2.208.176.1.2",
    "value" : "2512489996"
  }],
  "patient" : {
    "reference" : "Patient/GitteNancy"
  },
  "relationship" : [{
    "coding" : [{
      "system" : "http://terminology.hl7.org/CodeSystem/v3-RoleCode",
      "code" : "GRPRN"
    }]
  }],
  "name" : [{
    "use" : "official",
    "family" : "Berggren",
    "given" : ["Nancy", "Ann", "Test"]
  }],
  "gender" : "female",
  "birthDate" : "1948-12-25"
}

```
