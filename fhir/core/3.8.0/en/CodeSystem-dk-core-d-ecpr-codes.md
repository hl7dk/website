# DK Decentralised eCPR Systems - HL7 FHIR Implementation Guide: DK Core v3.8.0

## CodeSystem: DK Decentralised eCPR Systems 

This Code system is referenced in the definition of the following value sets:

* [DK D-eCPR OID values](ValueSet-DkCoreDeCPRValueSet.md)

-------

 [Description of the above table(s)](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#terminology). 



## Resource Content

```json
{
  "resourceType" : "CodeSystem",
  "id" : "dk-core-d-ecpr-codes",
  "url" : "http://hl7.dk/fhir/core/CodeSystem/dk-core-d-ecpr-codes",
  "version" : "3.8.0",
  "name" : "DkCoreDeCPRCodes",
  "title" : "DK Decentralised eCPR Systems",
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
  "description" : "DK ",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "DK",
      "display" : "Denmark"
    }]
  }],
  "caseSensitive" : false,
  "content" : "complete",
  "count" : 6,
  "concept" : [{
    "code" : "urn:oid:1.2.208.176.1.6.1.3",
    "display" : "D-eCPR"
  },
  {
    "code" : "urn:oid:1.2.208.176.1.6.1.3.177",
    "display" : "D-eCPR fra Region Sjælland"
  },
  {
    "code" : "urn:oid:1.2.208.176.1.6.1.3.179",
    "display" : "D-eCPR fra Region Nordjylland"
  },
  {
    "code" : "urn:oid:1.2.208.176.1.6.1.3.181",
    "display" : "D-eCPR fra Region Midtjylland"
  },
  {
    "code" : "urn:oid:1.2.208.176.1.6.1.3.183",
    "display" : "D-eCPR fra Region Syddanmark"
  },
  {
    "code" : "urn:oid:1.2.208.176.1.6.1.3.187",
    "display" : "D-eCPR fra Region Hovedstaden"
  }]
}

```
