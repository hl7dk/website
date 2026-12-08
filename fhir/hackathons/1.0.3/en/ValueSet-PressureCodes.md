# Pres - Danish Hackathon 2026 v1.0.3

## ValueSet: Pres 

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
  "id" : "PressureCodes",
  "url" : "http://hl7.dk/fhir/Hackathon-Sep-2022/ValueSet/PressureCodes",
  "version" : "1.0.3",
  "title" : "Pres",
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
  "description" : "Svarmuligheder for pres i forbindelse med psykisk helbred questionnaire hackathon 2022",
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
        "code" : "be7fa5d8-ad1f-49c4-9bce-4370c81f6ac9",
        "display" : "Jeg klarer mine opgaver uden at føle mig presset"
      },
      {
        "code" : "7cffb548-c0ff-4521-9782-4d862d952885",
        "display" : "Jeg presser mig selv hele tiden for at klare mine daglige opgaver"
      },
      {
        "code" : "14293f45-25fc-48a1-b8be-918d44009e91",
        "display" : "Jeg klarer ikke mine daglige opgaver"
      }]
    }]
  }
}

```
