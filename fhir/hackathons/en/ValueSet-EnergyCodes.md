# Oplagthed - Danish Hackathon 2026 v1.0.3

## ValueSet: Oplagthed 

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
  "id" : "EnergyCodes",
  "url" : "http://hl7.dk/fhir/Hackathon-Sep-2022/ValueSet/EnergyCodes",
  "version" : "1.0.3",
  "title" : "Oplagthed",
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
  "description" : "Svarmuligheder for oplagthed i forbindelse med psykisk helbred questionnaire hackathon 2022",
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
        "code" : "a5341a86-677d-4d53-84a1-498dc1a4ed42",
        "display" : "Jeg føler mig klar og frisk de fleste dage"
      },
      {
        "code" : "ea31af7a-cf51-4b53-b4d2-bef393b42946",
        "display" : "Jeg har følt mig uoplagt et par gange om ugen"
      },
      {
        "code" : "6f4db47c-cf6a-44c4-b434-aa6edec6e064",
        "display" : "Jeg er hele tiden træt"
      }]
    }]
  }
}

```
