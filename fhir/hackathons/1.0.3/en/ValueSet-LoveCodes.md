# Kærlighed - Danish Hackathon 2026 v1.0.3

## ValueSet: Kærlighed 

 **References** 

* [Psykisk helbred questionnaire](Questionnaire-MentalHealthQuestionnaire.md)

### Logical Definition (CLD)

 

### Expansion

-------

 [Description of the above table(s)](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#terminology). 



## Resource Content

```json
{
  "resourceType" : "ValueSet",
  "id" : "LoveCodes",
  "url" : "http://hl7.dk/fhir/Hackathon-Sep-2022/ValueSet/LoveCodes",
  "version" : "1.0.3",
  "title" : "Kærlighed",
  "status" : "active",
  "date" : "2026-12-08T11:06:36+01:00",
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
  "description" : "Svarmuligheder for kærlighed i forbindelse med psykisk helbred questionnaire hackathon 2022",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "DK",
      "display" : "Denmark"
    }]
  }],
  "compose" : {
    "include" : [{
      "system" : "http://hl7.dk/fhir/Hackathon-Sep-2022/CodeSystem/MentalHealthCodes",
      "concept" : [{
        "code" : "8270c0ae-2ae5-4204-8c12-bd35e61b7498",
        "display" : "Jeg føler mig elsket"
      },
      {
        "code" : "2620845c-4831-4291-a02c-b56b2c8908fe",
        "display" : "Jeg føler mig nogle gange elsket"
      },
      {
        "code" : "1a705260-cf44-4dd8-83fb-994baf656a6a",
        "display" : "Jeg føler mig ikke elsket"
      }]
    }]
  }
}

```
