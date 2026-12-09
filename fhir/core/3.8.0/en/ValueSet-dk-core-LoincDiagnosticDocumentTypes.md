# DK Core LOINC Diagnostic Document Types - HL7 FHIR Implementation Guide: DK Core v3.8.0

## ValueSet: DK Core LOINC Diagnostic Document Types 

 **References** 

* [Danish Core Diagnostic Report Profile](StructureDefinition-dk-core-diagnostic-report.md)

### Logical Definition (CLD)

 

### Expansion

-------

 [Description of the above table(s)](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#terminology). 



## Resource Content

```json
{
  "resourceType" : "ValueSet",
  "id" : "dk-core-LoincDiagnosticDocumentTypes",
  "url" : "http://hl7.dk/fhir/core/ValueSet/dk-core-LoincDiagnosticDocumentTypes",
  "version" : "3.8.0",
  "name" : "LoincDiagnosticDocumentTypes",
  "title" : "DK Core LOINC Diagnostic Document Types",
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
  "description" : "LOINC codes describing diagnostic documents that may be used for common Danish use cases.",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "DK",
      "display" : "Denmark"
    }]
  }],
  "copyright" : "This material contains content from LOINC (http://loinc.org). LOINC is copyright © 1995-2020, Regenstrief Institute, Inc. and the Logical Observation Identifiers Names and Codes (LOINC) Committee and is available at no cost under the license at http://loinc.org/license. LOINC® is a registered United States trademark of Regenstrief Institute, Inc",
  "compose" : {
    "include" : [{
      "system" : "http://loinc.org",
      "concept" : [{
        "code" : "11502-2"
      },
      {
        "code" : "53576-5"
      },
      {
        "code" : "11506-3"
      }]
    }]
  }
}

```
