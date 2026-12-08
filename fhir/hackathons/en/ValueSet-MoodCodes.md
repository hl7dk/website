# Humør - Danish Hackathon 2026 v1.0.3

## ValueSet: Humør 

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
  "id" : "MoodCodes",
  "url" : "http://hl7.dk/fhir/Hackathon-Sep-2022/ValueSet/MoodCodes",
  "version" : "1.0.3",
  "title" : "Humør",
  "status" : "active",
  "date" : "2026-12-08T11:10:38+01:00",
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
  "description" : "Svarmuligheder for humør i forbindelse med psykisk helbred questionnaire hackathon 2022",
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
        "code" : "b9453f69-31a2-4a67-a453-569d7cd9691a",
        "display" : "Jeg er glad"
      },
      {
        "code" : "18b6720d-8ae2-4abf-87e7-c068efb5346c",
        "display" : "Jeg er trist det meste af tiden"
      },
      {
        "code" : "f78ce5be-f7d1-4f03-9eed-bd2563466abe",
        "display" : "Jeg er trist hele tiden og har trang til at græde hver dag"
      }]
    }]
  }
}

```
