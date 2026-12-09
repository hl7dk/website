# DK Core Marital Status - HL7 FHIR Implementation Guide: DK Core v3.8.0

## ValueSet: DK MaritalStatus 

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
  "id" : "dk-marital-status",
  "url" : "http://hl7.dk/fhir/core/ValueSet/dk-marital-status",
  "version" : "3.8.0",
  "name" : "DkMaritalStatus",
  "title" : "DK MaritalStatus",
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
  "description" : "This value set defines the set of codes that can be used to indicate the marital status of a person in Denmark.",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "DK",
      "display" : "Denmark"
    }]
  }],
  "copyright" : "CC-BY-SA-4.0",
  "compose" : {
    "include" : [{
      "valueSet" : ["http://hl7.org/fhir/ValueSet/marital-status"]
    },
    {
      "system" : "http://hl7.dk/fhir/core/CodeSystem/dk-marital-status",
      "concept" : [{
        "code" : "P",
        "display" : "Registered partnership",
        "designation" : [{
          "language" : "da",
          "value" : "Registreret partnerskab"
        }]
      },
      {
        "code" : "O",
        "display" : "Dissolved partnership",
        "designation" : [{
          "language" : "da",
          "value" : "Ophævet partnerskab"
        }]
      }]
    }]
  }
}

```
