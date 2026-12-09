# DK Core Document Event Codes - HL7 FHIR Implementation Guide: DK Core v3.8.0

## ValueSet: DK Core Document Event Codes 

 **References** 

* [Danish Core Minimal DocumentReference Profile](StructureDefinition-dk-core-minimaldocumentreference.md)

### Logical Definition (CLD)

 

### Expansion

-------

 [Description of the above table(s)](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#terminology). 



## Resource Content

```json
{
  "resourceType" : "ValueSet",
  "id" : "dk-core-document-event-codes",
  "url" : "http://hl7.dk/fhir/core/ValueSet/dk-core-document-event-codes",
  "version" : "3.8.0",
  "name" : "DkCoreDocumentEventCodes",
  "title" : "DK Core Document Event Codes",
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
  "description" : "SKS 'Forløbselement label' codes (the ALAL hierarchy) identifying the clinical area / care pathway a document relates to, for use in DocumentReference.context.event.",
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
        "property" : "concept",
        "op" : "is-a",
        "value" : "ALAL"
      }]
    }]
  }
}

```
