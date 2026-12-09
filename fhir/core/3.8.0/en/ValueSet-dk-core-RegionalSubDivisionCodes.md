# DK Regional Subdivision Codes - HL7 FHIR Implementation Guide: DK Core v3.8.0

## ValueSet: DK Regional Subdivision Codes 

 **References** 

* [Danish Core Regional Sub Division Codes Extension](StructureDefinition-dk-core-RegionalSubDivisionCodes.md)

### Logical Definition (CLD)

 

### Expansion

-------

 [Description of the above table(s)](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#terminology). 



## Resource Content

```json
{
  "resourceType" : "ValueSet",
  "id" : "dk-core-RegionalSubDivisionCodes",
  "url" : "http://hl7.dk/fhir/core/ValueSet/dk-core-RegionalSubDivisionCodes",
  "version" : "3.8.0",
  "name" : "RegionalSubdivisionCodes",
  "title" : "DK Regional Subdivision Codes",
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
  "description" : "Subdivision codes (Regional codes) used in Denmark",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "DK",
      "display" : "Denmark"
    }]
  }],
  "compose" : {
    "include" : [{
      "system" : "urn:iso:std:iso:3166:-2",
      "concept" : [{
        "code" : "DK-84"
      },
      {
        "code" : "DK-82"
      },
      {
        "code" : "DK-81"
      },
      {
        "code" : "DK-85"
      },
      {
        "code" : "DK-83"
      },
      {
        "code" : "DK-86"
      }]
    }]
  }
}

```
