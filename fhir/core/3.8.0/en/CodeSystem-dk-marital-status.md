# DK Marital Statuses - HL7 FHIR Implementation Guide: DK Core v3.8.0

## CodeSystem: DK Marital Statuses 

This Code system is referenced in the definition of the following value sets:

* [DK MaritalStatus](ValueSet-dk-marital-status.md)

-------

 [Description of the above table(s)](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#terminology). 



## Resource Content

```json
{
  "resourceType" : "CodeSystem",
  "id" : "dk-marital-status",
  "url" : "http://hl7.dk/fhir/core/CodeSystem/dk-marital-status",
  "version" : "3.8.0",
  "name" : "DkMaritalStatus",
  "title" : "DK Marital Statuses",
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
  "description" : "DK marital statuses",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "DK",
      "display" : "Denmark"
    }]
  }],
  "caseSensitive" : false,
  "content" : "complete",
  "count" : 2,
  "concept" : [{
    "code" : "P",
    "display" : "Registered partnership",
    "designation" : [{
      "language" : "da",
      "value" : "Registreret partnerskab"
    }]
  },
  {
    "code" : "O",
    "display" : "Dissolved partnership",
    "designation" : [{
      "language" : "da",
      "value" : "Ophævet partnerskab"
    }]
  }]
}

```
