# Child's DiTeKiPol-Hib vaccination, 3 months (dose 1) - HL7 FHIR Implementation Guide: DK Core v3.8.0

## Example Immunization: Child's DiTeKiPol-Hib vaccination, 3 months (dose 1)

Information Source: [http://vaccinationsregister.dk/schemas/2013/12/01](http://vaccinationsregister.dk/schemas/2013/12/01)

Profile: [Danish Core Immunization Profile](StructureDefinition-dk-core-immunization.md)

**identifier**: `http://vaccinationsregister.dk/schemas/2013/12/01/VaccinationIdentifier`/32300000001

**status**: Completed

**vaccineCode**: DiTeKiPol-Hib

**patient**: [Sofie Berggren (official) Female, DoB: 2026-04-15 ( urn:oid:1.2.208.176.1.2#DkCentralPersonRegistryCpr#1504260005)](Patient-ChildImmunizationPatient.md)

**occurrence**: 2026-07-15 10:15:00+0200

**recorded**: 2026-07-15 10:20:00+0200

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
| * | 1 |



## Resource Content

```json
{
  "resourceType" : "Immunization",
  "id" : "ChildImmunizationDiTeKiPolHib1",
  "meta" : {
    "source" : "http://vaccinationsregister.dk/schemas/2013/12/01",
    "profile" : ["http://hl7.dk/fhir/core/StructureDefinition/dk-core-immunization"]
  },
  "identifier" : [{
    "system" : "http://vaccinationsregister.dk/schemas/2013/12/01/VaccinationIdentifier",
    "value" : "32300000001"
  }],
  "status" : "completed",
  "vaccineCode" : {
    "coding" : [{
      "system" : "http://www.whocc.no/atc",
      "code" : "J07CA06",
      "display" : "diphtheria-haemophilus influenzae B-pertussis-poliomyelitis-tetanus"
    }],
    "text" : "DiTeKiPol-Hib"
  },
  "patient" : {
    "reference" : "Patient/ChildImmunizationPatient"
  },
  "occurrenceDateTime" : "2026-07-15T10:15:00+02:00",
  "recorded" : "2026-07-15T10:20:00+02:00",
  "primarySource" : true,
  "performer" : [{
    "actor" : {
      "reference" : "Organization/LaegerneHasserisBymidte"
    }
  }],
  "protocolApplied" : [{
    "doseNumberPositiveInt" : 1
  }]
}

```
