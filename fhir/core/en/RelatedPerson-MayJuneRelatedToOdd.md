# May June som mor til Odd - HL7 FHIR Implementation Guide: DK Core v3.8.0

## Example RelatedPerson: May June som mor til Odd

Profile: [Danish Core Related Person Profile](StructureDefinition-dk-core-related-person.md)

May June Test Moberg (official) - mother (urn:oid:1.2.208.176.1.2#DkCentralPersonRegistryCpr#0108629996)

-------

| | | | |
| :--- | :--- | :--- | :--- |
| Gender: | Female | Date of Birth: | 1962-08-01 |
| Patient: | [Odd Haugen Test Mosebryggersen (official) Male, DoB: 1979-02-15 ( urn:oid:1.2.208.176.1.2#DkCentralPersonRegistryCpr#1502799995)](Patient-OddHaugen.md) | | |
| Relationship: | mother | | |



## Resource Content

```json
{
  "resourceType" : "RelatedPerson",
  "id" : "MayJuneRelatedToOdd",
  "meta" : {
    "profile" : ["http://hl7.dk/fhir/core/StructureDefinition/dk-core-related-person"]
  },
  "identifier" : [{
    "system" : "urn:oid:1.2.208.176.1.2",
    "value" : "0108629996"
  }],
  "patient" : {
    "reference" : "Patient/OddHaugen"
  },
  "relationship" : [{
    "coding" : [{
      "system" : "http://terminology.hl7.org/CodeSystem/v3-RoleCode",
      "code" : "MTH"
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
