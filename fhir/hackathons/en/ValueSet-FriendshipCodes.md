# Venskaber - Danish Hackathon 2026 v1.0.3

## ValueSet: Venskaber 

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
  "id" : "FriendshipCodes",
  "url" : "http://hl7.dk/fhir/Hackathon-Sep-2022/ValueSet/FriendshipCodes",
  "version" : "1.0.3",
  "title" : "Venskaber",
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
  "description" : "Svarmuligheder for venskaber i forbindelse med psykisk helbred questionnaire hackathon 2022",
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
        "code" : "60e95414-b97d-4197-af85-d5efc5628e86",
        "display" : "Jeg føler mig tæt på mine venner"
      },
      {
        "code" : "93105f14-245e-4e66-8db0-86866978de58",
        "display" : "Jeg har venner, men de er ikke tætte mere"
      },
      {
        "code" : "597872aa-a00e-4de3-b0a3-03dae9fd890a",
        "display" : "Jeg har ingen venner"
      }]
    }]
  }
}

```
