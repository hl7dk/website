# Danish IPA Core Condition Profile - HL7 FHIR Implementation Guide: DK Core v3.8.0

## Resource Profile: Danish IPA Core Condition Profile 

### Scope and Usage

The Danish IPA Core Condition profile is intended to encapsulate the combined data model of a condition as used in a Danish context [DKCoreCondition](./StructureDefinition-dk-core-condition.md) and as used in an international context [International Patient Access (IPA) specification](https://hl7.org/fhir/uv/ipa/StructureDefinition-ipa-condition.html). The profile does this by extending the definition for dk-core-condition and imposing the IPA-Condition profile.

#### Danish documentation practice

Danish EHR systems typically use active and inactive to represent the clinical status of a condition. This IPA Condition profile also allows recurrence, relapse, remission, and resolved.

Danish EHR systems typically use confirmed and refuted to represent the verification status of a condition. The IPA Condition profile also allows unconfirmed, provisional, differential, and entered-in-error.

Please be aware of these difference before using this Condition profile in a Danish context.

**Usages:**

* This Profile is not used by any profiles in this Specification

You can also check for [usages in the FHIR IG Statistics](https://packages2.fhir.org/xig/resource/hl7.fhir.dk.core|current/StructureDefinition/StructureDefinition-ipa-dk-core-condition.json)

### Formal Views of Profile Content

 [Description Differentials, Snapshots, and other representations](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#structure-definitions). 

 

Other representations of profile: [CSV](../StructureDefinition-ipa-dk-core-condition.csv), [Excel](../StructureDefinition-ipa-dk-core-condition.xlsx), [Schematron](../StructureDefinition-ipa-dk-core-condition.sch) 



## Resource Content

```json
{
  "resourceType" : "StructureDefinition",
  "id" : "ipa-dk-core-condition",
  "extension" : [{
    "url" : "http://hl7.org/fhir/StructureDefinition/structuredefinition-imposeProfile",
    "valueCanonical" : "http://hl7.org/fhir/uv/ipa/StructureDefinition/ipa-condition"
  }],
  "url" : "http://hl7.dk/fhir/core/StructureDefinition/ipa-dk-core-condition",
  "version" : "3.8.0",
  "name" : "IpaDkCoreCondition",
  "title" : "Danish IPA Core Condition Profile",
  "status" : "active",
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
  "description" : "HL7 Denmark core profile for IPA and DK Core compliant conditions",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "DK",
      "display" : "Denmark"
    }]
  }],
  "fhirVersion" : "4.0.1",
  "mapping" : [{
    "identity" : "sct-concept",
    "uri" : "http://snomed.info/conceptdomain",
    "name" : "SNOMED CT Concept Domain Binding"
  },
  {
    "identity" : "sct-attr",
    "uri" : "http://snomed.org/attributebinding",
    "name" : "SNOMED CT Attribute Binding"
  }],
  "kind" : "resource",
  "abstract" : false,
  "type" : "Condition",
  "baseDefinition" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-condition",
  "derivation" : "constraint",
  "differential" : {
    "element" : [{
      "id" : "Condition",
      "path" : "Condition"
    }]
  }
}

```
