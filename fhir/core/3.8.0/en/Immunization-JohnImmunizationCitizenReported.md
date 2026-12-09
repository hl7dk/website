# John's citizen-reported vaccination - HL7 FHIR Implementation Guide: DK Core v3.8.0

## Example Immunization: John's citizen-reported vaccination

Information Source: [http://vaccinationsregister.dk/schemas/2013/12/01](http://vaccinationsregister.dk/schemas/2013/12/01)

Profile: [Danish Core Immunization Profile](StructureDefinition-dk-core-immunization.md)

**identifier**: `http://vaccinationsregister.dk/schemas/2013/12/01/VaccinationIdentifier`/32206059912

**status**: Completed

**vaccineCode**: Havrix mod Hepatitis A

**patient**: [Johnny Male, DoB: 1960-01-02 ( urn:oid:1.2.208.176.1.2#DkCentralPersonRegistryCpr#0201609995)](Patient-john.md)

**occurrence**: 2019-06-14

**recorded**: 2025-09-30 10:02:41+0200

**primarySource**: false

**reportOrigin**: Oprettet af borger



## Resource Content

```json
{
  "resourceType" : "Immunization",
  "id" : "JohnImmunizationCitizenReported",
  "meta" : {
    "source" : "http://vaccinationsregister.dk/schemas/2013/12/01",
    "profile" : ["http://hl7.dk/fhir/core/StructureDefinition/dk-core-immunization"]
  },
  "identifier" : [{
    "system" : "http://vaccinationsregister.dk/schemas/2013/12/01/VaccinationIdentifier",
    "value" : "32206059912"
  }],
  "status" : "completed",
  "vaccineCode" : {
    "coding" : [{
      "system" : "http://www.whocc.no/atc",
      "code" : "J07BC02",
      "display" : "hepatitis A, inactivated, whole virus"
    }],
    "text" : "Havrix mod Hepatitis A"
  },
  "patient" : {
    "reference" : "Patient/john"
  },
  "occurrenceDateTime" : "2019-06-14",
  "recorded" : "2025-09-30T10:02:41+02:00",
  "primarySource" : false,
  "reportOrigin" : {
    "coding" : [{
      "system" : "http://terminology.hl7.org/CodeSystem/immunization-origin",
      "code" : "recall",
      "display" : "Parent/Guardian/Patient Recall"
    }],
    "text" : "Oprettet af borger"
  }
}

```
