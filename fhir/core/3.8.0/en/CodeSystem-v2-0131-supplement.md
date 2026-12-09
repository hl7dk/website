# DK v2 Contact Role Supplement - HL7 FHIR Implementation Guide: DK Core v3.8.0

## CodeSystem: DK v2 Contact Role Supplement 

This Code system is referenced in the definition of the following value sets:

* [DK Extended Patient Contact Relationship](ValueSet-extended-patient-contactrelationship.md)

-------

 [Description of the above table(s)](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#terminology). 



## Resource Content

```json
{
  "resourceType" : "CodeSystem",
  "id" : "v2-0131-supplement",
  "url" : "http://hl7.dk/fhir/core/CodeSystem/v2-0131-supplement",
  "version" : "3.8.0",
  "name" : "V2_0131DkSupplement",
  "title" : "DK v2 Contact Role Supplement",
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
  "description" : "CodeSystem supplement with danish translations for Contact Role",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "DK",
      "display" : "Denmark"
    }]
  }],
  "content" : "supplement",
  "supplements" : "http://terminology.hl7.org/CodeSystem/v2-0131",
  "concept" : [{
    "code" : "BP",
    "designation" : [{
      "language" : "da",
      "value" : "Faktureringskontaktperson"
    }]
  },
  {
    "code" : "C",
    "designation" : [{
      "language" : "da",
      "value" : "Nødkontakt"
    }]
  },
  {
    "code" : "CP",
    "designation" : [{
      "language" : "da",
      "value" : "Kontaktperson"
    }]
  },
  {
    "code" : "E",
    "designation" : [{
      "language" : "da",
      "value" : "Arbejdsgiver"
    }]
  },
  {
    "code" : "EP",
    "designation" : [{
      "language" : "da",
      "value" : "Akut kontaktperson"
    }]
  },
  {
    "code" : "F",
    "designation" : [{
      "language" : "da",
      "value" : "Føderalt agentur"
    }]
  },
  {
    "code" : "I",
    "designation" : [{
      "language" : "da",
      "value" : "Forsikringsselskab"
    }]
  },
  {
    "code" : "N",
    "designation" : [{
      "language" : "da",
      "value" : "Pårørende"
    }]
  },
  {
    "code" : "O",
    "designation" : [{
      "language" : "da",
      "value" : "Andet"
    }]
  },
  {
    "code" : "PR",
    "designation" : [{
      "language" : "da",
      "value" : "Person, der forbereder henvisning"
    }]
  },
  {
    "code" : "S",
    "designation" : [{
      "language" : "da",
      "value" : "Statsagentur"
    }]
  },
  {
    "code" : "U",
    "designation" : [{
      "language" : "da",
      "value" : "Ukendt"
    }]
  }]
}

```
