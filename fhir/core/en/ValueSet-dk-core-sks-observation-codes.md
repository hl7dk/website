# DK Core SKS Observation Codes - HL7 FHIR Implementation Guide: DK Core v3.8.0

## ValueSet: DK Core SKS Observation Codes 

 **References** 

* [Danish Core Observation Profile](StructureDefinition-dk-core-observation.md)

### Logical Definition (CLD)

 

### Expansion

-------

 [Description of the above table(s)](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#terminology). 



## Resource Content

```json
{
  "resourceType" : "ValueSet",
  "id" : "dk-core-sks-observation-codes",
  "url" : "http://hl7.dk/fhir/core/ValueSet/dk-core-sks-observation-codes",
  "version" : "3.8.0",
  "name" : "DkCoreSksObservationCodes",
  "title" : "DK Core SKS Observation Codes",
  "status" : "active",
  "experimental" : false,
  "date" : "2026-12-09T19:50:48+01:00",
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
  "description" : "SKS codes usable as observation/investigation codes: the procedure (pro), investigation (und) and result (res) registers of the Danish SKS classification. Diagnosis (dia) and ATC registers are deliberately excluded.",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "DK",
      "display" : "Denmark"
    }]
  }],
  "compose" : {
    "include" : [{
      "system" : "urn:oid:1.2.208.176.2.4",
      "filter" : [{
        "property" : "register",
        "op" : "=",
        "value" : "pro"
      }]
    },
    {
      "system" : "urn:oid:1.2.208.176.2.4",
      "filter" : [{
        "property" : "register",
        "op" : "=",
        "value" : "und"
      }]
    },
    {
      "system" : "urn:oid:1.2.208.176.2.4",
      "filter" : [{
        "property" : "register",
        "op" : "=",
        "value" : "res"
      }]
    }]
  }
}

```
