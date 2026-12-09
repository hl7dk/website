# DK SOR Practice Setting Code excluding laboratory codes - HL7 FHIR Implementation Guide: DK Core v3.8.0

## ValueSet: DK SOR Practice Setting Code excluding laboratory codes 

 **References** 

* [Danish Core Diagnostic Report Profile](StructureDefinition-dk-core-diagnostic-report.md)

### Logical Definition (CLD)

 

### Expansion

-------

 [Description of the above table(s)](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#terminology). 



## Resource Content

```json
{
  "resourceType" : "ValueSet",
  "id" : "dk-core-practice-setting-exclude-lab-code",
  "url" : "http://hl7.dk/fhir/core/ValueSet/dk-core-practice-setting-exclude-lab-code",
  "version" : "3.8.0",
  "name" : "SorPracticeSettingCodeExcludingLab",
  "title" : "DK SOR Practice Setting Code excluding laboratory codes",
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
  "description" : "Values used for Practice Setting, as described in the SOR registry. This list excludes Laboratory Specialties .",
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
      "valueSet" : ["http://hl7.dk/fhir/core/ValueSet/dk-core-practice-setting-code"]
    }],
    "exclude" : [{
      "valueSet" : ["http://hl7.dk/fhir/core/ValueSet/dk-core-SCTLaboratorySpecialities"]
    }]
  }
}

```
