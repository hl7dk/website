# DK Extended Patient Contact Relationship - HL7 FHIR Implementation Guide: DK Core v3.8.0

## ValueSet: DK Extended Patient Contact Relationship 

 **References** 

* [Danish Core Patient Profile](StructureDefinition-dk-core-patient.md)

### Logical Definition (CLD)

 

### Expansion

-------

 [Description of the above table(s)](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#terminology). 



## Resource Content

```json
{
  "resourceType" : "ValueSet",
  "id" : "extended-patient-contactrelationship",
  "extension" : [{
    "url" : "http://hl7.org/fhir/StructureDefinition/valueset-supplement",
    "valueCanonical" : "http://hl7.dk/fhir/core/CodeSystem/v2-0131-supplement"
  }],
  "url" : "http://hl7.dk/fhir/core/ValueSet/extended-patient-contactrelationship",
  "version" : "3.8.0",
  "name" : "ExtendedPatientContactRelationship",
  "title" : "DK Extended Patient Contact Relationship",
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
  "description" : "DK Extended Patient Contact Relationship",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "DK",
      "display" : "Denmark"
    }]
  }],
  "compose" : {
    "include" : [{
      "system" : "http://terminology.hl7.org/CodeSystem/v2-0131",
      "version" : "3.0.0",
      "filter" : [{
        "property" : "concept",
        "op" : "is-not-a",
        "value" : "O"
      }]
    },
    {
      "valueSet" : ["http://hl7.dk/fhir/core/ValueSet/dk-core-RelatedPersonRelationshipTypes"]
    }]
  }
}

```
