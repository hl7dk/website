# DK Core Episode Of Care Status - HL7 FHIR Implementation Guide: DK Core v3.8.0

## ValueSet: DK Core Episode Of Care Status 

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
  "id" : "dk-core-episode-of-care-status",
  "extension" : [{
    "url" : "http://hl7.org/fhir/StructureDefinition/valueset-supplement",
    "valueCanonical" : "http://hl7.dk/fhir/core/CodeSystem/episode-of-care-status-dk-supplement"
  }],
  "url" : "http://hl7.dk/fhir/core/ValueSet/dk-core-episode-of-care-status",
  "version" : "3.8.0",
  "name" : "DkCoreEpisodeOfCareStatus",
  "title" : "DK Core Episode Of Care Status",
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
  "description" : "FHIR episode-of-care-status value set with the Danish designation supplement applied.",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "DK",
      "display" : "Denmark"
    }]
  }],
  "compose" : {
    "include" : [{
      "system" : "http://hl7.org/fhir/episode-of-care-status",
      "version" : "4.0.1"
    }]
  }
}

```
