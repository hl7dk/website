# SNOMED CT Laboratory Specialities - HL7 FHIR Implementation Guide: DK Core v3.8.0

## ValueSet: SNOMED CT Laboratory Specialities 

 **References** 

* Excluded from [DK SOR Practice Setting Code excluding laboratory codes](ValueSet-dk-core-practice-setting-exclude-lab-code.md)
* [Danish Core Diagnostic Report Profile](StructureDefinition-dk-core-diagnostic-report.md)

### Logical Definition (CLD)

 

### Expansion

-------

 [Description of the above table(s)](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#terminology). 



## Resource Content

```json
{
  "resourceType" : "ValueSet",
  "id" : "dk-core-SCTLaboratorySpecialities",
  "url" : "http://hl7.dk/fhir/core/ValueSet/dk-core-SCTLaboratorySpecialities",
  "version" : "3.8.0",
  "name" : "SCTLaboratorySpecialities",
  "title" : "SNOMED CT Laboratory Specialities",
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
  "description" : "SNOMED CT codes for Laboratory Specialities. Note that this is the set of accepted specialities in Europe",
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
        "code" : "394596001"
      },
      {
        "code" : "394916005"
      },
      {
        "code" : "421661004"
      },
      {
        "code" : "394915009"
      },
      {
        "code" : "394598000"
      },
      {
        "code" : "408454008"
      },
      {
        "code" : "1236877003"
      },
      {
        "code" : "1236878008"
      }]
    }]
  }
}

```
