# Kirsten som mor til Pia - HL7 FHIR Implementation Guide: DK Core v3.8.0

## Example RelatedPerson: Kirsten som mor til Pia

Profile: [Danish Core Related Person Profile](StructureDefinition-dk-core-related-person.md)

Kirsten Test Berggren (official) - mother (urn:oid:1.2.208.176.1.2#DkCentralPersonRegistryCpr#2911829996)

-------

| | | | |
| :--- | :--- | :--- | :--- |
| Gender: | Female | Date of Birth: | 1982-11-29 |
| Patient: | [Pia Test Berggren (official) Female, DoB: 2005-05-05 ( urn:oid:1.2.208.176.1.2#DkCentralPersonRegistryCpr#0505059996)](Patient-PiaBerggren.md) | | |
| Relationship: | mother | | |



## Resource Content

```json
{
  "resourceType" : "RelatedPerson",
  "id" : "KirstenRelatedToPia",
  "meta" : {
    "profile" : ["http://hl7.dk/fhir/core/StructureDefinition/dk-core-related-person"]
  },
  "identifier" : [{
    "system" : "urn:oid:1.2.208.176.1.2",
    "value" : "2911829996"
  }],
  "patient" : {
    "reference" : "Patient/PiaBerggren"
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
    "given" : ["Kirsten", "Test"]
  }],
  "gender" : "female",
  "birthDate" : "1982-11-29"
}

```
