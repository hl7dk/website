# DK Profession Group - HL7 FHIR Implementation Guide: DK Core v3.8.0

## ValueSet: DK Profession Group 

 **References** 

* [Danish Core Practitioner Profile](StructureDefinition-dk-core-practitioner.md)

### Logical Definition (CLD)

 

### Expansion

-------

 [Description of the above table(s)](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#terminology). 



## Resource Content

```json
{
  "resourceType" : "ValueSet",
  "id" : "DkCoreProfessionGroupValueSet",
  "url" : "http://hl7.dk/fhir/core/ValueSet/DkCoreProfessionGroupValueSet",
  "version" : "3.8.0",
  "name" : "DkCoreProfessionGroupValueSet",
  "title" : "DK Profession Group",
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
  "description" : "DK Profession Group codes",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "DK",
      "display" : "Denmark"
    }]
  }],
  "compose" : {
    "include" : [{
      "system" : "http://hl7.dk/fhir/core/CodeSystem/DkCoreProfessionGroupCodes"
    }]
  }
}

```
