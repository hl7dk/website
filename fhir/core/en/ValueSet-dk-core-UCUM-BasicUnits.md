# DK Core UCUM Basic Units - HL7 FHIR Implementation Guide: DK Core v3.8.0

## ValueSet: DK Core UCUM Basic Units 

 **References** 

* [Danish Core Basic Observation Profile](StructureDefinition-dk-core-basic-observation.md)

### Logical Definition (CLD)

 

### Expansion

-------

 [Description of the above table(s)](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#terminology). 



## Resource Content

```json
{
  "resourceType" : "ValueSet",
  "id" : "dk-core-UCUM-BasicUnits",
  "url" : "http://hl7.dk/fhir/core/ValueSet/dk-core-UCUM-BasicUnits",
  "version" : "3.8.0",
  "name" : "UCUMBasicUnits",
  "title" : "DK Core UCUM Basic Units",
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
  "description" : "UCUM codes to represent units for basic Observations usable in Denmark",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "DK",
      "display" : "Denmark"
    }]
  }],
  "copyright" : "This material contains content from UCUM (http://ucum.org). UCUM is copyright © 1999-2024, Regenstrief Institute, Inc. and is available under the license at http://ucum.org/license.",
  "compose" : {
    "include" : [{
      "system" : "http://unitsofmeasure.org",
      "concept" : [{
        "code" : "%"
      },
      {
        "code" : "cm"
      },
      {
        "code" : "[in_i]"
      },
      {
        "code" : "kg"
      },
      {
        "code" : "g"
      },
      {
        "code" : "[lb_av]"
      },
      {
        "code" : "Cel"
      },
      {
        "code" : "[degF]"
      },
      {
        "code" : "mm[Hg]"
      },
      {
        "code" : "/min"
      },
      {
        "code" : "kg/m2"
      },
      {
        "code" : "m2"
      },
      {
        "code" : "{fraction}"
      }]
    }]
  }
}

```
