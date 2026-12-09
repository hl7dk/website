# DK Vaccine ATC Codes - HL7 FHIR Implementation Guide: DK Core v3.8.0

## ValueSet: DK Vaccine ATC Codes 

 **References** 

* [Danish Core Immunization Profile](StructureDefinition-dk-core-immunization.md)

### Logical Definition (CLD)

 

### Expansion

-------

 [Description of the above table(s)](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#terminology). 



## Resource Content

```json
{
  "resourceType" : "ValueSet",
  "id" : "dk-core-vaccine-atc-codes",
  "url" : "http://hl7.dk/fhir/core/ValueSet/dk-core-vaccine-atc-codes",
  "version" : "3.8.0",
  "name" : "VaccineATCCodes",
  "title" : "DK Vaccine ATC Codes",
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
  "description" : "WHO ATC codes for vaccines, being the codes that descend from J07, which is the root supertype concept for vaccines in the ATC classification.",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "DK",
      "display" : "Denmark"
    }]
  }],
  "copyright" : "This value set includes content from the WHO ATC classification, which is copyright © World Health Organization Collaborating Centre for Drug Statistics Methodology. See https://www.who.int/tools/atc-ddd-toolkit/atc-classification",
  "compose" : {
    "include" : [{
      "system" : "http://www.whocc.no/atc",
      "filter" : [{
        "property" : "concept",
        "op" : "is-a",
        "value" : "J07"
      }]
    }]
  }
}

```
