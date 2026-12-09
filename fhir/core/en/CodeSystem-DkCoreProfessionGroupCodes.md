# DK Profession Group Codes - HL7 FHIR Implementation Guide: DK Core v3.8.0

## CodeSystem: DK Profession Group Codes 

This Code system is referenced in the definition of the following value sets:

* [DK Profession Group](ValueSet-DkCoreProfessionGroupValueSet.md)

-------

 [Description of the above table(s)](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#terminology). 



## Resource Content

```json
{
  "resourceType" : "CodeSystem",
  "id" : "DkCoreProfessionGroupCodes",
  "url" : "http://hl7.dk/fhir/core/CodeSystem/DkCoreProfessionGroupCodes",
  "version" : "3.8.0",
  "name" : "DkCoreProfessionGroupCodes",
  "title" : "DK Profession Group Codes",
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
  "description" : "DK health ProfessionGroup codes as defined by https://www.retsinformation.dk/eli/lta/2024/1008, and derived from https://autregwebservice.stps.dk/autregservice.asmx/GetAllProfessionGroups",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "DK",
      "display" : "Denmark"
    }]
  }],
  "caseSensitive" : false,
  "content" : "complete",
  "count" : 20,
  "concept" : [{
    "code" : "C511",
    "display" : "Ambulancebehandler"
  },
  {
    "code" : "9495",
    "display" : "Bandagist"
  },
  {
    "code" : "B511",
    "display" : "Behandlerfarmaceut"
  },
  {
    "code" : "5159",
    "display" : "Bioanalytiker"
  },
  {
    "code" : "5153",
    "display" : "Ergoterapeut"
  },
  {
    "code" : "5155",
    "display" : "Fodterapeut"
  },
  {
    "code" : "5151",
    "display" : "Fysioterapeut"
  },
  {
    "code" : "5175",
    "display" : "Jordemoder"
  },
  {
    "code" : "5265",
    "display" : "Kiropraktor"
  },
  {
    "code" : "5451",
    "display" : "Klinisk diætist"
  },
  {
    "code" : "5432",
    "display" : "Klinisk tandtekniker"
  },
  {
    "code" : "7170",
    "display" : "Læge"
  },
  {
    "code" : "4498",
    "display" : "Optiker og Optometrist"
  },
  {
    "code" : "A511",
    "display" : "Osteopat"
  },
  {
    "code" : "7150",
    "display" : "Psykolog"
  },
  {
    "code" : "5158",
    "display" : "Radiograf"
  },
  {
    "code" : "5152",
    "display" : "Social- og sundhedsassistent"
  },
  {
    "code" : "5166",
    "display" : "Sygeplejerske"
  },
  {
    "code" : "5433",
    "display" : "Tandlæge"
  },
  {
    "code" : "5431",
    "display" : "Tandplejer"
  }]
}

```
