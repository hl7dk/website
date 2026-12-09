# Resource HL7 FHIR Implementation Guide: DK Core



## Resource Content

```json
{
  "resourceType" : "ImplementationGuide",
  "id" : "hl7.fhir.dk.core",
  "language" : "en",
  "url" : "http://hl7.dk/fhir/core/ImplementationGuide/hl7.fhir.dk.core",
  "version" : "3.8.0",
  "name" : "DKCore",
  "title" : "HL7 FHIR Implementation Guide: DK Core",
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
  "description" : "A FHIR Implementation Guide for the Danish common needs across healthcare sectors",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "DK",
      "display" : "Denmark"
    }]
  }],
  "packageId" : "hl7.fhir.dk.core",
  "license" : "CC0-1.0",
  "fhirVersion" : ["4.0.1"],
  "dependsOn" : [{
    "id" : "hl7tx",
    "extension" : [{
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/implementationguide-dependency-comment",
      "valueMarkdown" : "Automatically added as a dependency - all IGs depend on HL7 Terminology"
    }],
    "uri" : "http://terminology.hl7.org/ImplementationGuide/hl7.terminology",
    "packageId" : "hl7.terminology.r4",
    "version" : "7.5.0"
  },
  {
    "id" : "hl7_fhir_uv_xver_r5_r4",
    "uri" : "http://hl7.org/fhir/uv/xver/ImplementationGuide/hl7.fhir.uv.xver-r5.r4",
    "packageId" : "hl7.fhir.uv.xver-r5.r4",
    "version" : "0.1.0"
  },
  {
    "id" : "hl7_fhir_uv_extensions_r4",
    "uri" : "http://hl7.org/fhir/extensions/ImplementationGuide/hl7.fhir.uv.extensions",
    "packageId" : "hl7.fhir.uv.extensions.r4",
    "version" : "5.4.0"
  },
  {
    "id" : "hl7_fhir_uv_phd",
    "uri" : "http://hl7.org/fhir/uv/phd/ImplementationGuide/hl7.fhir.uv.phd",
    "packageId" : "hl7.fhir.uv.phd",
    "version" : "2.0.1"
  },
  {
    "id" : "hl7_fhir_uv_ipa",
    "uri" : "http://hl7.org/fhir/uv/ipa/ImplementationGuide/hl7.fhir.uv.ipa",
    "packageId" : "hl7.fhir.uv.ipa",
    "version" : "1.1.0"
  },
  {
    "id" : "ihe_iti_mhd",
    "uri" : "https://profiles.ihe.net/ITI/MHD/ImplementationGuide/ihe.iti.mhd",
    "packageId" : "ihe.iti.mhd",
    "version" : "4.2.5"
  }],
  "definition" : {
    "extension" : [{
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/expansion-parameters",
      "valueReference" : {
        "reference" : "Parameters/expansion-parameters"
      }
    },
    {
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-internal-dependency",
      "valueCode" : "hl7.fhir.uv.tools.r4#1.3.1"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "copyrightyear"
      },
      {
        "url" : "value",
        "valueString" : "2021+"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "releaselabel"
      },
      {
        "url" : "value",
        "valueString" : "release"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "show-inherited-invariants"
      },
      {
        "url" : "value",
        "valueString" : "false"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "ipa-comparison"
      },
      {
        "url" : "value",
        "valueString" : "{last}"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "special-url"
      },
      {
        "url" : "value",
        "valueString" : "urn:iso:std:iso:11073:10101"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "special-url"
      },
      {
        "url" : "value",
        "valueString" : "urn:oid:1.2.208.176.2.4"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "special-url"
      },
      {
        "url" : "value",
        "valueString" : "urn:oid:1.2.208.176.2.21"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "special-url"
      },
      {
        "url" : "value",
        "valueString" : "urn:oid:1.2.208.176.2.4.12"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "path-expansion-params"
      },
      {
        "url" : "value",
        "valueString" : "Parameters-expParam.json"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "suppress-mappings"
      },
      {
        "url" : "value",
        "valueString" : "http://hl7.org/fhir/fivews"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "suppress-mappings"
      },
      {
        "url" : "value",
        "valueString" : "http://hl7.org/fhir/workflow"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "suppress-mappings"
      },
      {
        "url" : "value",
        "valueString" : "http://hl7.org/v3"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "suppress-mappings"
      },
      {
        "url" : "value",
        "valueString" : "http://hl7.org/v3/cda"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "suppress-mappings"
      },
      {
        "url" : "value",
        "valueString" : "http://ihe.net/xds"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "suppress-mappings"
      },
      {
        "url" : "value",
        "valueString" : "http://hl7.org/v2"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "autoload-resources"
      },
      {
        "url" : "value",
        "valueString" : "true"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "path-liquid-template"
      },
      {
        "url" : "value",
        "valueString" : "template/liquid"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "path-liquid-template"
      },
      {
        "url" : "value",
        "valueString" : "input/liquid"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "path-image-source"
      },
      {
        "url" : "value",
        "valueString" : "input/images-source"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "path-image-source"
      },
      {
        "url" : "value",
        "valueString" : "template/images-source"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "path-qa"
      },
      {
        "url" : "value",
        "valueString" : "temp/qa"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "path-temp"
      },
      {
        "url" : "value",
        "valueString" : "temp/pages"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "path-output"
      },
      {
        "url" : "value",
        "valueString" : "output"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "path-suppressed-warnings"
      },
      {
        "url" : "value",
        "valueString" : "input/ignoreWarnings.txt"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "path-history"
      },
      {
        "url" : "value",
        "valueString" : "http://hl7.dk/fhir/core/history.html"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "template-html"
      },
      {
        "url" : "value",
        "valueString" : "template-page.html"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "template-md"
      },
      {
        "url" : "value",
        "valueString" : "template-page-md.html"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "apply-contact"
      },
      {
        "url" : "value",
        "valueString" : "true"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "apply-context"
      },
      {
        "url" : "value",
        "valueString" : "true"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "apply-copyright"
      },
      {
        "url" : "value",
        "valueString" : "true"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "apply-jurisdiction"
      },
      {
        "url" : "value",
        "valueString" : "true"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "apply-license"
      },
      {
        "url" : "value",
        "valueString" : "true"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "apply-publisher"
      },
      {
        "url" : "value",
        "valueString" : "true"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "apply-version"
      },
      {
        "url" : "value",
        "valueString" : "true"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "apply-wg"
      },
      {
        "url" : "value",
        "valueString" : "true"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "active-tables"
      },
      {
        "url" : "value",
        "valueString" : "true"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "fmm-definition"
      },
      {
        "url" : "value",
        "valueString" : "http://hl7.org/fhir/versions.html#maturity"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "propagate-status"
      },
      {
        "url" : "value",
        "valueString" : "true"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "excludelogbinaryformat"
      },
      {
        "url" : "value",
        "valueString" : "true"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "tabbed-snapshots"
      },
      {
        "url" : "value",
        "valueString" : "true"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "i18n-default-lang"
      },
      {
        "url" : "value",
        "valueString" : "en"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    }],
    "resource" : [{
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Encounter"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Encounter-915a3cfb-2f3e-477b-8a9d-5d86c30e4929.html"
      }],
      "reference" : {
        "reference" : "Encounter/915a3cfb-2f3e-477b-8a9d-5d86c30e4929"
      },
      "name" : "A closed inpatient encounter",
      "description" : "Encounter happened on a surgery department on a hospital",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-encounter"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Practitioner"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Practitioner-AbrahamLaege.html"
      }],
      "reference" : {
        "reference" : "Practitioner/AbrahamLaege"
      },
      "name" : "AbrahamLæge",
      "description" : "Eksempel på lægen Abraham fra akutsygeplejen",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-practitioner"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Patient"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Patient-AliJensen.html"
      }],
      "reference" : {
        "reference" : "Patient/AliJensen"
      },
      "name" : "Ali Test Jensen - søn af Anders",
      "description" : "Ali Test Jensen - Søn af Anders Jensen",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-patient"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Location"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Location-ambulance.html"
      }],
      "reference" : {
        "reference" : "Location/ambulance"
      },
      "name" : "ambulance",
      "description" : "Ambulance provided by Acme Corp",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-location"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Encounter"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Encounter-0c5e4905-5c2e-4254-8837-770c3724cd13.html"
      }],
      "reference" : {
        "reference" : "Encounter/0c5e4905-5c2e-4254-8837-770c3724cd13"
      },
      "name" : "An open-ended (ongoing) inpatient encounter",
      "description" : "Encounter is happening on a surgery department on a hospital",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-encounter"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "RelatedPerson"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "RelatedPerson-AndersRelatedToAli.html"
      }],
      "reference" : {
        "reference" : "RelatedPerson/AndersRelatedToAli"
      },
      "name" : "Anders som far til Ali",
      "description" : "Anders er far til Ali",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-related-person"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Patient"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Patient-AndersJensen.html"
      }],
      "reference" : {
        "reference" : "Patient/AndersJensen"
      },
      "name" : "Anders Test Jensen - far til Ali",
      "description" : "Anders Test Jensen - Far til Ali Jensen",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-patient"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "DocumentReference"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "DocumentReference-94e65db8-2f0c-4a2c-a7c9-06a160d59a12.html"
      }],
      "reference" : {
        "reference" : "DocumentReference/94e65db8-2f0c-4a2c-a7c9-06a160d59a12"
      },
      "name" : "APD-DK DocumentReference instance of DkCoreMinimalDocumentReference.",
      "description" : "APD-DK DocumentReference instance of DkCoreMinimalDocumentReference, containing relevant metadata",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-minimaldocumentreference"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Patient"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Patient-AyaBerggren.html"
      }],
      "reference" : {
        "reference" : "Patient/AyaBerggren"
      },
      "name" : "Aya Test Berggren - datter af Kirsten",
      "description" : "Aya Test Berggren - Datter af Kirsten Berggren",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-patient"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Group"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Group-BerggrenFamily.html"
      }],
      "reference" : {
        "reference" : "Group/BerggrenFamily"
      },
      "name" : "Berggren familien",
      "description" : "Familiegruppe: Nancy Ann Berggren med far Åge, bror Bruno, børn Max, Ruddi, Kirsten, Brita og børnebørn Pia, Gitte, Lars, Rikke, Aya",
      "exampleBoolean" : true
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Patient"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Patient-BoVestergaard.html"
      }],
      "reference" : {
        "reference" : "Patient/BoVestergaard"
      },
      "name" : "Bo Test Vestergaard",
      "description" : "Bo Test Vestergaard - testpatient",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-patient"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Patient"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Patient-BritaBerggren.html"
      }],
      "reference" : {
        "reference" : "Patient/BritaBerggren"
      },
      "name" : "Brita Test Berggren - datter af Nancy",
      "description" : "Brita Test Berggren - Datter af Nancy. Værge: Nancy",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-patient"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "RelatedPerson"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "RelatedPerson-BrunoRelatedToNancy.html"
      }],
      "reference" : {
        "reference" : "RelatedPerson/BrunoRelatedToNancy"
      },
      "name" : "Bruno som bror til Nancy",
      "description" : "Bruno er bror til Nancy",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-related-person"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Patient"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Patient-Bruno.html"
      }],
      "reference" : {
        "reference" : "Patient/Bruno"
      },
      "name" : "Bruno Test Elmer - bror til Nancy",
      "description" : "Bruno Test Elmer - Bror til Nancy",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-patient"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:extension"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-dk-core-care-provider.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/dk-core-care-provider"
      },
      "name" : "CareProvider",
      "description" : "The organization (facility) responsible for the care of the patient during this encounter",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Organization"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Organization-CenterForDiabetes.html"
      }],
      "reference" : {
        "reference" : "Organization/CenterForDiabetes"
      },
      "name" : "Center for Diabetes",
      "description" : "Center for Diabetes",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-organization"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Organization"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Organization-CenterForDiabetesTeamDiabetes.html"
      }],
      "reference" : {
        "reference" : "Organization/CenterForDiabetesTeamDiabetes"
      },
      "name" : "Center for Diabetes Team Diabetes",
      "description" : "Center for Diabetes Team Diabetes",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-organization"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Organization"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Organization-CenterForDiabetesTeamHjerte.html"
      }],
      "reference" : {
        "reference" : "Organization/CenterForDiabetesTeamHjerte"
      },
      "name" : "Center for Diabetes Team Hjerte",
      "description" : "Center for Diabetes Team Hjerte",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-organization"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Organization"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Organization-CenterForDiabetesTeamKvalitet.html"
      }],
      "reference" : {
        "reference" : "Organization/CenterForDiabetesTeamKvalitet"
      },
      "name" : "Center for Diabetes Team Kvalitet",
      "description" : "Center for Diabetes Team Kvalitet",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-organization"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Immunization"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Immunization-ChildImmunizationDiTeKiPolHib1.html"
      }],
      "reference" : {
        "reference" : "Immunization/ChildImmunizationDiTeKiPolHib1"
      },
      "name" : "Child's DiTeKiPol-Hib vaccination, 3 months (dose 1)",
      "description" : "Dose 1 of DiTeKiPol-Hib in the childhood vaccination programme, given at 3 months. Referenced from the programme CarePlan.",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-immunization"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Immunization"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Immunization-ChildImmunizationDiTeKiPolHib2.html"
      }],
      "reference" : {
        "reference" : "Immunization/ChildImmunizationDiTeKiPolHib2"
      },
      "name" : "Child's DiTeKiPol-Hib vaccination, 5 months (dose 2)",
      "description" : "Dose 2 of DiTeKiPol-Hib in the childhood vaccination programme, given at 5 months. Referenced from the programme CarePlan.",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-immunization"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Immunization"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Immunization-ChildImmunizationPneumococcal1.html"
      }],
      "reference" : {
        "reference" : "Immunization/ChildImmunizationPneumococcal1"
      },
      "name" : "Child's pneumococcal vaccination, 3 months (dose 1)",
      "description" : "Dose 1 of the pneumococcal conjugate vaccine in the childhood vaccination programme, given at 3 months. Referenced from the programme CarePlan.",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-immunization"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Immunization"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Immunization-ChildImmunizationPneumococcal2.html"
      }],
      "reference" : {
        "reference" : "Immunization/ChildImmunizationPneumococcal2"
      },
      "name" : "Child's pneumococcal vaccination, 5 months (dose 2)",
      "description" : "Dose 2 of the pneumococcal conjugate vaccine in the childhood vaccination programme, given at 5 months. Referenced from the programme CarePlan.",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-immunization"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CarePlan"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CarePlan-ChildhoodVaccinationProgramme.html"
      }],
      "reference" : {
        "reference" : "CarePlan/ChildhoodVaccinationProgramme"
      },
      "name" : "Childhood vaccination programme for an infant",
      "description" : "One plan for the whole Danish childhood vaccination programme (3, 5, 12 and 15 months, 4, 5 and 12 years). The doses already given are referenced as Immunization resources through activity.outcomeReference; the doses still to come are activities with status = scheduled, which is the basis for the reminders sent to the parents. The plan is a single programme, not one plan per dose.",
      "exampleBoolean" : true
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Observation"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Observation-CoincidentTimeStamp.0222.html"
      }],
      "reference" : {
        "reference" : "Observation/CoincidentTimeStamp.0222"
      },
      "name" : "Coincident time stamp from Poul's home blood pressure measurement",
      "description" : "A coincident time stamp observation is used to ensure and inspect the consistency\nof timelines when using battery-operated health devices having their own clock that may\nor may not be synchronized to local time - and may even travel with their owner across\ntime zones.",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-observation"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:extension"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-ConditionLastAssertedDate.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/ConditionLastAssertedDate"
      },
      "name" : "ConditionLastAssertedDate",
      "description" : "Extension for the last date a Condition-instance was confirmed valid in its current state. E.g. with its current clinical- and verification status, stage and severity. Typically the last performed follow-up",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Patient"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Patient-CaesarOestergaard.html"
      }],
      "reference" : {
        "reference" : "Patient/CaesarOestergaard"
      },
      "name" : "Cæsar Test Østergård - markeret som afdød",
      "description" : "Cæsar Test Østergård - Markeret som 'Afdød' på nspop DTG service",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-patient"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:complex-type"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-dk-core-cvr-identifier.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/dk-core-cvr-identifier"
      },
      "name" : "Danish Central Business Register (CVR) Identifier",
      "description" : "Identifier holding a danish [CVR](https://datacvr.virk.dk/data/) number.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:complex-type"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-dk-core-cpr-identifier.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/dk-core-cpr-identifier"
      },
      "name" : "Danish Central Person Register (CPR) Identifier",
      "description" : "This structure holds the danish [CPR](https://cpr.dk/) identifier",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:resource"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-dk-core-basic-observation.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/dk-core-basic-observation"
      },
      "name" : "Danish Core Basic Observation Profile",
      "description" : "HL7 Denmark core profile for basic observations, which is a profiling of DkCoreObservation.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:resource"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-dk-core-condition.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/dk-core-condition"
      },
      "name" : "Danish Core Condition Profile",
      "description" : "HL7 Denmark core profile for professionally asserted conditions, as specified by danish health and social care organizations",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:resource"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-dk-core-diagnostic-report.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/dk-core-diagnostic-report"
      },
      "name" : "Danish Core Diagnostic Report Profile",
      "description" : "HL7 Denmark profile for diagnostic reports.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:resource"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-dk-core-encounter.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/dk-core-encounter"
      },
      "name" : "Danish Core Encounter Profile",
      "description" : "HL7 Denmark core profile for an encounter",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:resource"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-dk-core-endpoint.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/dk-core-endpoint"
      },
      "name" : "Danish Core Endpoint Profile",
      "description" : "HL7 Denmark core profile for an endpoint of a danish health organization. Carries the GLN ([DA] EAN-nummer / lokationsnummer), which identifies a point of communication rather than the organization itself.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:resource"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-dk-core-immunization.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/dk-core-immunization"
      },
      "name" : "Danish Core Immunization Profile",
      "description" : "HL7 Denmark core profile for an administered vaccination, aligned with Det Danske Vaccinationsregister (DDV)",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:resource"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-dk-core-location.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/dk-core-location"
      },
      "name" : "Danish Core Location Profile",
      "description" : "HL7 Denmark core profile for locations",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:resource"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-dk-core-minimaldocumentreference.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/dk-core-minimaldocumentreference"
      },
      "name" : "Danish Core Minimal DocumentReference Profile",
      "description" : "HL7 Denmark core profile for a Minimal DocumentReference inherited from IHE MHD Minimal DocumentReference",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:extension"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-dk-core-municipalityCodes.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/dk-core-municipalityCodes"
      },
      "name" : "Danish Core Municipality codes",
      "description" : "Identifier holding the official identifier for a danish municipality",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:resource"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-dk-core-observation.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/dk-core-observation"
      },
      "name" : "Danish Core Observation Profile",
      "description" : "HL7 Denmark core profile for observations",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:resource"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-dk-core-organization.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/dk-core-organization"
      },
      "name" : "Danish Core Organization Profile",
      "description" : "HL7 Denmark core profile for a danish health organization",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:resource"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-dk-core-patient.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/dk-core-patient"
      },
      "name" : "Danish Core Patient Profile",
      "description" : "HL7 Denmark core profile for a patient",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:resource"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-dk-core-person-servicerequest.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/dk-core-person-servicerequest"
      },
      "name" : "Danish Core Person ServiceRequest Profile",
      "description" : "HL7 Denmark core profile for requesting a service, such as diagnostic investigations, nursing services, treatments, and more for a Patient.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:resource"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-dk-core-practitioner.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/dk-core-practitioner"
      },
      "name" : "Danish Core Practitioner Profile",
      "description" : "HL7 Denmark core profile for health professionals and other actors relevant in citizen and patient pathways",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:resource"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-dk-core-practitioner-role.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/dk-core-practitioner-role"
      },
      "name" : "Danish Core PractitionerRole Profile",
      "description" : "HL7 Denmark core profile for health professional roles",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:extension"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-dk-core-RegionalSubDivisionCodes.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/dk-core-RegionalSubDivisionCodes"
      },
      "name" : "Danish Core Regional Sub Division Codes Extension",
      "description" : "Identifier holding the official organization identifier for a danish region",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:resource"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-dk-core-related-person.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/dk-core-related-person"
      },
      "name" : "Danish Core Related Person Profile",
      "description" : "HL7 Denmark core profile for a related person",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:complex-type"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-dk-core-authorization-identifier.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/dk-core-authorization-identifier"
      },
      "name" : "Danish Health Professionals Authorization Identifier",
      "description" : "Identifier holding the official [authorization identifier](https://en.stps.dk/en/health-professionals-and-authorities/online-register-registered-health-professionals/) for a practitioner.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:resource"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-ipa-dk-core-condition.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/ipa-dk-core-condition"
      },
      "name" : "Danish IPA Core Condition Profile",
      "description" : "HL7 Denmark core profile for IPA and DK Core compliant conditions",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:resource"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-ipa-dk-core-observation.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/ipa-dk-core-observation"
      },
      "name" : "Danish IPA Core Observation Profile",
      "description" : "HL7 Denmark core profile for IPA and DK Core compliant observations",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:resource"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-ipa-dk-core-patient.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/ipa-dk-core-patient"
      },
      "name" : "Danish IPA Core Patient Profile",
      "description" : "HL7 Denmark core profile for IPA and DK Core compliant patients",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:resource"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-ipa-dk-core-practitioner.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/ipa-dk-core-practitioner"
      },
      "name" : "Danish IPA Core Practitioner Profile",
      "description" : "HL7 Denmark core profile for IPA and DK Core compliant practitioners",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:resource"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-ipa-dk-core-practitionerrole.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/ipa-dk-core-practitionerrole"
      },
      "name" : "Danish IPA Core PractitionerRole Profile",
      "description" : "HL7 Denmark core profile for IPA and DK Core compliant practitionerroles",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:complex-type"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-dk-core-d-ecpr-identifier.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/dk-core-d-ecpr-identifier"
      },
      "name" : "Decentralised eCPR, called D-eCPR",
      "description" : "This strucure holds the danish [D-eCPR](https://www.nspop.dk/pages/viewpage.action?pageId=226757583#eCPRFormater(XeCPRogDeCPR)-Formatetfordecentraleerstatningspersonnumre-D-eCPR) identifier, which is often used by the Danish regions.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CodeSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CodeSystem-address-type-dk-supplement.html"
      }],
      "reference" : {
        "reference" : "CodeSystem/address-type-dk-supplement"
      },
      "name" : "DK Address Type Supplement",
      "description" : "The type of an address (physical / postal)",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CodeSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CodeSystem-address-use-dk-supplement.html"
      }],
      "reference" : {
        "reference" : "CodeSystem/address-use-dk-supplement"
      },
      "name" : "DK Address Use Supplement",
      "description" : "The use of an address",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CodeSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CodeSystem-administrative-gender-supplement.html"
      }],
      "reference" : {
        "reference" : "CodeSystem/administrative-gender-supplement"
      },
      "name" : "DK Administrative Gender Supplement",
      "description" : "CodeSystem supplement with danish translations for administrative gender",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CodeSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CodeSystem-care-team-status-dk-supplement.html"
      }],
      "reference" : {
        "reference" : "CodeSystem/care-team-status-dk-supplement"
      },
      "name" : "DK CareTeam Status Supplement",
      "description" : "Indicates the status of the care team.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "NamingSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "NamingSystem-cvr.html"
      }],
      "reference" : {
        "reference" : "NamingSystem/cvr"
      },
      "name" : "DK Central Business Register (CVR)",
      "description" : "The Central Business Register (CVR) is the state's master register for business information. The register contains information about all Danish businesses, including their name, address, industry code, and other relevant details. The CVR is maintained by the Danish Business Authority (Erhvervsstyrelsen) and is used for various purposes, including taxation, business registration, and statistical analysis.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "NamingSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "NamingSystem-sor.html"
      }],
      "reference" : {
        "reference" : "NamingSystem/sor"
      },
      "name" : "DK Central Healthcare Organization Registry (SOR)",
      "description" : "SOR is provided by the Danish Health Data Authority under the Danish Ministry of Health. The register holds organizations within the Danish health sector, their geographical and virtual addresses as well as codes for their identification and for EDI-communication. Danish Health Data Authority is responsible for issuing and publishing codes to identify organizations across health care sectors and related public and private services. SOR includes organizational data on hospitals, the primary care sector (physiotherapists, general practitioners, dentists etc.) and municipal health service organizations as well as non-health care organizations that need to be able to receive data from the former.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "NamingSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "NamingSystem-cpr.html"
      }],
      "reference" : {
        "reference" : "NamingSystem/cpr"
      },
      "name" : "DK Central Person Registry (CPR)",
      "description" : "The Danish civil registration system (\"CPR\") encompasses basic personal data about anyone with a civil registration number. A civil registration number shall be allocated to anyone who: 1) is registered in the national register in Denmark on the grounds of birth or relocation from abroad; 2) is included under Arbejdsmarkedets TillægsPension (ATP); 3) according to the tax authorities, is required to have a civil registration number for the purpose of tax processing in Denmark.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "ValueSet"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "ValueSet-dk-core-servicerequest-codes.html"
      }],
      "reference" : {
        "reference" : "ValueSet/dk-core-servicerequest-codes"
      },
      "name" : "DK codes for ServiceRequest",
      "description" : "Value set used to describe Danish healthcare services",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CodeSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CodeSystem-consent-state-codes-dk-supplement.html"
      }],
      "reference" : {
        "reference" : "CodeSystem/consent-state-codes-dk-supplement"
      },
      "name" : "DK Consent State Supplement",
      "description" : "Indicates the state of the consent",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "ValueSet"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "ValueSet-dk-core-address-type.html"
      }],
      "reference" : {
        "reference" : "ValueSet/dk-core-address-type"
      },
      "name" : "DK Core Address Type",
      "description" : "FHIR address-type value set with the Danish designation supplement applied.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "ValueSet"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "ValueSet-dk-core-address-use.html"
      }],
      "reference" : {
        "reference" : "ValueSet/dk-core-address-use"
      },
      "name" : "DK Core Address Use",
      "description" : "FHIR address-use value set with the Danish designation supplement applied.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "ValueSet"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "ValueSet-dk-core-administrative-gender.html"
      }],
      "reference" : {
        "reference" : "ValueSet/dk-core-administrative-gender"
      },
      "name" : "DK Core Administrative Gender",
      "description" : "FHIR administrative-gender value set with the Danish designation supplement applied.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "ValueSet"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "ValueSet-dk-core-care-team-status.html"
      }],
      "reference" : {
        "reference" : "ValueSet/dk-core-care-team-status"
      },
      "name" : "DK Core Care Team Status",
      "description" : "FHIR care-team-status value set with the Danish designation supplement applied.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "ValueSet"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "ValueSet-dk-core-consent-state-codes.html"
      }],
      "reference" : {
        "reference" : "ValueSet/dk-core-consent-state-codes"
      },
      "name" : "DK Core Consent State Codes",
      "description" : "FHIR consent-state-codes value set with the Danish designation supplement applied.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "ValueSet"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "ValueSet-dk-core-days-of-week.html"
      }],
      "reference" : {
        "reference" : "ValueSet/dk-core-days-of-week"
      },
      "name" : "DK Core Days Of Week",
      "description" : "FHIR days-of-week value set with the Danish designation supplement applied.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "ValueSet"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "ValueSet-dk-core-diagnosis-codes.html"
      }],
      "reference" : {
        "reference" : "ValueSet/dk-core-diagnosis-codes"
      },
      "name" : "DK Core Diagnosis Codes",
      "description" : "Diagnosis codes usable in Denmark: international ICD-10 together with the Danish SKS-specific deviations and extensions to ICD-10 (codes that are not part of plain ICD-10). Excludes the non-codable ICD-10 grouping concepts (chapters and blocks).",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "ValueSet"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "ValueSet-dk-core-document-event-codes.html"
      }],
      "reference" : {
        "reference" : "ValueSet/dk-core-document-event-codes"
      },
      "name" : "DK Core Document Event Codes",
      "description" : "SKS 'Forløbselement label' codes (the ALAL hierarchy) identifying the clinical area / care pathway a document relates to, for use in DocumentReference.context.event.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "ValueSet"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "ValueSet-dk-core-episode-of-care-status.html"
      }],
      "reference" : {
        "reference" : "ValueSet/dk-core-episode-of-care-status"
      },
      "name" : "DK Core Episode Of Care Status",
      "description" : "FHIR episode-of-care-status value set with the Danish designation supplement applied.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "ValueSet"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "ValueSet-dk-core-icpc2-codes.html"
      }],
      "reference" : {
        "reference" : "ValueSet/dk-core-icpc2-codes"
      },
      "name" : "DK Core ICPC-2 Codes",
      "description" : "All codes from ICPC-2 (International Classification of Primary Care, second edition), used to code conditions and reasons for contact in primary care. ICPC-2 is copyright WONCA; this value set only references the code system and does not redistribute its content.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "ValueSet"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "ValueSet-dk-core-IEEEBasicObservation.html"
      }],
      "reference" : {
        "reference" : "ValueSet/dk-core-IEEEBasicObservation"
      },
      "name" : "Dk Core IEEE Basic Observation",
      "description" : "IEEE MDC codes for Basic Observations usable in Denmark",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "ValueSet"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "ValueSet-dk-core-LoincLabStudyTypes.html"
      }],
      "reference" : {
        "reference" : "ValueSet/dk-core-LoincLabStudyTypes"
      },
      "name" : "DK Core Laboratory study types",
      "description" : "LOINC codes describing laboratory study types that are consistent with European use in EHDS.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "ValueSet"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "ValueSet-dk-core-LoincBasicObservation.html"
      }],
      "reference" : {
        "reference" : "ValueSet/dk-core-LoincBasicObservation"
      },
      "name" : "DK Core LOINC Basic Observations",
      "description" : "LOINC codes describing Basic Observations usable in Denmark.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "ValueSet"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "ValueSet-dk-core-LoincDiagnosticDocumentTypes.html"
      }],
      "reference" : {
        "reference" : "ValueSet/dk-core-LoincDiagnosticDocumentTypes"
      },
      "name" : "DK Core LOINC Diagnostic Document Types",
      "description" : "LOINC codes describing diagnostic documents that may be used for common Danish use cases.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "ValueSet"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "ValueSet-dk-marital-status.html"
      }],
      "reference" : {
        "reference" : "ValueSet/dk-marital-status"
      },
      "name" : "DK Core Marital Status",
      "description" : "This value set defines the set of codes that can be used to indicate the marital status of a person in Denmark.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "ValueSet"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "ValueSet-dk-core-NPUBasicObservation.html"
      }],
      "reference" : {
        "reference" : "ValueSet/dk-core-NPUBasicObservation"
      },
      "name" : "DK Core NPU Basic Observation",
      "description" : "NPU codes for Basic Observations usable in Denmark",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "ValueSet"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "ValueSet-dk-core-publication-status.html"
      }],
      "reference" : {
        "reference" : "ValueSet/dk-core-publication-status"
      },
      "name" : "DK Core Publication Status",
      "description" : "FHIR publication-status value set with the Danish designation supplement applied.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "ValueSet"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "ValueSet-dk-core-request-status.html"
      }],
      "reference" : {
        "reference" : "ValueSet/dk-core-request-status"
      },
      "name" : "DK Core Request Status",
      "description" : "FHIR request-status value set with the Danish designation supplement applied.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "ValueSet"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "ValueSet-dk-core-sks-observation-codes.html"
      }],
      "reference" : {
        "reference" : "ValueSet/dk-core-sks-observation-codes"
      },
      "name" : "DK Core SKS Observation Codes",
      "description" : "SKS codes usable as observation/investigation codes: the procedure (pro), investigation (und) and result (res) registers of the Danish SKS classification. Diagnosis (dia) and ATC registers are deliberately excluded.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "ValueSet"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "ValueSet-dk-core-SCTBasicObservation.html"
      }],
      "reference" : {
        "reference" : "ValueSet/dk-core-SCTBasicObservation"
      },
      "name" : "DK Core SNOMED CT Basic Observation",
      "description" : "SNOMED CT codes for Basic Observations usable in Denmark",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "ValueSet"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "ValueSet-dk-core-UCUM-BasicUnits.html"
      }],
      "reference" : {
        "reference" : "ValueSet/dk-core-UCUM-BasicUnits"
      },
      "name" : "DK Core UCUM Basic Units",
      "description" : "UCUM codes to represent units for basic Observations usable in Denmark",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Organization"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Organization-dk-core-organization-1.html"
      }],
      "reference" : {
        "reference" : "Organization/dk-core-organization-1"
      },
      "name" : "DK CVR Organization instance of DkCoreOrganization",
      "description" : "Sample of DK organization",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-organization"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "ValueSet"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "ValueSet-DkCoreDeCPRValueSet.html"
      }],
      "reference" : {
        "reference" : "ValueSet/DkCoreDeCPRValueSet"
      },
      "name" : "DK D-eCPR OID values",
      "description" : "DK D-eCPR OID values",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CodeSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CodeSystem-days-of-week-dk-supplement.html"
      }],
      "reference" : {
        "reference" : "CodeSystem/days-of-week-dk-supplement"
      },
      "name" : "DK Days Of Week Supplement",
      "description" : "The days of the week.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CodeSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CodeSystem-dk-core-d-ecpr-codes.html"
      }],
      "reference" : {
        "reference" : "CodeSystem/dk-core-d-ecpr-codes"
      },
      "name" : "DK Decentralised eCPR Systems",
      "description" : "DK",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CodeSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CodeSystem-episode-of-care-status-dk-supplement.html"
      }],
      "reference" : {
        "reference" : "CodeSystem/episode-of-care-status-dk-supplement"
      },
      "name" : "DK Episode Of Care Status Supplement",
      "description" : "The status of the episode of care.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "ValueSet"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "ValueSet-extended-patient-contactrelationship.html"
      }],
      "reference" : {
        "reference" : "ValueSet/extended-patient-contactrelationship"
      },
      "name" : "DK Extended Patient Contact Relationship",
      "description" : "DK Extended Patient Contact Relationship",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CodeSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CodeSystem-dk-core-municipality-codes-greenland.html"
      }],
      "reference" : {
        "reference" : "CodeSystem/dk-core-municipality-codes-greenland"
      },
      "name" : "DK Greenland Municipality Codes",
      "description" : "Greenland municipality codes as defined by https://www.iso.org/obp/ui/#iso:code:3166:GL and https://cpr.dk/cpr-systemet/kommunesammenlaegninger-opdeling/groenland-2018/",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CodeSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CodeSystem-dk-marital-status.html"
      }],
      "reference" : {
        "reference" : "CodeSystem/dk-marital-status"
      },
      "name" : "DK Marital Statuses",
      "description" : "DK marital statuses",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CodeSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CodeSystem-dk-core-municipality-codes.html"
      }],
      "reference" : {
        "reference" : "CodeSystem/dk-core-municipality-codes"
      },
      "name" : "DK Municipality Code System",
      "description" : "Municipality codes as defined by https://danmarksadresser.dk/adressedata/kodelister/kommunekodeliste/ and https://sundhedsdatastyrelsen.dk/-/media/sds/filer/rammer-og-retningslinjer/patientregistrering/relaterede/kommuneklassifikation.pdf",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "ValueSet"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "ValueSet-dk-core-MunicipalityCodes.html"
      }],
      "reference" : {
        "reference" : "ValueSet/dk-core-MunicipalityCodes"
      },
      "name" : "DK Municipality Codes",
      "description" : "Municipality codes used in Denmark",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "ValueSet"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "ValueSet-dk-core-priority-codes.html"
      }],
      "reference" : {
        "reference" : "ValueSet/dk-core-priority-codes"
      },
      "name" : "DK priority codes",
      "description" : "DK Codes for priority",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "ValueSet"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "ValueSet-dk-core-encounter-priority.html"
      }],
      "reference" : {
        "reference" : "ValueSet/dk-core-encounter-priority"
      },
      "name" : "DK priority codes for encounters",
      "description" : "Value set used for indicating priority of an encounter",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "ValueSet"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "ValueSet-DkCoreProfessionGroupValueSet.html"
      }],
      "reference" : {
        "reference" : "ValueSet/DkCoreProfessionGroupValueSet"
      },
      "name" : "DK Profession Group",
      "description" : "DK Profession Group codes",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CodeSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CodeSystem-DkCoreProfessionGroupCodes.html"
      }],
      "reference" : {
        "reference" : "CodeSystem/DkCoreProfessionGroupCodes"
      },
      "name" : "DK Profession Group Codes",
      "description" : "DK health ProfessionGroup codes as defined by https://www.retsinformation.dk/eli/lta/2024/1008, and derived from https://autregwebservice.stps.dk/autregservice.asmx/GetAllProfessionGroups",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CodeSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CodeSystem-publication-status-dk-supplement.html"
      }],
      "reference" : {
        "reference" : "CodeSystem/publication-status-dk-supplement"
      },
      "name" : "DK Publication Status Supplement",
      "description" : "The lifecycle status of a Value Set or Concept Map.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "ValueSet"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "ValueSet-dk-core-RegionalSubDivisionCodes.html"
      }],
      "reference" : {
        "reference" : "ValueSet/dk-core-RegionalSubDivisionCodes"
      },
      "name" : "DK Regional Subdivision Codes",
      "description" : "Subdivision codes (Regional codes) used in Denmark",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CodeSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CodeSystem-dk-relatedperson-relationshipcodes.html"
      }],
      "reference" : {
        "reference" : "CodeSystem/dk-relatedperson-relationshipcodes"
      },
      "name" : "DK Related Person Relationship Codes",
      "description" : "DK Related Person Relationship Codes",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "ValueSet"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "ValueSet-dk-core-RelatedPersonRelationshipTypes.html"
      }],
      "reference" : {
        "reference" : "ValueSet/dk-core-RelatedPersonRelationshipTypes"
      },
      "name" : "DK Related Person Relationship Types",
      "description" : "DK Related Person Relationship Types",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CodeSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CodeSystem-request-status-dk-supplement.html"
      }],
      "reference" : {
        "reference" : "CodeSystem/request-status-dk-supplement"
      },
      "name" : "DK Request Status Supplement",
      "description" : "Codes identifying the stage lifecycle stage of a request",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CodeSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CodeSystem-role-code-dk-supplement.html"
      }],
      "reference" : {
        "reference" : "CodeSystem/role-code-dk-supplement"
      },
      "name" : "DK Role Code Supplement",
      "description" : "CodeSystem supplement with danish translations for RoleCode",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "ValueSet"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "ValueSet-sor-organization-type.html"
      }],
      "reference" : {
        "reference" : "ValueSet/sor-organization-type"
      },
      "name" : "DK SOR Organization Type",
      "description" : "Value set used for indicating the organization type for organizations from SOR",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "ValueSet"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "ValueSet-dk-core-practice-setting-code.html"
      }],
      "reference" : {
        "reference" : "ValueSet/dk-core-practice-setting-code"
      },
      "name" : "DK SOR Practice Setting Code",
      "description" : "Values used for the document metadata attribute practiceSettingCode, which is an attribute specifying the clinical specialty where the act that resulted in the document was performed (e.g., Family Practice, Laboratory, Radiology). The value set is based on a subset of the code list from the SOR lookup table 'SOR-Kliniske specialer' (https://sor.sum.dsdn.dk/lookupdata/#clinical_speciality, accessable on Sundhedsdatanettet (SDN)), which is based on SNOMED CT codes.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "ValueSet"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "ValueSet-dk-core-practice-setting-exclude-lab-code.html"
      }],
      "reference" : {
        "reference" : "ValueSet/dk-core-practice-setting-exclude-lab-code"
      },
      "name" : "DK SOR Practice Setting Code excluding laboratory codes",
      "description" : "Values used for Practice Setting, as described in the SOR registry. This list excludes Laboratory Specialties .",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "ValueSet"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "ValueSet-dk-core-TechniquesSCTCodes.html"
      }],
      "reference" : {
        "reference" : "ValueSet/dk-core-TechniquesSCTCodes"
      },
      "name" : "DK TechniquesSCTCodes",
      "description" : "SNOMED CT Codes for the technique used when obtaining an observation",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CodeSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CodeSystem-v2-0131-supplement.html"
      }],
      "reference" : {
        "reference" : "CodeSystem/v2-0131-supplement"
      },
      "name" : "DK v2 Contact Role Supplement",
      "description" : "CodeSystem supplement with danish translations for Contact Role",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "ValueSet"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "ValueSet-dk-core-vaccine-atc-codes.html"
      }],
      "reference" : {
        "reference" : "ValueSet/dk-core-vaccine-atc-codes"
      },
      "name" : "DK Vaccine ATC Codes",
      "description" : "WHO ATC codes for vaccines, being the codes that descend from J07, which is the root supertype concept for vaccines in the ATC classification.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Patient"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Patient-DrengLevendefodt2016.html"
      }],
      "reference" : {
        "reference" : "Patient/DrengLevendefodt2016"
      },
      "name" : "Dreng Test Levendefødt (2016) - tvilling",
      "description" : "Dreng Test Levendefødt født 2016 - Tvilling",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-patient"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Patient"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Patient-DrengLevendefodt2024.html"
      }],
      "reference" : {
        "reference" : "Patient/DrengLevendefodt2024"
      },
      "name" : "Dreng Test Levendefødt (2024) - tvilling",
      "description" : "Dreng Test Levendefødt født 2024 - Tvilling",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-patient"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "RelatedPerson"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "RelatedPerson-EinerRelatedToEK.html"
      }],
      "reference" : {
        "reference" : "RelatedPerson/EinerRelatedToEK"
      },
      "name" : "Einer som far til EK",
      "description" : "Einer er far til EK",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-related-person"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "RelatedPerson"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "RelatedPerson-EinerRelatedToEllen.html"
      }],
      "reference" : {
        "reference" : "RelatedPerson/EinerRelatedToEllen"
      },
      "name" : "Einer som far til Ellen",
      "description" : "Einer er far til Ellen Louise",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-related-person"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "RelatedPerson"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "RelatedPerson-EinerRelatedToElse.html"
      }],
      "reference" : {
        "reference" : "RelatedPerson/EinerRelatedToElse"
      },
      "name" : "Einer som far til Else",
      "description" : "Einer er far til Else",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-related-person"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "RelatedPerson"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "RelatedPerson-EinerRelatedToMagnus.html"
      }],
      "reference" : {
        "reference" : "RelatedPerson/EinerRelatedToMagnus"
      },
      "name" : "Einer som far til Magnus",
      "description" : "Einer er far til Magnus",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-related-person"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "RelatedPerson"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "RelatedPerson-EinerRelatedToRasmus.html"
      }],
      "reference" : {
        "reference" : "RelatedPerson/EinerRelatedToRasmus"
      },
      "name" : "Einer som far til Rasmus",
      "description" : "Einer er far til Rasmus",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-related-person"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Patient"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Patient-Einer.html"
      }],
      "reference" : {
        "reference" : "Patient/Einer"
      },
      "name" : "Einer Test Lauridsen - far i Lauridsen familien",
      "description" : "Einer Test Lauridsen - Gift med Lonni. Tvillinger Magnus & Rasmus, Trillinger Else & Ellen & EK",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-patient"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Patient"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Patient-EK.html"
      }],
      "reference" : {
        "reference" : "Patient/EK"
      },
      "name" : "EK Test Lauridsen - trilling med Ellen & Else",
      "description" : "EK Test Lauridsen - Søn af Lonni & Einer Lauridsen. Trilling med Ellen & Else",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-patient"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Patient"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Patient-EllenLouise.html"
      }],
      "reference" : {
        "reference" : "Patient/EllenLouise"
      },
      "name" : "Ellen Louise Test Lauridsen - trilling med EK & Else",
      "description" : "Ellen Louise Test Lauridsen - Datter af Lonni & Einer Lauridsen. Trilling med EK & Else",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-patient"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Condition"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Condition-ElseHypertension.html"
      }],
      "reference" : {
        "reference" : "Condition/ElseHypertension"
      },
      "name" : "Else essentiel hypertension (ICD-10)",
      "description" : "Else, forhøjet blodtryk. Viser hvordan en diagnose udtrykkes med en almindelig international ICD-10-kode i ICD10Diagnosis-slicet.",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-condition"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Condition"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Condition-ElseGraviditet.html"
      }],
      "reference" : {
        "reference" : "Condition/ElseGraviditet"
      },
      "name" : "Else Graviditet",
      "description" : "Else Graviditet, tilstandskode som indberettes ifm Elses ambulante forløb (fx jordemoder), og ved eventuel indlæggelse i graviditeten",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-condition"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Condition"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Condition-ElseSalmonellaArthritis.html"
      }],
      "reference" : {
        "reference" : "Condition/ElseSalmonellaArthritis"
      },
      "name" : "Else salmonella-artritis (dansk ICD-10-udvidelse)",
      "description" : "Else, salmonella-artritis. Viser brug af en dansk SKS-specifik ICD-10-udvidelse (icd10-danish-extensions#A02.2A) sammen med den overordnede internationale ICD-10-kode (A02.2).",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-condition"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Patient"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Patient-ElseLauridsen.html"
      }],
      "reference" : {
        "reference" : "Patient/ElseLauridsen"
      },
      "name" : "Else Test Lauridsen - trilling med EK & Ellen",
      "description" : "Else Test Lauridsen - Datter af Lonni & Einer Lauridsen. Trilling med EK & Ellen",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-patient"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Observation"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Observation-ElseBloodPressure.html"
      }],
      "reference" : {
        "reference" : "Observation/ElseBloodPressure"
      },
      "name" : "Else's blood pressure",
      "description" : "Example of a blood pressure measurement for the patient Else",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-basic-observation"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Observation"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Observation-ElseBodyTemperature.html"
      }],
      "reference" : {
        "reference" : "Observation/ElseBodyTemperature"
      },
      "name" : "Else's body temperature",
      "description" : "Example of a body temperature measurement for the patient Else",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-basic-observation"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Observation"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Observation-ElseHeartRate.html"
      }],
      "reference" : {
        "reference" : "Observation/ElseHeartRate"
      },
      "name" : "Else's heart rate",
      "description" : "Example of a heart rate measurement for the patient Else",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-basic-observation"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Observation"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Observation-ElseINR.html"
      }],
      "reference" : {
        "reference" : "Observation/ElseINR"
      },
      "name" : "Else's INR",
      "description" : "Example of an INR laboratory result for the patient Else",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-observation"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "DiagnosticReport"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "DiagnosticReport-ElseLaboratoryReport.html"
      }],
      "reference" : {
        "reference" : "DiagnosticReport/ElseLaboratoryReport"
      },
      "name" : "Else's Laboratory report using EHDS value sets",
      "description" : "An example of clinical chemistry report.",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-diagnostic-report"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Observation"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Observation-ElseConsciousness.html"
      }],
      "reference" : {
        "reference" : "Observation/ElseConsciousness"
      },
      "name" : "Else's level of consciousness",
      "description" : "Example of a level of consciousness (ACVPU) assessment for the patient Else",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-observation"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Observation"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Observation-ElseKalium.html"
      }],
      "reference" : {
        "reference" : "Observation/ElseKalium"
      },
      "name" : "Else's potassium",
      "description" : "Example of a potassium (kalium) laboratory result for the patient Else",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-observation"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Observation"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Observation-ElseRespirationRate.html"
      }],
      "reference" : {
        "reference" : "Observation/ElseRespirationRate"
      },
      "name" : "Else's respiration rate",
      "description" : "Example of a respiration rate measurement for the patient Else",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-basic-observation"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Observation"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Observation-ElseNatrium.html"
      }],
      "reference" : {
        "reference" : "Observation/ElseNatrium"
      },
      "name" : "Else's sodium",
      "description" : "Example of a sodium (natrium) laboratory result for the patient Else",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-observation"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Bundle"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Bundle-ElsesTOBS.html"
      }],
      "reference" : {
        "reference" : "Bundle/ElsesTOBS"
      },
      "name" : "Else's TOBS measurements",
      "description" : "An example of TOBS (Danish: Tidlig opsporing af begyndende sygdom), which includes level of consciousness, heart rate, respiration rate, blood pressure and temperature.",
      "exampleBoolean" : true
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "DiagnosticReport"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "DiagnosticReport-ElseHomeNursingMeasurements.html"
      }],
      "reference" : {
        "reference" : "DiagnosticReport/ElseHomeNursingMeasurements"
      },
      "name" : "Else's TOBS measurements and urin stix",
      "description" : "An example of urin stix and TOBS (Danish: Tidlig opsporing af begyndende sygdom) organized as a DiagnosticReport.",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-diagnostic-report"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Observation"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Observation-ElsesTOBSscore.html"
      }],
      "reference" : {
        "reference" : "Observation/ElsesTOBSscore"
      },
      "name" : "Else's TOBS score",
      "description" : "Example of a TOBS (early warning) score for the patient Else",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-observation"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Observation"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Observation-ElseUrinStix.html"
      }],
      "reference" : {
        "reference" : "Observation/ElseUrinStix"
      },
      "name" : "Else's urine dipstick",
      "description" : "Example of a urine dipstick result for the patient Else",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-observation"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Observation"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Observation-ElsePainVRS.html"
      }],
      "reference" : {
        "reference" : "Observation/ElsePainVRS"
      },
      "name" : "ElsePainVRS",
      "description" : "Elses smerte målt med VRS",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-observation"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Organization"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Organization-8510eec9-180b-4e9c-95b6-02fad9f853d3.html"
      }],
      "reference" : {
        "reference" : "Organization/8510eec9-180b-4e9c-95b6-02fad9f853d3"
      },
      "name" : "Example hospital department",
      "description" : "Example hospital department with the orthopedic surgery specialty",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-organization"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Endpoint"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Endpoint-OrthopedicDepartmentEndpoint.html"
      }],
      "reference" : {
        "reference" : "Endpoint/OrthopedicDepartmentEndpoint"
      },
      "name" : "Example hospital department endpoint",
      "description" : "Endpoint identified by GLN, managed by the example hospital department",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-endpoint"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Organization"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Organization-19f9ee18-7677-4caf-88fe-8f6df2f2906e.html"
      }],
      "reference" : {
        "reference" : "Organization/19f9ee18-7677-4caf-88fe-8f6df2f2906e"
      },
      "name" : "Example hospital sub-department",
      "description" : "Example hospital sub-department with the orthopedic surgery specialty",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-organization"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Patient"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Patient-Confidential.html"
      }],
      "reference" : {
        "reference" : "Patient/Confidential"
      },
      "name" : "Example of a patient with confidential address and name",
      "description" : "Example of a patient with confidential address and name",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-patient"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "RelatedPerson"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "RelatedPerson-TwoRelations.html"
      }],
      "reference" : {
        "reference" : "RelatedPerson/TwoRelations"
      },
      "name" : "Example of a related person with two relations",
      "description" : "Example of a person that has relations as both neighbor and primary caretaker",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-related-person"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Patient"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Patient-else.html"
      }],
      "reference" : {
        "reference" : "Patient/else"
      },
      "name" : "Example of a woman of childbearing age",
      "description" : "Example of a woman of childbearing age. Else is a MedCom test-patient",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-patient"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "RelatedPerson"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "RelatedPerson-Child.html"
      }],
      "reference" : {
        "reference" : "RelatedPerson/Child"
      },
      "name" : "Example of child as related person",
      "description" : "Example of child as related person",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-related-person"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Patient"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Patient-ukendt.html"
      }],
      "reference" : {
        "reference" : "Patient/ukendt"
      },
      "name" : "Example of valid patient unknown identifier registry",
      "description" : "Example of valid patient unknown identifier registry. The patient is a 'John Doe' with an Identifier from an unofficial register",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-patient"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Patient"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Patient-ukendt-D-eCPR.html"
      }],
      "reference" : {
        "reference" : "Patient/ukendt-D-eCPR"
      },
      "name" : "Example of valid patient with a D-eCPR as identifier",
      "description" : "Example of valid patient with a D-eCPR as identifier.",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-patient"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Patient"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Patient-ukendt-X-eCPR.html"
      }],
      "reference" : {
        "reference" : "Patient/ukendt-X-eCPR"
      },
      "name" : "Example of valid patient with a X-eCPR as identifier",
      "description" : "Example of valid patient with a X-eCPR as identifier.",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-patient"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Patient"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Patient-Max.html"
      }],
      "reference" : {
        "reference" : "Patient/Max"
      },
      "name" : "Example of valid patient with danish marital status",
      "description" : "Example of valid patient with danish marital status",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-patient"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Patient"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Patient-283.html"
      }],
      "reference" : {
        "reference" : "Patient/283"
      },
      "name" : "Example of valid patient with full address",
      "description" : "Example of valid patient with full address",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-patient"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Patient"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Patient-john.html"
      }],
      "reference" : {
        "reference" : "Patient/john"
      },
      "name" : "Example of valid patient with multiple names",
      "description" : "Example of valid patient with multiple names",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-patient"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Parameters"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Parameters-expParam.html"
      }],
      "reference" : {
        "reference" : "Parameters/expParam"
      },
      "name" : "expParam",
      "description" : "SNOMED CT expansion parameter",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Patient"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Patient-ChildImmunizationPatient.html"
      }],
      "reference" : {
        "reference" : "Patient/ChildImmunizationPatient"
      },
      "name" : "Fictional infant used in the childhood vaccination programme example",
      "description" : "Fictional infant (born 2026-04-15) used in the childhood vaccination programme example.",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-patient"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Patient"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Patient-GitteNancy.html"
      }],
      "reference" : {
        "reference" : "Patient/GitteNancy"
      },
      "name" : "Gitte Nancy Test Berggren - datter af Kirsten",
      "description" : "Gitte Nancy Test Berggren - Datter af Kirsten Berggren, Nancys yndlingsbarnebarn",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-patient"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:complex-type"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-dk-core-gln-identifier.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/dk-core-gln-identifier"
      },
      "name" : "GLN Identifier",
      "description" : "Identifier holding a 13 digit GLN",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Practitioner"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Practitioner-HanneSocialraadgiver.html"
      }],
      "reference" : {
        "reference" : "Practitioner/HanneSocialraadgiver"
      },
      "name" : "HanneSocialrådgiver",
      "description" : "Eksempel på socialrådgiveren Hanne",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-practitioner"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "ServiceRequest"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "ServiceRequest-HenvisningFraLageTilSygehus.html"
      }],
      "reference" : {
        "reference" : "ServiceRequest/HenvisningFraLageTilSygehus"
      },
      "name" : "Henvisning vedr. modermærkekræft",
      "description" : "Henvisning fra læge til sygehus vedr. mistanke om at John har modermærkekræft",
      "exampleBoolean" : true
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Group"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Group-JensenFamily.html"
      }],
      "reference" : {
        "reference" : "Group/JensenFamily"
      },
      "name" : "Jensen familien",
      "description" : "Familiegruppe: Anders Jensen og hans søn Ali",
      "exampleBoolean" : true
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Condition"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Condition-JohnDiabetes.html"
      }],
      "reference" : {
        "reference" : "Condition/JohnDiabetes"
      },
      "name" : "John diabetes",
      "description" : "Johns diabetes-diagnose, udskrivningsdiagnose fra hospitalet fx til brug i indberetning og epikrise",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-condition"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Condition"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Condition-JohnFracture.html"
      }],
      "reference" : {
        "reference" : "Condition/JohnFracture"
      },
      "name" : "John fraktur",
      "description" : "Johns fraktur-diagnose, udskrivningsdiagnose fra hospitalet med tillægskode. Diagnosekoden (DS721) og tillægskoden (TUL1) angives som to separate codings, ikke som den sammensatte SKS-notation DS721+TUL1.",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-condition"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Condition"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Condition-JohnMelanoma.html"
      }],
      "reference" : {
        "reference" : "Condition/JohnMelanoma"
      },
      "name" : "John mistanke om Modermærkekræft",
      "description" : "Johns mistanke om modermærkekræft i huden, kan fx bruges som henvisningsdiagnosese",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-condition"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Condition"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Condition-JohnPacemaker.html"
      }],
      "reference" : {
        "reference" : "Condition/JohnPacemaker"
      },
      "name" : "John pacemaker",
      "description" : "Johns status efter pacemakeroperation, udtrykt semantisk korrekt med fund frem for operationskode",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-condition"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Condition"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Condition-ConditionPressureUlcer.html"
      }],
      "reference" : {
        "reference" : "Condition/ConditionPressureUlcer"
      },
      "name" : "John tryksår",
      "description" : "John, tryksår, kommunal tilstand",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-condition"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Immunization"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Immunization-JohnImmunizationCitizenReported.html"
      }],
      "reference" : {
        "reference" : "Immunization/JohnImmunizationCitizenReported"
      },
      "name" : "John's citizen-reported vaccination",
      "description" : "Example DkCoreImmunization for a vaccination administered abroad and subsequently reported by the citizen. In DDV this is IsPrevious = true with VaccinationCredibility = 'Oprettet af borger', which is carried as primarySource = false together with reportOrigin - not as a free-text note. Because the citizen is the source, no performer and no batch number are available.",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-immunization"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Immunization"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Immunization-JohnImmunizationInfluvac.html"
      }],
      "reference" : {
        "reference" : "Immunization/JohnImmunizationInfluvac"
      },
      "name" : "John's Influvac vaccination",
      "description" : "Example DkCoreImmunization derived from a DDV Vaccination record for influenza (Influvac). The performer is only known as free text, so it is carried in performer.actor.display.",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-immunization"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Observation"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Observation-ObservationOxySatBasicObservationOrg.html"
      }],
      "reference" : {
        "reference" : "Observation/ObservationOxySatBasicObservationOrg"
      },
      "name" : "John's oxygen saturation measurement (Basic observation)",
      "description" : "Example of an oxygen saturation measurement for the patient John, using the basic observation profile",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-basic-observation"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Observation"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Observation-ObservationOxySatObservation.html"
      }],
      "reference" : {
        "reference" : "Observation/ObservationOxySatObservation"
      },
      "name" : "John's oxygen saturation measurement (Observation)",
      "description" : "This example suggests a way to handle the oxygen saturation case, where the original measurement\nwas reported in '%' by a device or typed in manually, and then 'translated' to the NPU system,\nwhich requires the value to be unitless.",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-observation"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Immunization"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Immunization-JohnImmunizationNegativeConsent.html"
      }],
      "reference" : {
        "reference" : "Immunization/JohnImmunizationNegativeConsent"
      },
      "name" : "John's privatmarkerede vaccination",
      "description" : "Example DkCoreImmunization for a DDV Vaccination where NegativeConsentIndicator = true. The vaccination is still effectuated (status = completed); the citizen has private-marked it, so it carries a Restricted confidentiality security label and is only visible via værdispring or consent. Private-marking does not reduce the data completeness of the record - it carries performer, lotNumber and notes on equal footing with every other registration - and the performer is here given as a structured reference rather than free text.",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-immunization"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Observation"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Observation-ObservationRespiratoryBasicObservation.html"
      }],
      "reference" : {
        "reference" : "Observation/ObservationRespiratoryBasicObservation"
      },
      "name" : "John's Respiratory rate measurement (Basic observation)",
      "description" : "A simple basic observation of a hyperventilating patient",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-basic-observation"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Patient"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Patient-JulianeJoergensen.html"
      }],
      "reference" : {
        "reference" : "Patient/JulianeJoergensen"
      },
      "name" : "Juliane Test Jørgensen",
      "description" : "Juliane Test Jørgensen - testpatient",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-patient"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Patient"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Patient-KajaHansen.html"
      }],
      "reference" : {
        "reference" : "Patient/KajaHansen"
      },
      "name" : "Kaja Test Hansen",
      "description" : "Kaja Test Hansen - testpatient",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-patient"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "RelatedPerson"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "RelatedPerson-KirstenRelatedToAya.html"
      }],
      "reference" : {
        "reference" : "RelatedPerson/KirstenRelatedToAya"
      },
      "name" : "Kirsten som mor til Aya",
      "description" : "Kirsten er mor til Aya",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-related-person"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "RelatedPerson"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "RelatedPerson-KirstenRelatedToGitte.html"
      }],
      "reference" : {
        "reference" : "RelatedPerson/KirstenRelatedToGitte"
      },
      "name" : "Kirsten som mor til Gitte",
      "description" : "Kirsten er mor til Gitte Nancy",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-related-person"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "RelatedPerson"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "RelatedPerson-KirstenRelatedToLars.html"
      }],
      "reference" : {
        "reference" : "RelatedPerson/KirstenRelatedToLars"
      },
      "name" : "Kirsten som mor til Lars",
      "description" : "Kirsten er mor til Lars",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-related-person"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "RelatedPerson"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "RelatedPerson-KirstenRelatedToPia.html"
      }],
      "reference" : {
        "reference" : "RelatedPerson/KirstenRelatedToPia"
      },
      "name" : "Kirsten som mor til Pia",
      "description" : "Kirsten er mor til Pia",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-related-person"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "RelatedPerson"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "RelatedPerson-KirstenRelatedToRikke.html"
      }],
      "reference" : {
        "reference" : "RelatedPerson/KirstenRelatedToRikke"
      },
      "name" : "Kirsten som mor til Rikke",
      "description" : "Kirsten er mor til Rikke",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-related-person"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Patient"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Patient-KirstenBerggren.html"
      }],
      "reference" : {
        "reference" : "Patient/KirstenBerggren"
      },
      "name" : "Kirsten Test Berggren - datter af Nancy",
      "description" : "Kirsten Test Berggren - Datter af Nancy. Datter Aya.",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-patient"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Patient"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Patient-KnutOdvar.html"
      }],
      "reference" : {
        "reference" : "Patient/KnutOdvar"
      },
      "name" : "Knut Odvar Test Mosebryggersen",
      "description" : "Knut Odvar Test Mosebryggersen - Søn af May June Moberg & Schwendlund Mosebryggersen",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-patient"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:complex-type"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-dk-core-kombit-org-identifier.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/dk-core-kombit-org-identifier"
      },
      "name" : "Kombit Organsation Identifier",
      "description" : "Identifier holding the organization code issued by KOMBIT",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Organization"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Organization-KliniskBiokemiHBY.html"
      }],
      "reference" : {
        "reference" : "Organization/KliniskBiokemiHBY"
      },
      "name" : "Laboratory instance of DkCoreOrganization",
      "description" : "Laboratory organization",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-organization"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Organization"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Organization-LaegerneHasserisBymidte.html"
      }],
      "reference" : {
        "reference" : "Organization/LaegerneHasserisBymidte"
      },
      "name" : "LaegerneHasserisBymidte",
      "description" : "Praktisernede læge i Hasseris, som defineret af SOR",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-organization"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Patient"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Patient-LarsBerggren.html"
      }],
      "reference" : {
        "reference" : "Patient/LarsBerggren"
      },
      "name" : "Lars Test Berggren - søn af Kirsten",
      "description" : "Lars Test Berggren - Søn af Kirsten Berggren",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-patient"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Group"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Group-LauridsenFamily.html"
      }],
      "reference" : {
        "reference" : "Group/LauridsenFamily"
      },
      "name" : "Lauridsen familien",
      "description" : "Familiegruppe: Einer og Lonni Lauridsen med deres børn - tvillingerne Magnus & Rasmus og trillingerne Else, Ellen & EK",
      "exampleBoolean" : true
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Group"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Group-LevendefodtTwins2016.html"
      }],
      "reference" : {
        "reference" : "Group/LevendefodtTwins2016"
      },
      "name" : "Levendefødt tvillinger 2016",
      "description" : "Familiegruppe: Tvillinger født 2016",
      "exampleBoolean" : true
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Group"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Group-LevendefodtTwins2024.html"
      }],
      "reference" : {
        "reference" : "Group/LevendefodtTwins2024"
      },
      "name" : "Levendefødt tvillinger 2024",
      "description" : "Familiegruppe: Tvillinger født 2024",
      "exampleBoolean" : true
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "PractitionerRole"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "PractitionerRole-AbrahamPractitionerRole.html"
      }],
      "reference" : {
        "reference" : "PractitionerRole/AbrahamPractitionerRole"
      },
      "name" : "Licensed physician in primary care",
      "description" : "This is an example of PractitionerRole profile. The example describes the service which practitioner is performing in a specific location in a specific role.",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-practitioner-role"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "RelatedPerson"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "RelatedPerson-LonniRelatedToEK.html"
      }],
      "reference" : {
        "reference" : "RelatedPerson/LonniRelatedToEK"
      },
      "name" : "Lonni som mor til EK",
      "description" : "Lonni er mor til EK",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-related-person"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "RelatedPerson"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "RelatedPerson-LonniRelatedToEllen.html"
      }],
      "reference" : {
        "reference" : "RelatedPerson/LonniRelatedToEllen"
      },
      "name" : "Lonni som mor til Ellen",
      "description" : "Lonni er mor til Ellen Louise",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-related-person"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "RelatedPerson"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "RelatedPerson-LonniRelatedToElse.html"
      }],
      "reference" : {
        "reference" : "RelatedPerson/LonniRelatedToElse"
      },
      "name" : "Lonni som mor til Else",
      "description" : "Lonni er mor til Else",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-related-person"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "RelatedPerson"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "RelatedPerson-LonniRelatedToMagnus.html"
      }],
      "reference" : {
        "reference" : "RelatedPerson/LonniRelatedToMagnus"
      },
      "name" : "Lonni som mor til Magnus",
      "description" : "Lonni er mor til Magnus",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-related-person"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "RelatedPerson"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "RelatedPerson-LonniRelatedToRasmus.html"
      }],
      "reference" : {
        "reference" : "RelatedPerson/LonniRelatedToRasmus"
      },
      "name" : "Lonni som mor til Rasmus",
      "description" : "Lonni er mor til Rasmus",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-related-person"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "RelatedPerson"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "RelatedPerson-LonniRelatedToEiner.html"
      }],
      "reference" : {
        "reference" : "RelatedPerson/LonniRelatedToEiner"
      },
      "name" : "Lonni som ægtefælle til Einer",
      "description" : "Lonni er gift med Einer",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-related-person"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Patient"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Patient-Lonni.html"
      }],
      "reference" : {
        "reference" : "Patient/Lonni"
      },
      "name" : "Lonni Test Lauridsen - mor i Lauridsen familien",
      "description" : "Lonni Test Lauridsen - Gift med Einer. Tvillinger Magnus & Rasmus, Trillinger Else & Ellen & EK",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-patient"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Patient"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Patient-Magnus.html"
      }],
      "reference" : {
        "reference" : "Patient/Magnus"
      },
      "name" : "Magnus Test Lauridsen - tvilling med Rasmus",
      "description" : "Magnus Test Lauridsen - Søn af Lonni & Einer Lauridsen. Tvilling med Rasmus",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-patient"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Patient"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Patient-MaxBerggren.html"
      }],
      "reference" : {
        "reference" : "Patient/MaxBerggren"
      },
      "name" : "Max Test Berggren - søn af Nancy",
      "description" : "Max Test Berggren - Søn af Nancy",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-patient"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Bundle"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Bundle-MaxTOKS.html"
      }],
      "reference" : {
        "reference" : "Bundle/MaxTOKS"
      },
      "name" : "Max TOKS measurements, including Glasgow Coma Scale assesment",
      "description" : "An example of TOBS (Danish: Tidlig opsporing af begyndende sygdom), which includes level of consciousness, heart rate, respiration rate, blood pressure and temperature.",
      "exampleBoolean" : true
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Observation"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Observation-MaxBloodPressure.html"
      }],
      "reference" : {
        "reference" : "Observation/MaxBloodPressure"
      },
      "name" : "Max's blood pressure",
      "description" : "Example of a blood pressure measurement for the patient Max",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-basic-observation"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Observation"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Observation-MaxBodyTemperature.html"
      }],
      "reference" : {
        "reference" : "Observation/MaxBodyTemperature"
      },
      "name" : "Max's body temperature",
      "description" : "Example of a body temperature measurement for the patient Max",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-basic-observation"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Observation"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Observation-MaxGlasgowComaScale.html"
      }],
      "reference" : {
        "reference" : "Observation/MaxGlasgowComaScale"
      },
      "name" : "Max's Glasgow Coma Scale",
      "description" : "Example of a Glasgow Coma Scale assessment for the patient Max",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-observation"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Observation"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Observation-MaxHeartRate.html"
      }],
      "reference" : {
        "reference" : "Observation/MaxHeartRate"
      },
      "name" : "Max's heart rate",
      "description" : "Example of a heart rate measurement for the patient Max",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-basic-observation"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Observation"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Observation-MaxConsciousness.html"
      }],
      "reference" : {
        "reference" : "Observation/MaxConsciousness"
      },
      "name" : "Max's level of consciousness",
      "description" : "Example of a level of consciousness (ACVPU) assessment for the patient Max",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-observation"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Observation"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Observation-MaxSaturation.html"
      }],
      "reference" : {
        "reference" : "Observation/MaxSaturation"
      },
      "name" : "Max's oxygen saturation",
      "description" : "Example of an oxygen saturation measurement for the patient Max",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-basic-observation"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Observation"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Observation-MaxRespirationRate.html"
      }],
      "reference" : {
        "reference" : "Observation/MaxRespirationRate"
      },
      "name" : "Max's respiration rate",
      "description" : "Example of a respiration rate measurement for the patient Max",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-basic-observation"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Observation"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Observation-MaxVitalSignsPanel.html"
      }],
      "reference" : {
        "reference" : "Observation/MaxVitalSignsPanel"
      },
      "name" : "Max's vital signs panel",
      "description" : "Example of a vital signs panel grouping the vital signs observations for the patient Max",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-basic-observation"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "RelatedPerson"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "RelatedPerson-MayJuneRelatedToKnut.html"
      }],
      "reference" : {
        "reference" : "RelatedPerson/MayJuneRelatedToKnut"
      },
      "name" : "May June som mor til Knut",
      "description" : "May June er mor til Knut Odvar",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-related-person"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "RelatedPerson"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "RelatedPerson-MayJuneRelatedToOdd.html"
      }],
      "reference" : {
        "reference" : "RelatedPerson/MayJuneRelatedToOdd"
      },
      "name" : "May June som mor til Odd",
      "description" : "May June er mor til Odd Haugen",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-related-person"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "RelatedPerson"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "RelatedPerson-MayJuneRelatedToSille.html"
      }],
      "reference" : {
        "reference" : "RelatedPerson/MayJuneRelatedToSille"
      },
      "name" : "May June som mor til Sille",
      "description" : "May June er mor til Sille June",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-related-person"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "RelatedPerson"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "RelatedPerson-MayJuneRelatedToSverre.html"
      }],
      "reference" : {
        "reference" : "RelatedPerson/MayJuneRelatedToSverre"
      },
      "name" : "May June som mor til Sverre",
      "description" : "May June er mor til Sverre",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-related-person"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "RelatedPerson"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "RelatedPerson-MayJuneRelatedToTorre.html"
      }],
      "reference" : {
        "reference" : "RelatedPerson/MayJuneRelatedToTorre"
      },
      "name" : "May June som mor til Torre",
      "description" : "May June er mor til Torre",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-related-person"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "RelatedPerson"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "RelatedPerson-MayJuneGuardianOfSverre.html"
      }],
      "reference" : {
        "reference" : "RelatedPerson/MayJuneGuardianOfSverre"
      },
      "name" : "May June som værge for Sverre",
      "description" : "May June er værge for Sverre",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-related-person"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "RelatedPerson"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "RelatedPerson-MayJuneGuardianOfTorre.html"
      }],
      "reference" : {
        "reference" : "RelatedPerson/MayJuneGuardianOfTorre"
      },
      "name" : "May June som værge for Torre",
      "description" : "May June er værge for Torre",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-related-person"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "RelatedPerson"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "RelatedPerson-MayJuneRelatedToSchwendlund.html"
      }],
      "reference" : {
        "reference" : "RelatedPerson/MayJuneRelatedToSchwendlund"
      },
      "name" : "May June som ægtefælle til Schwendlund",
      "description" : "May June er gift med Schwendlund",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-related-person"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Patient"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Patient-MayJune.html"
      }],
      "reference" : {
        "reference" : "Patient/MayJune"
      },
      "name" : "May June Test Moberg - mor i Mosebryggersen familien",
      "description" : "May June Test Moberg - Gift med Schwendlund Mosebryggersen. Sønnerne Odd & Knut, Datteren Sille, Tvillingerne Sverre & Torre",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-patient"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Organization"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Organization-b08997bb-4476-4dd0-84dd-2e297f809364.html"
      }],
      "reference" : {
        "reference" : "Organization/b08997bb-4476-4dd0-84dd-2e297f809364"
      },
      "name" : "MedCom Test Organization",
      "description" : "MedCom Test Organization with SOR id",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-organization"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Group"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Group-MosebryggerssenFamily.html"
      }],
      "reference" : {
        "reference" : "Group/MosebryggerssenFamily"
      },
      "name" : "Mosebryggersen familien",
      "description" : "Familiegruppe: Schwendlund og May June med deres børn - Odd, Knut, Sille og tvillingerne Sverre & Torre",
      "exampleBoolean" : true
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Patient"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Patient-MuhammedAbdul.html"
      }],
      "reference" : {
        "reference" : "Patient/MuhammedAbdul"
      },
      "name" : "Muhammed Test Abdul",
      "description" : "Muhammed Test Abdul - testpatient",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-patient"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Patient"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Patient-NancyAnn.html"
      }],
      "reference" : {
        "reference" : "Patient/NancyAnn"
      },
      "name" : "Nancy Ann Test Berggren - bedstemor i Berggren familien",
      "description" : "Nancy Ann Test Berggren - Sønnerne Max og Ruddi. Døtrene Kirsten og Britta.",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-patient"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "RelatedPerson"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "RelatedPerson-NancyRelatedToGitte.html"
      }],
      "reference" : {
        "reference" : "RelatedPerson/NancyRelatedToGitte"
      },
      "name" : "Nancy som bedstemor til Gitte",
      "description" : "Nancy er bedstemor til Gitte (Nancys yndlingsbarnebarn)",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-related-person"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "RelatedPerson"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "RelatedPerson-NancyRelatedToBrita.html"
      }],
      "reference" : {
        "reference" : "RelatedPerson/NancyRelatedToBrita"
      },
      "name" : "Nancy som mor til Brita",
      "description" : "Nancy er mor til Brita",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-related-person"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "RelatedPerson"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "RelatedPerson-NancyRelatedToKirsten.html"
      }],
      "reference" : {
        "reference" : "RelatedPerson/NancyRelatedToKirsten"
      },
      "name" : "Nancy som mor til Kirsten",
      "description" : "Nancy er mor til Kirsten",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-related-person"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "RelatedPerson"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "RelatedPerson-NancyRelatedToMax.html"
      }],
      "reference" : {
        "reference" : "RelatedPerson/NancyRelatedToMax"
      },
      "name" : "Nancy som mor til Max",
      "description" : "Nancy er mor til Max",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-related-person"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "RelatedPerson"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "RelatedPerson-NancyRelatedToRuddi.html"
      }],
      "reference" : {
        "reference" : "RelatedPerson/NancyRelatedToRuddi"
      },
      "name" : "Nancy som mor til Ruddi",
      "description" : "Nancy er mor til Ruddi",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-related-person"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "RelatedPerson"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "RelatedPerson-NancyGuardianOfBrita.html"
      }],
      "reference" : {
        "reference" : "RelatedPerson/NancyGuardianOfBrita"
      },
      "name" : "Nancy som værge for Brita",
      "description" : "Nancy er værge for Brita",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-related-person"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "RelatedPerson"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "RelatedPerson-NancyGuardianOfAage.html"
      }],
      "reference" : {
        "reference" : "RelatedPerson/NancyGuardianOfAage"
      },
      "name" : "Nancy som værge for Åge",
      "description" : "Nancy er værge for Åge",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-related-person"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:complex-type"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-dk-core-x-ecpr-identifier.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/dk-core-x-ecpr-identifier"
      },
      "name" : "National eCPR service, called X-eCPR",
      "description" : "This strucure holds the danish [X-eCPR](https://www.nspop.dk/pages/viewpage.action?pageId=226757583#eCPRFormater(XeCPRogDeCPR)-Formatetfornationaleerstatningspersonnumre-X-eCPR) identifier, maintained by the Danish Health Data Authority.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Location"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Location-neuroradiologyUnit.html"
      }],
      "reference" : {
        "reference" : "Location/neuroradiologyUnit"
      },
      "name" : "Neuroradiology unit",
      "description" : "Example of a hospital unit (neuroradiology) represented as a Location",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-location"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Patient"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Patient-NielsVendelboe.html"
      }],
      "reference" : {
        "reference" : "Patient/NielsVendelboe"
      },
      "name" : "Niels Test Vendelboe",
      "description" : "Niels Test Vendelboe - testpatient",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-patient"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:extension"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-NotFollowedAnymore.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/NotFollowedAnymore"
      },
      "name" : "NotFollowedAnymore",
      "description" : "Extension for the date where a condition lost focus in a specific clinical context",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Patient"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Patient-OddHaugen.html"
      }],
      "reference" : {
        "reference" : "Patient/OddHaugen"
      },
      "name" : "Odd Haugen Test Mosebryggersen",
      "description" : "Odd Haugen Test Mosebryggersen - Søn af May June Moberg & Schwendlund Mosebryggersen",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-patient"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Patient"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Patient-PiaBerggren.html"
      }],
      "reference" : {
        "reference" : "Patient/PiaBerggren"
      },
      "name" : "Pia Test Berggren - datter af Kirsten",
      "description" : "Pia Test Berggren - Datter af Kirsten Berggren",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-patient"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Patient"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Patient-PigeLevendefodt2016.html"
      }],
      "reference" : {
        "reference" : "Patient/PigeLevendefodt2016"
      },
      "name" : "Pige Test Levendefødt (2016) - tvilling",
      "description" : "Pige Test Levendefødt født 2016 - Tvilling",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-patient"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Patient"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Patient-PigeLevendefodt2024.html"
      }],
      "reference" : {
        "reference" : "Patient/PigeLevendefodt2024"
      },
      "name" : "Pige Test Levendefødt (2024) - tvilling",
      "description" : "Pige Test Levendefødt født 2024 - Tvilling",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-patient"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "PractitionerRole"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "PractitionerRole-PlaceholderPractitionerRole.html"
      }],
      "reference" : {
        "reference" : "PractitionerRole/PlaceholderPractitionerRole"
      },
      "name" : "Placeholder for a physician",
      "description" : "This is an example of PractitionerRole where it acts as a placeholder for an unknown person. This may be useful in several scenarios.",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-practitioner-role"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:extension"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-dk-core-planned-end-date.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/dk-core-planned-end-date"
      },
      "name" : "PlannedEndDate",
      "description" : "The planned end date/time (or discharge date) of the encounter",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:extension"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-dk-core-planned-start-date.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/dk-core-planned-start-date"
      },
      "name" : "PlannedStartDate",
      "description" : "The planned start date/time (or admission date) of the encounter",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "DocumentReference"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "DocumentReference-94e65db8-2f0c-4a2c-a7c9-06a160d59a13.html"
      }],
      "reference" : {
        "reference" : "DocumentReference/94e65db8-2f0c-4a2c-a7c9-06a160d59a13"
      },
      "name" : "PLR-DK DocumentReference instance of DkCoreMinimalDocumentReference.",
      "description" : "PLR-DK DocumentReference instance of DkCoreMinimalDocumentReference, containing relevant metadata",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-minimaldocumentreference"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Patient"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Patient-Poul.html"
      }],
      "reference" : {
        "reference" : "Patient/Poul"
      },
      "name" : "Poul Hansen",
      "description" : "A patient admitted to a remote monitoring programme, performing measurements\nat home.",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-patient"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Device"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Device-BPMonitor.C4F312FFFE53F2C9.html"
      }],
      "reference" : {
        "reference" : "Device/BPMonitor.C4F312FFFE53F2C9"
      },
      "name" : "Poul's A&D blood pressure monitor",
      "description" : "This device is Poul's personal blood pressure monitor, which he keeps in the bedroom\nof his home, and uses for daily monitoring due to his CHF condition.",
      "exampleBoolean" : true
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Device"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Device-WeightScale.606405FFFECFC604.html"
      }],
      "reference" : {
        "reference" : "Device/WeightScale.606405FFFECFC604"
      },
      "name" : "Poul's A&D weight scale",
      "description" : "This device is Poul's personal weighing scale, which he keeps in the bathroom\nof his home, and uses for daily monitoring due to his CHF condition.",
      "exampleBoolean" : true
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Observation"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Observation-Weight.Poul.230221.html"
      }],
      "reference" : {
        "reference" : "Observation/Weight.Poul.230221"
      },
      "name" : "Poul's daily weighing on Feb. 21st",
      "description" : "Poul has been instructed to perform a daily weighing in the morning. This is his\ndaily weighing from Feb. 21st 2023.",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/ipa-dk-core-observation"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Observation"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Observation-HeartRate.Poul.1974654.html"
      }],
      "reference" : {
        "reference" : "Observation/HeartRate.Poul.1974654"
      },
      "name" : "Poul's heart rate measurement",
      "description" : "Poul has been instructed to measure his blood pressure due to his CHF condition. This heart rate\nmeasurement was produced by his blood pressure monitor during one of these measurements.",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/ipa-dk-core-observation"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Bundle"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Bundle-ContinuaBundleWithDevice.html"
      }],
      "reference" : {
        "reference" : "Bundle/ContinuaBundleWithDevice"
      },
      "name" : "Poul's home blood pressure measurement",
      "description" : "This example demonstrates a DkCoreObservation _and_ Continua-compliant\nbundle containing a home blood pressure measurement uploaded to a Continua-compliant\n_\"FHIR Observation Reporting Server\"._",
      "exampleBoolean" : true
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Device"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Device-Telma.FEEDDADADEADBEEF.html"
      }],
      "reference" : {
        "reference" : "Device/Telma.FEEDDADADEADBEEF"
      },
      "name" : "Poul's remote patient monitoring app",
      "description" : "Poul has been enrolled in a Remote Patient Monitoring programme in order to monitor the\nstate of his CHF condition. This is the app he uses to report the data to his doctor.",
      "exampleBoolean" : true
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:complex-type"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-dk-core-producent-id.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/dk-core-producent-id"
      },
      "name" : "Producent Id",
      "description" : "Offical MedCom code describing the producer of lab results",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Organization"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Organization-154b8c96-a061-45bf-9ce4-1947c7c3c283.html"
      }],
      "reference" : {
        "reference" : "Organization/154b8c96-a061-45bf-9ce4-1947c7c3c283"
      },
      "name" : "Producer Test Organization",
      "description" : "Producer of Lab Results Test Organization",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-organization"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Patient"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Patient-Rasmus.html"
      }],
      "reference" : {
        "reference" : "Patient/Rasmus"
      },
      "name" : "Rasmus Test Lauridsen - tvilling med Magnus",
      "description" : "Rasmus Test Lauridsen - Søn af Lonni & Einer Lauridsen. Tvilling med Magnus",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-patient"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "ServiceRequest"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "ServiceRequest-JohnsServiceRequest.html"
      }],
      "reference" : {
        "reference" : "ServiceRequest/JohnsServiceRequest"
      },
      "name" : "Request for nursing care of John.",
      "description" : "Request for nursing care of John.",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-person-servicerequest"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "ServiceRequest"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "ServiceRequest-MaxServiceRequest.html"
      }],
      "reference" : {
        "reference" : "ServiceRequest/MaxServiceRequest"
      },
      "name" : "Request for nursing care of Max.",
      "description" : "Request for nursing care of Max.",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-person-servicerequest"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Patient"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Patient-RikkeBerggren.html"
      }],
      "reference" : {
        "reference" : "Patient/RikkeBerggren"
      },
      "name" : "Rikke Test Berggren - datter af Kirsten",
      "description" : "Rikke Test Berggren - Datter af Kirsten Berggren, Ruddi er værge for Rikke",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-patient"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "RelatedPerson"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "RelatedPerson-RuddiGuardianOfRikke.html"
      }],
      "reference" : {
        "reference" : "RelatedPerson/RuddiGuardianOfRikke"
      },
      "name" : "Ruddi som værge for Rikke",
      "description" : "Ruddi er værge for Rikke",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-related-person"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Patient"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Patient-RuddiBerggren.html"
      }],
      "reference" : {
        "reference" : "Patient/RuddiBerggren"
      },
      "name" : "Ruddi Test Berggren - søn af Nancy",
      "description" : "Ruddi Test Berggren - Søn af Nancy",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-patient"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "RelatedPerson"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "RelatedPerson-SchwendlundRelatedToKnut.html"
      }],
      "reference" : {
        "reference" : "RelatedPerson/SchwendlundRelatedToKnut"
      },
      "name" : "Schwendlund som far til Knut",
      "description" : "Schwendlund er far til Knut Odvar",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-related-person"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "RelatedPerson"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "RelatedPerson-SchwendlundRelatedToOdd.html"
      }],
      "reference" : {
        "reference" : "RelatedPerson/SchwendlundRelatedToOdd"
      },
      "name" : "Schwendlund som far til Odd",
      "description" : "Schwendlund er far til Odd Haugen",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-related-person"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "RelatedPerson"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "RelatedPerson-SchwendlundRelatedToSille.html"
      }],
      "reference" : {
        "reference" : "RelatedPerson/SchwendlundRelatedToSille"
      },
      "name" : "Schwendlund som far til Sille",
      "description" : "Schwendlund er far til Sille June",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-related-person"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "RelatedPerson"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "RelatedPerson-SchwendlundRelatedToSverre.html"
      }],
      "reference" : {
        "reference" : "RelatedPerson/SchwendlundRelatedToSverre"
      },
      "name" : "Schwendlund som far til Sverre",
      "description" : "Schwendlund er far til Sverre",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-related-person"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "RelatedPerson"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "RelatedPerson-SchwendlundRelatedToTorre.html"
      }],
      "reference" : {
        "reference" : "RelatedPerson/SchwendlundRelatedToTorre"
      },
      "name" : "Schwendlund som far til Torre",
      "description" : "Schwendlund er far til Torre",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-related-person"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Patient"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Patient-Schwendlund.html"
      }],
      "reference" : {
        "reference" : "Patient/Schwendlund"
      },
      "name" : "Schwendlund Test Mosebryggersen - far i Mosebryggersen familien",
      "description" : "Schwendlund Test Mosebryggersen - Gift med May June Moberg. Sønnerne Odd & Knut, Datteren Sille, Tvillingerne Sverre & Torre",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-patient"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CarePlan"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CarePlan-SeasonalVaccinationProgramme65Plus.html"
      }],
      "reference" : {
        "reference" : "CarePlan/SeasonalVaccinationProgramme65Plus"
      },
      "name" : "Seasonal vaccination programme for a person aged 65+",
      "description" : "The seasonal offer (influenza and COVID-19) to people aged 65 and over, implemented as one programme with a short lifetime. Influenza has been given - it references the existing JohnImmunizationInfluvac example - while COVID-19 is still offered. The two vaccines may be given at the same visit, as two separate injections. When the season ends, or the recommendation is no longer relevant, the plan is closed (status = completed or revoked), which corresponds to centrally assigned recommended vaccinations being cleaned up. The season period is illustrative.",
      "exampleBoolean" : true
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Practitioner"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Practitioner-SidselSygeplejerske.html"
      }],
      "reference" : {
        "reference" : "Practitioner/SidselSygeplejerske"
      },
      "name" : "SidselSygeplejerske",
      "description" : "Eksempel på en sygeplejerske",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-practitioner"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Patient"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Patient-SilleJune.html"
      }],
      "reference" : {
        "reference" : "Patient/SilleJune"
      },
      "name" : "Sille June Test Mosebrygersen",
      "description" : "Sille June Test Mosebrygersen - Datter af May June Moberg & Schwendlund Mosebryggersen",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-patient"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "ValueSet"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "ValueSet-dk-core-SCTLaboratorySpecialities.html"
      }],
      "reference" : {
        "reference" : "ValueSet/dk-core-SCTLaboratorySpecialities"
      },
      "name" : "SNOMED CT Laboratory Specialities",
      "description" : "SNOMED CT codes for Laboratory Specialities. Note that this is the set of accepted specialities in Europe",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:complex-type"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-dk-core-sor-identifier.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/dk-core-sor-identifier"
      },
      "name" : "SOR Identifier",
      "description" : "Identifier holding the official SOR identifier for a danish healthcare organization",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Patient"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Patient-Sverre.html"
      }],
      "reference" : {
        "reference" : "Patient/Sverre"
      },
      "name" : "Sverre Test Mosebryggersen - tvilling med Torre",
      "description" : "Sverre Test Mosebryggersen - Søn af May June Moberg & Schwendlund Mosebryggersen. Tvilling med Torre. Værge: May June",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-patient"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Patient"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Patient-Torre.html"
      }],
      "reference" : {
        "reference" : "Patient/Torre"
      },
      "name" : "Torre Test Mosebryggersen - tvilling med Sverre",
      "description" : "Torre Test Mosebryggersen - Søn af May June Moberg & Schwendlund Mosebryggersen. Tvilling med Sverre. Værge: May June",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-patient"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Organization"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Organization-8fa7df76-bec2-4fe2-9a44-750030a0eda0.html"
      }],
      "reference" : {
        "reference" : "Organization/8fa7df76-bec2-4fe2-9a44-750030a0eda0"
      },
      "name" : "XDS document bundled Author Organization",
      "description" : "Instance of a XDS document bundled  author organization",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-organization"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Practitioner"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Practitioner-42cb9200-f421-4d08-8391-7d51a2503cb4.html"
      }],
      "reference" : {
        "reference" : "Practitioner/42cb9200-f421-4d08-8391-7d51a2503cb4"
      },
      "name" : "XDS document bundled Author Person",
      "description" : "Instance of a XDS document bundled  author person",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-practitioner"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Patient"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Patient-37628912-7816-47a3-acd8-396b610be142.html"
      }],
      "reference" : {
        "reference" : "Patient/37628912-7816-47a3-acd8-396b610be142"
      },
      "name" : "XDS document bundled Source Patient",
      "description" : "Instance of a XDS document bundled  source patient",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-patient"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "RelatedPerson"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "RelatedPerson-AageRelatedToNancy.html"
      }],
      "reference" : {
        "reference" : "RelatedPerson/AageRelatedToNancy"
      },
      "name" : "Åge som far til Nancy",
      "description" : "Åge er far til Nancy",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-related-person"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Patient"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Patient-Aage.html"
      }],
      "reference" : {
        "reference" : "Patient/Aage"
      },
      "name" : "Åge Test Berggren - far til Nancy",
      "description" : "Åge Test Berggren - Far til Nancy. Værge: Nancy",
      "exampleCanonical" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-patient"
    }],
    "page" : {
      "nameUrl" : "toc.html",
      "title" : "Table of Contents",
      "generation" : "html",
      "page" : [{
        "nameUrl" : "index.html",
        "title" : "Home",
        "generation" : "markdown"
      },
      {
        "nameUrl" : "downloads.html",
        "title" : "Downloads",
        "generation" : "markdown"
      },
      {
        "nameUrl" : "extensions.html",
        "title" : "Extensions",
        "generation" : "html"
      },
      {
        "nameUrl" : "guidance.html",
        "title" : "Guidance",
        "generation" : "markdown"
      },
      {
        "nameUrl" : "profiles.html",
        "title" : "Profiles",
        "generation" : "html"
      },
      {
        "nameUrl" : "terminology.html",
        "title" : "Terminology",
        "generation" : "markdown"
      }]
    },
    "parameter" : [{
      "code" : "path-resource",
      "value" : "input/capabilities"
    },
    {
      "code" : "path-resource",
      "value" : "input/examples"
    },
    {
      "code" : "path-resource",
      "value" : "input/extensions"
    },
    {
      "code" : "path-resource",
      "value" : "input/models"
    },
    {
      "code" : "path-resource",
      "value" : "input/operations"
    },
    {
      "code" : "path-resource",
      "value" : "input/profiles"
    },
    {
      "code" : "path-resource",
      "value" : "input/resources"
    },
    {
      "code" : "path-resource",
      "value" : "input/vocabulary"
    },
    {
      "code" : "path-resource",
      "value" : "input/maps"
    },
    {
      "code" : "path-resource",
      "value" : "input/testing"
    },
    {
      "code" : "path-resource",
      "value" : "input/history"
    },
    {
      "code" : "path-resource",
      "value" : "fsh-generated/resources"
    },
    {
      "code" : "path-pages",
      "value" : "input/assets"
    },
    {
      "code" : "path-pages",
      "value" : "input/images"
    },
    {
      "code" : "path-tx-cache",
      "value" : "input-cache/txcache"
    }]
  }
}

```
