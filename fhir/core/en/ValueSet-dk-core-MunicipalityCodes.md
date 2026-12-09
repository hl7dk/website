# DK Municipality Codes - HL7 FHIR Implementation Guide: DK Core v3.8.0

## ValueSet: DK Municipality Codes 

 **References** 

* [Danish Core Municipality codes](StructureDefinition-dk-core-municipalityCodes.md)
* [Danish Core Organization Profile](StructureDefinition-dk-core-organization.md)

### Logical Definition (CLD)

 

### Expansion

-------

 [Description of the above table(s)](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#terminology). 



## Resource Content

```json
{
  "resourceType" : "ValueSet",
  "id" : "dk-core-MunicipalityCodes",
  "url" : "http://hl7.dk/fhir/core/ValueSet/dk-core-MunicipalityCodes",
  "version" : "3.8.0",
  "name" : "MunicipalityCodes",
  "title" : "DK Municipality Codes",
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
  "description" : "Municipality codes used in Denmark",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "DK",
      "display" : "Denmark"
    }]
  }],
  "compose" : {
    "include" : [{
      "system" : "http://hl7.dk/fhir/core/CodeSystem/dk-core-municipality-codes"
    },
    {
      "system" : "http://hl7.dk/fhir/core/CodeSystem/dk-core-municipality-codes-greenland"
    }]
  }
}

```
