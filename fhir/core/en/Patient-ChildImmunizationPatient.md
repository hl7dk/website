# Fictional infant used in the childhood vaccination programme example - HL7 FHIR Implementation Guide: DK Core v3.8.0

## Example Patient: Fictional infant used in the childhood vaccination programme example

Profile: [Danish Core Patient Profile](StructureDefinition-dk-core-patient.md)

Sofie Berggren (official) Female, DoB: 2026-04-15 ( urn:oid:1.2.208.176.1.2#DkCentralPersonRegistryCpr#1504260005)

-------



## Resource Content

```json
{
  "resourceType" : "Patient",
  "id" : "ChildImmunizationPatient",
  "meta" : {
    "profile" : ["http://hl7.dk/fhir/core/StructureDefinition/dk-core-patient"]
  },
  "identifier" : [{
    "system" : "urn:oid:1.2.208.176.1.2",
    "value" : "1504260005"
  }],
  "name" : [{
    "use" : "official",
    "family" : "Berggren",
    "given" : ["Sofie"]
  }],
  "gender" : "female",
  "birthDate" : "2026-04-15"
}

```
