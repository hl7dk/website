# Child's pneumococcal vaccination, 5 months (dose 2) - HL7 FHIR Implementation Guide: DK Core v3.8.0

## Example Immunization: Child's pneumococcal vaccination, 5 months (dose 2)

Information Source: [http://vaccinationsregister.dk/schemas/2013/12/01](http://vaccinationsregister.dk/schemas/2013/12/01)

Profile: [Danish Core Immunization Profile](StructureDefinition-dk-core-immunization.md)

**identifier**: `http://vaccinationsregister.dk/schemas/2013/12/01/VaccinationIdentifier`/32300000004

**status**: Completed

**vaccineCode**: Pneumokok konjugeret vaccine

**patient**: [Sofie Berggren (official) Female, DoB: 2026-04-15 ( urn:oid:1.2.208.176.1.2#DkCentralPersonRegistryCpr#1504260005)](Patient-ChildImmunizationPatient.md)

**occurrence**: 2026-09-16 09:40:00+0200

**recorded**: 2026-09-16 09:45:00+0200

**primarySource**: true

### Performers

| | |
| :--- | :--- |
| - | **Actor** |
| * | [Lægerne Hasseris Bymidte (GP (general practitioner) site) (urn:oid:1.2.208.176.1.1#61741000016007)](Organization-LaegerneHasserisBymidte.md) |

### ProtocolApplieds

| | |
| :--- | :--- |
| - | **DoseNumber[x]** |
| * | 2 |



## Resource Content

```json
{
  "resourceType" : "Immunization",
  "id" : "ChildImmunizationPneumococcal2",
  "meta" : {
    "source" : "http://vaccinationsregister.dk/schemas/2013/12/01",
    "profile" : ["http://hl7.dk/fhir/core/StructureDefinition/dk-core-immunization"]
  },
  "identifier" : [{
    "system" : "http://vaccinationsregister.dk/schemas/2013/12/01/VaccinationIdentifier",
    "value" : "32300000004"
  }],
  "status" : "completed",
  "vaccineCode" : {
    "coding" : [{
      "system" : "http://www.whocc.no/atc",
      "code" : "J07AL02",
      "display" : "pneumococcus, purified polysaccharides antigen conjugated"
    }],
    "text" : "Pneumokok konjugeret vaccine"
  },
  "patient" : {
    "reference" : "Patient/ChildImmunizationPatient"
  },
  "occurrenceDateTime" : "2026-09-16T09:40:00+02:00",
  "recorded" : "2026-09-16T09:45:00+02:00",
  "primarySource" : true,
  "performer" : [{
    "actor" : {
      "reference" : "Organization/LaegerneHasserisBymidte"
    }
  }],
  "protocolApplied" : [{
    "doseNumberPositiveInt" : 2
  }]
}

```
