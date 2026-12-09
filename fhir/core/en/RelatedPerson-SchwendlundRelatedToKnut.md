# Schwendlund som far til Knut - HL7 FHIR Implementation Guide: DK Core v3.8.0

## Example RelatedPerson: Schwendlund som far til Knut

Profile: [Danish Core Related Person Profile](StructureDefinition-dk-core-related-person.md)

Schwendlund Test Mosebryggersen (official) - father (urn:oid:1.2.208.176.1.2#DkCentralPersonRegistryCpr#0108589995)

-------

| | | | |
| :--- | :--- | :--- | :--- |
| Gender: | Male | Date of Birth: | 1958-08-01 |
| Patient: | [Knut Odvar Test Mosebryggersen (official) Male, DoB: 1982-02-15 ( urn:oid:1.2.208.176.1.2#DkCentralPersonRegistryCpr#1502829995)](Patient-KnutOdvar.md) | | |
| Relationship: | father | | |



## Resource Content

```json
{
  "resourceType" : "RelatedPerson",
  "id" : "SchwendlundRelatedToKnut",
  "meta" : {
    "profile" : ["http://hl7.dk/fhir/core/StructureDefinition/dk-core-related-person"]
  },
  "identifier" : [{
    "system" : "urn:oid:1.2.208.176.1.2",
    "value" : "0108589995"
  }],
  "patient" : {
    "reference" : "Patient/KnutOdvar"
  },
  "relationship" : [{
    "coding" : [{
      "system" : "http://terminology.hl7.org/CodeSystem/v3-RoleCode",
      "code" : "FTH"
    }]
  }],
  "name" : [{
    "use" : "official",
    "family" : "Mosebryggersen",
    "given" : ["Schwendlund", "Test"]
  }],
  "gender" : "male",
  "birthDate" : "1958-08-01"
}

```
