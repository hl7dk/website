# Nancy som mor til Brita - HL7 FHIR Implementation Guide: DK Core v3.8.0

## Example RelatedPerson: Nancy som mor til Brita

Profile: [Danish Core Related Person Profile](StructureDefinition-dk-core-related-person.md)

Nancy Ann Test Berggren (official) - mother (urn:oid:1.2.208.176.1.2#DkCentralPersonRegistryCpr#2512489996)

-------

| | | | |
| :--- | :--- | :--- | :--- |
| Gender: | Female | Date of Birth: | 1948-12-25 |
| Patient: | [Brita Test Berggren (official) Female, DoB: 1981-09-15 ( urn:oid:1.2.208.176.1.2#DkCentralPersonRegistryCpr#1509819996)](Patient-BritaBerggren.md) | | |
| Relationship: | mother | | |



## Resource Content

```json
{
  "resourceType" : "RelatedPerson",
  "id" : "NancyRelatedToBrita",
  "meta" : {
    "profile" : ["http://hl7.dk/fhir/core/StructureDefinition/dk-core-related-person"]
  },
  "identifier" : [{
    "system" : "urn:oid:1.2.208.176.1.2",
    "value" : "2512489996"
  }],
  "patient" : {
    "reference" : "Patient/BritaBerggren"
  },
  "relationship" : [{
    "coding" : [{
      "system" : "http://terminology.hl7.org/CodeSystem/v3-RoleCode",
      "code" : "MTH"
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
