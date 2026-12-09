# DK TechniquesSCTCodes - HL7 FHIR Implementation Guide: DK Core v3.8.0

## ValueSet: DK TechniquesSCTCodes 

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
  "id" : "dk-core-TechniquesSCTCodes",
  "url" : "http://hl7.dk/fhir/core/ValueSet/dk-core-TechniquesSCTCodes",
  "version" : "3.8.0",
  "name" : "TechniquesSCTCodes",
  "title" : "DK TechniquesSCTCodes",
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
  "description" : "SNOMED CT Codes for the technique used when obtaining an observation",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "DK",
      "display" : "Denmark"
    }]
  }],
  "copyright" : "This value set includes content from SNOMED CT, which is copyright © 2002+ International Health Terminology Standards Development Organisation (IHTSDO), and distributed by agreement between IHTSDO and HL7. Implementer use of SNOMED CT is not covered by this agreement",
  "compose" : {
    "include" : [{
      "system" : "http://snomed.info/sct",
      "version" : "http://snomed.info/sct/554471000005108",
      "concept" : [{
        "code" : "761996005"
      },
      {
        "code" : "733985002"
      },
      {
        "code" : "272391002"
      }]
    }]
  }
}

```
