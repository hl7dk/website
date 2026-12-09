# John's Influvac vaccination - HL7 FHIR Implementation Guide: DK Core v3.8.0

## Example Immunization: John's Influvac vaccination

Information Source: [http://vaccinationsregister.dk/schemas/2013/12/01](http://vaccinationsregister.dk/schemas/2013/12/01)

Profile: [Danish Core Immunization Profile](StructureDefinition-dk-core-immunization.md)

**identifier**: `http://vaccinationsregister.dk/schemas/2013/12/01/VaccinationIdentifier`/32206056656

**status**: Completed

**vaccineCode**: Influvac mod Influenza

**patient**: [Johnny Male, DoB: 1960-01-02 ( urn:oid:1.2.208.176.1.2#DkCentralPersonRegistryCpr#0201609995)](Patient-john.md)

**occurrence**: 2025-09-30 09:11:14+0200

**recorded**: 2025-09-30 09:11:14+0200

**primarySource**: true

**lotNumber**: T-036021

### Performers

| | |
| :--- | :--- |
| - | **Actor** |
| * | Danske Lægers Vaccinations Service |

**note**: 

> 

CoverageDuration: 1 year




## Resource Content

```json
{
  "resourceType" : "Immunization",
  "id" : "JohnImmunizationInfluvac",
  "meta" : {
    "source" : "http://vaccinationsregister.dk/schemas/2013/12/01",
    "profile" : ["http://hl7.dk/fhir/core/StructureDefinition/dk-core-immunization"]
  },
  "identifier" : [{
    "system" : "http://vaccinationsregister.dk/schemas/2013/12/01/VaccinationIdentifier",
    "value" : "32206056656"
  }],
  "status" : "completed",
  "vaccineCode" : {
    "coding" : [{
      "system" : "http://www.whocc.no/atc",
      "code" : "J07BB02",
      "display" : "influenza, inactivated, split virus or surface antigen"
    }],
    "text" : "Influvac mod Influenza"
  },
  "patient" : {
    "reference" : "Patient/john"
  },
  "occurrenceDateTime" : "2025-09-30T09:11:14+02:00",
  "recorded" : "2025-09-30T09:11:14+02:00",
  "primarySource" : true,
  "lotNumber" : "T-036021",
  "performer" : [{
    "actor" : {
      "display" : "Danske Lægers Vaccinations Service"
    }
  }],
  "note" : [{
    "text" : "CoverageDuration: 1 year"
  }]
}

```
