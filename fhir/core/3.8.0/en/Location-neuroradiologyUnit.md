# Neuroradiology unit - HL7 FHIR Implementation Guide: DK Core v3.8.0

## Example Location: Neuroradiology unit

Profile: [Danish Core Location Profile](StructureDefinition-dk-core-location.md)

Neuro unit (Neuroradiology unit)

-------

| | | | |
| :--- | :--- | :--- | :--- |
| Status: | Active | Mode: | Instance |
| Form: | Room | | |
| Type: | Neuroradiology unit | | |
| Contact Detail | [+4523292329](tel:+4523292329) | | |
| Managed By: | [Unnamed Organization (Health center) (urn:oid:1.2.208.176.1.1#1133201000016001)](Organization-CenterForDiabetesTeamKvalitet.md) | | |
| Part Of: | [Unnamed Location (Ambulance)](Location-ambulance.md) | | |



## Resource Content

```json
{
  "resourceType" : "Location",
  "id" : "neuroradiologyUnit",
  "meta" : {
    "profile" : ["http://hl7.dk/fhir/core/StructureDefinition/dk-core-location"]
  },
  "status" : "active",
  "name" : "Neuro unit",
  "mode" : "instance",
  "type" : [{
    "coding" : [{
      "system" : "http://terminology.hl7.org/CodeSystem/v3-RoleCode",
      "code" : "RNEU",
      "display" : "Neuroradiology unit"
    }]
  }],
  "telecom" : [{
    "system" : "phone",
    "value" : "+4523292329"
  }],
  "physicalType" : {
    "coding" : [{
      "system" : "http://terminology.hl7.org/CodeSystem/location-physical-type",
      "code" : "ro",
      "display" : "Room"
    }]
  },
  "managingOrganization" : {
    "reference" : "Organization/CenterForDiabetesTeamKvalitet"
  },
  "partOf" : {
    "reference" : "Location/ambulance"
  }
}

```
