# Arbejde/skole forventning - Danish Hackathon 2026 v1.0.3

## ValueSet: Arbejde/skole forventning 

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
  "id" : "WorkSchoolExpectationCodes",
  "url" : "http://hl7.dk/fhir/Hackathon-Sep-2022/ValueSet/WorkSchoolExpectationCodes",
  "version" : "1.0.3",
  "title" : "Arbejde/skole forventning",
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
  "description" : "Svarmuligheder for arbejde/skole forventning i forbindelse med psykisk helbred questionnaire hackathon 2022",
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
        "code" : "6eb62a15-8b69-4940-9276-704a0a1c0a60",
        "display" : "Jeg gør det, der forventes"
      },
      {
        "code" : "f1898e69-7602-4e4d-9dbb-43deb9a51c2b",
        "display" : "Jeg gør det, der forventes det meste af tiden"
      },
      {
        "code" : "bd91207b-2ade-4d91-871f-8c64f32c9782",
        "display" : "Jeg gør ikke det, der forventes"
      }]
    }]
  }
}

```
