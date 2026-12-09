# DK D-eCPR OID values - HL7 FHIR Implementation Guide: DK Core v3.8.0

## ValueSet: DK D-eCPR OID values 

 **References** 

* [Decentralised eCPR, called D-eCPR](StructureDefinition-dk-core-d-ecpr-identifier.md)

### Logical Definition (CLD)

 

### Expansion

-------

 [Description of the above table(s)](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#terminology). 



## Resource Content

```json
{
  "resourceType" : "ValueSet",
  "id" : "DkCoreDeCPRValueSet",
  "url" : "http://hl7.dk/fhir/core/ValueSet/DkCoreDeCPRValueSet",
  "version" : "3.8.0",
  "name" : "DkCoreDeCPRValueSet",
  "title" : "DK D-eCPR OID values",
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
  "description" : "DK D-eCPR OID values",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "DK",
      "display" : "Denmark"
    }]
  }],
  "compose" : {
    "include" : [{
      "system" : "http://hl7.dk/fhir/core/CodeSystem/dk-core-d-ecpr-codes"
    }]
  }
}

```
