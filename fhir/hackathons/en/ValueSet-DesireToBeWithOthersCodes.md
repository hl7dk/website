# Lyst til at være sammen med andre - Danish Hackathon 2026 v1.0.3

## ValueSet: Lyst til at være sammen med andre 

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
  "id" : "DesireToBeWithOthersCodes",
  "url" : "http://hl7.dk/fhir/Hackathon-Sep-2022/ValueSet/DesireToBeWithOthersCodes",
  "version" : "1.0.3",
  "title" : "Lyst til at være sammen med andre",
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
  "description" : "Svarmuligheder for lyst til at være sammen med andre i forbindelse med psykisk helbred questionnaire hackathon 2022",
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
        "code" : "bf1232a5-f7fa-470f-9b22-58e850a047a9",
        "display" : "Jeg vil gerne være sammen med andre"
      },
      {
        "code" : "48405c96-5f94-4ccf-b9ef-44579da052a8",
        "display" : "Nogle få gange ugentligt har jeg lyst til at være sammen med andre"
      },
      {
        "code" : "cbce7f88-408f-45bf-bfcf-5ea995476bb7",
        "display" : "Jeg har aldrig lyst til at være sammen med andre"
      }]
    }]
  }
}

```
