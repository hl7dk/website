# Lonni som mor til EK - HL7 FHIR Implementation Guide: DK Core v3.8.0

## Example RelatedPerson: Lonni som mor til EK

Profile: [Danish Core Related Person Profile](StructureDefinition-dk-core-related-person.md)

Lonni Test Lauridsen (official) - mother (urn:oid:1.2.208.176.1.2#DkCentralPersonRegistryCpr#0201609996)

-------

| | | | |
| :--- | :--- | :--- | :--- |
| Gender: | Female | Date of Birth: | 1960-01-02 |
| Patient: | [EK Test Lauridsen (official) Male, DoB: 1991-01-02 ( urn:oid:1.2.208.176.1.2#DkCentralPersonRegistryCpr#0201919995)](Patient-EK.md) | | |
| Relationship: | mother | | |



## Resource Content

```json
{
  "resourceType" : "RelatedPerson",
  "id" : "LonniRelatedToEK",
  "meta" : {
    "profile" : ["http://hl7.dk/fhir/core/StructureDefinition/dk-core-related-person"]
  },
  "identifier" : [{
    "system" : "urn:oid:1.2.208.176.1.2",
    "value" : "0201609996"
  }],
  "patient" : {
    "reference" : "Patient/EK"
  },
  "relationship" : [{
    "coding" : [{
      "system" : "http://terminology.hl7.org/CodeSystem/v3-RoleCode",
      "code" : "MTH"
    }]
  }],
  "name" : [{
    "use" : "official",
    "family" : "Lauridsen",
    "given" : ["Lonni", "Test"]
  }],
  "gender" : "female",
  "birthDate" : "1960-01-02"
}

```
