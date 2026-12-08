# ObservationCodesSCT - Danish Hackathon 2026 v1.0.3

## ValueSet: ObservationCodesSCT 

 **References** 

This value set is not used here; it may be used elsewhere (e.g. specifications and/or implementations that use this content)

### Logical Definition (CLD)

 

### Expansion

-------

 [Description of the above table(s)](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#terminology). 



## Resource Content

```json
{
  "resourceType" : "ValueSet",
  "id" : "ObservationCodesSCT",
  "url" : "http://hl7.dk/fhir/hackathons/ValueSet/ObservationCodesSCT",
  "version" : "1.0.3",
  "name" : "ObservationCodesSCT",
  "title" : "ObservationCodesSCT",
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
  "description" : "Observation codes value set",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "DK",
      "display" : "Denmark"
    }]
  }],
  "compose" : {
    "include" : [{
      "system" : "http://snomed.info/sct",
      "concept" : [{
        "code" : "68130003:704323007=385673002"
      },
      {
        "code" : "68130003"
      },
      {
        "code" : "68130003:719722006=415577004"
      },
      {
        "code" : "248263006"
      }]
    }]
  }
}

```
