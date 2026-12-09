# DK Core NPU Basic Observation - HL7 FHIR Implementation Guide: DK Core v3.8.0

## ValueSet: DK Core NPU Basic Observation 

 **References** 

* [Danish Core Basic Observation Profile](StructureDefinition-dk-core-basic-observation.md)

### Logical Definition (CLD)

 

### Expansion

-------

 [Description of the above table(s)](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#terminology). 



## Resource Content

```json
{
  "resourceType" : "ValueSet",
  "id" : "dk-core-NPUBasicObservation",
  "url" : "http://hl7.dk/fhir/core/ValueSet/dk-core-NPUBasicObservation",
  "version" : "3.8.0",
  "name" : "NPUBasicObservation",
  "title" : "DK Core NPU Basic Observation",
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
  "description" : "NPU codes for Basic Observations usable in Denmark",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "DK",
      "display" : "Denmark"
    }]
  }],
  "compose" : {
    "include" : [{
      "system" : "http://npu-terminology.org",
      "concept" : [{
        "code" : "NPU03011"
      },
      {
        "code" : "NPU27280"
      },
      {
        "code" : "NPU04034"
      },
      {
        "code" : "NPU08676"
      },
      {
        "code" : "NPU57947"
      },
      {
        "code" : "NPU57948"
      },
      {
        "code" : "NPU21692"
      },
      {
        "code" : "NPU03794"
      },
      {
        "code" : "NPU03804"
      },
      {
        "code" : "NPU27281"
      }]
    }]
  }
}

```
