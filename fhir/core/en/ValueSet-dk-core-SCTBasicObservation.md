# DK Core SNOMED CT Basic Observation - HL7 FHIR Implementation Guide: DK Core v3.8.0

## ValueSet: DK Core SNOMED CT Basic Observation 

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
  "id" : "dk-core-SCTBasicObservation",
  "url" : "http://hl7.dk/fhir/core/ValueSet/dk-core-SCTBasicObservation",
  "version" : "3.8.0",
  "name" : "SCTBasicObservation",
  "title" : "DK Core SNOMED CT Basic Observation",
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
  "description" : "SNOMED CT codes for Basic Observations usable in Denmark",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "DK",
      "display" : "Denmark"
    }]
  }],
  "copyright" : "This value set includes content from SNOMED CT, which is copyright © 2002+ International Health Terminology Standards Development Organisation (IHTSDO), and distributed by agreement between IHTSDO and HL7. Implementer use of SNOMED CT is not covered by this agreement",
  "compose" : {
    "include" : [{
      "system" : "http://snomed.info/sct",
      "version" : "http://snomed.info/sct/554471000005108",
      "concept" : [{
        "code" : "446226005"
      },
      {
        "code" : "400975005"
      },
      {
        "code" : "407557002"
      },
      {
        "code" : "407555005"
      },
      {
        "code" : "271650006"
      },
      {
        "code" : "72313002"
      },
      {
        "code" : "400974009"
      },
      {
        "code" : "399304008"
      },
      {
        "code" : "407556006"
      },
      {
        "code" : "407554009"
      },
      {
        "code" : "271649006"
      },
      {
        "code" : "422119006"
      },
      {
        "code" : "429614003"
      },
      {
        "code" : "429525003"
      },
      {
        "code" : "399017001"
      },
      {
        "code" : "78564009"
      },
      {
        "code" : "444981005"
      },
      {
        "code" : "364075005"
      },
      {
        "code" : "424927000"
      },
      {
        "code" : "445541000"
      },
      {
        "code" : "425024002"
      },
      {
        "code" : "364589006"
      },
      {
        "code" : "27113001"
      },
      {
        "code" : "1153637007"
      },
      {
        "code" : "248333004"
      },
      {
        "code" : "1149101003"
      },
      {
        "code" : "1162392001"
      }]
    },
    {
      "system" : "http://snomed.info/sct",
      "version" : "http://snomed.info/sct/554471000005108",
      "filter" : [{
        "property" : "concept",
        "op" : "is-a",
        "value" : "431314004"
      }]
    },
    {
      "system" : "http://snomed.info/sct",
      "version" : "http://snomed.info/sct/554471000005108",
      "filter" : [{
        "property" : "concept",
        "op" : "is-a",
        "value" : "86290005"
      }]
    },
    {
      "system" : "http://snomed.info/sct",
      "version" : "http://snomed.info/sct/554471000005108",
      "filter" : [{
        "property" : "concept",
        "op" : "is-a",
        "value" : "276885007"
      }]
    }]
  }
}

```
