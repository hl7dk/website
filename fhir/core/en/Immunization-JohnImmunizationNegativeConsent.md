# John's privatmarkerede vaccination - HL7 FHIR Implementation Guide: DK Core v3.8.0

## Example Immunization: John's privatmarkerede vaccination

Information Source: [http://vaccinationsregister.dk/schemas/2013/12/01](http://vaccinationsregister.dk/schemas/2013/12/01)

Profile: [Danish Core Immunization Profile](StructureDefinition-dk-core-immunization.md)

Security Label: [Restricted (Details: Confidentiality code R = 'Restricted')](http://terminology.hl7.org/7.5.0/CodeSystem-v3-Confidentiality.html)

**identifier**: `http://vaccinationsregister.dk/schemas/2013/12/01/VaccinationIdentifier`/1

**status**: Completed

**vaccineCode**: Twinrix Voksen mod Hepatitis A og B

**patient**: [Johnny Male, DoB: 1960-01-02 ( urn:oid:1.2.208.176.1.2#DkCentralPersonRegistryCpr#0201609995)](Patient-john.md)

**occurrence**: 2025-09-30 14:22:07+0200

**recorded**: 2025-09-30 14:22:07+0200

**primarySource**: true

**lotNumber**: A21CB456A

### Performers

| | |
| :--- | :--- |
| - | **Actor** |
| * | [Lægerne Hasseris Bymidte (GP (general practitioner) site) (urn:oid:1.2.208.176.1.1#61741000016007)](Organization-LaegerneHasserisBymidte.md) |

**note**: 

> 

CoverageDuration: 6 months




## Resource Content

```json
{
  "resourceType" : "Immunization",
  "id" : "JohnImmunizationNegativeConsent",
  "meta" : {
    "source" : "http://vaccinationsregister.dk/schemas/2013/12/01",
    "profile" : ["http://hl7.dk/fhir/core/StructureDefinition/dk-core-immunization"],
    "security" : [{
      "system" : "http://terminology.hl7.org/CodeSystem/v3-Confidentiality",
      "code" : "R",
      "display" : "Restricted"
    }]
  },
  "identifier" : [{
    "system" : "http://vaccinationsregister.dk/schemas/2013/12/01/VaccinationIdentifier",
    "value" : "1"
  }],
  "status" : "completed",
  "vaccineCode" : {
    "coding" : [{
      "system" : "http://www.whocc.no/atc",
      "code" : "J07BC20",
      "display" : "combinations"
    }],
    "text" : "Twinrix Voksen mod Hepatitis A og B"
  },
  "patient" : {
    "reference" : "Patient/john"
  },
  "occurrenceDateTime" : "2025-09-30T14:22:07+02:00",
  "recorded" : "2025-09-30T14:22:07+02:00",
  "primarySource" : true,
  "lotNumber" : "A21CB456A",
  "performer" : [{
    "actor" : {
      "reference" : "Organization/LaegerneHasserisBymidte"
    }
  }],
  "note" : [{
    "text" : "CoverageDuration: 6 months"
  }]
}

```
