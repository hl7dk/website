# DK Core ICPC-2 Codes - HL7 FHIR Implementation Guide: DK Core v3.8.0

## ValueSet: DK Core ICPC-2 Codes 

 **References** 

* [Danish Core Condition Profile](StructureDefinition-dk-core-condition.md)
* [Danish Core Person ServiceRequest Profile](StructureDefinition-dk-core-person-servicerequest.md)

### Logical Definition (CLD)

 

### Expansion

-------

 [Description of the above table(s)](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#terminology). 



## Resource Content

```json
{
  "resourceType" : "ValueSet",
  "id" : "dk-core-icpc2-codes",
  "extension" : [{
    "url" : "http://hl7.org/fhir/StructureDefinition/valueset-supplement",
    "valueCanonical" : "http://hl7.dk/fhir/core/CodeSystem/icpc2E-DK"
  }],
  "url" : "http://hl7.dk/fhir/core/ValueSet/dk-core-icpc2-codes",
  "version" : "3.8.0",
  "name" : "DkCoreIcpc2Codes",
  "title" : "DK Core ICPC-2 Codes",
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
  "description" : "All codes from ICPC-2 (International Classification of Primary Care, second edition), used to code conditions and reasons for contact in primary care. ICPC-2 is copyright WONCA; this value set only references the code system and does not redistribute its content.",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "DK",
      "display" : "Denmark"
    }]
  }],
  "compose" : {
    "include" : [{
      "system" : "http://hl7.org/fhir/sid/icpc-2"
    }]
  }
}

```
