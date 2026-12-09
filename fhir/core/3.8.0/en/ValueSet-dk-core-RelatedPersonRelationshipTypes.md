# DK Related Person Relationship Types - HL7 FHIR Implementation Guide: DK Core v3.8.0

## ValueSet: DK Related Person Relationship Types 

 **References** 

* Included into [DK Extended Patient Contact Relationship](ValueSet-extended-patient-contactrelationship.md)
* [Danish Core Related Person Profile](StructureDefinition-dk-core-related-person.md)

### Logical Definition (CLD)

 

### Expansion

-------

 [Description of the above table(s)](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#terminology). 



## Resource Content

```json
{
  "resourceType" : "ValueSet",
  "id" : "dk-core-RelatedPersonRelationshipTypes",
  "extension" : [{
    "url" : "http://hl7.org/fhir/StructureDefinition/valueset-supplement",
    "valueCanonical" : "http://hl7.dk/fhir/core/CodeSystem/role-code-dk-supplement"
  }],
  "url" : "http://hl7.dk/fhir/core/ValueSet/dk-core-RelatedPersonRelationshipTypes",
  "version" : "3.8.0",
  "name" : "RelatedPersonRelationshipTypes",
  "title" : "DK Related Person Relationship Types",
  "status" : "active",
  "experimental" : false,
  "date" : "2026-12-09T19:38:05+01:00",
  "publisher" : "HL7 Denmark",
  "contact" : [{
    "name" : "HL7 Denmark",
    "telecom" : [{
      "system" : "url",
      "value" : "http://www.hl7.dk"
    },
    {
      "system" : "email",
      "value" : "dk-affiliate@hl7.dk"
    }]
  }],
  "description" : "DK Related Person Relationship Types",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "DK",
      "display" : "Denmark"
    }]
  }],
  "compose" : {
    "include" : [{
      "system" : "http://terminology.hl7.org/CodeSystem/v3-RoleCode",
      "version" : "4.0.0",
      "concept" : [{
        "code" : "FAMMEMB"
      },
      {
        "code" : "CHILD"
      },
      {
        "code" : "DAUC"
      },
      {
        "code" : "SONC"
      },
      {
        "code" : "GRNDCHILD"
      },
      {
        "code" : "GRPRN"
      },
      {
        "code" : "CHLDINLAW"
      },
      {
        "code" : "PRN"
      },
      {
        "code" : "FTH"
      },
      {
        "code" : "MTH"
      },
      {
        "code" : "SIB"
      },
      {
        "code" : "DOMPART"
      },
      {
        "code" : "SPS"
      },
      {
        "code" : "FRND"
      },
      {
        "code" : "NBOR"
      },
      {
        "code" : "ROOM"
      },
      {
        "code" : "GUARD"
      },
      {
        "code" : "NOK"
      },
      {
        "code" : "POWATT"
      },
      {
        "code" : "ECON"
      }]
    },
    {
      "system" : "http://hl7.dk/fhir/core/CodeSystem/dk-relatedperson-relationshipcodes"
    }]
  }
}

```
