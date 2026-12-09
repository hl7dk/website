# ambulance - HL7 FHIR Implementation Guide: DK Core v3.8.0

## Example Location: ambulance

Profile: [Danish Core Location Profile](StructureDefinition-dk-core-location.md)

Unnamed Location (Ambulance)

-------

| | | | |
| :--- | :--- | :--- | :--- |
| Status: | Active | Mode: | Kind |
| Form: | Vehicle | | |
| Description: | Ambulance provided by Acme Corp | | |
| Type: | Ambulance | | |
| Contact Detail | [+4523292833](tel:+4523292833) | | |
| Managed By: | [Unnamed Organization (Pharmacy) (urn:oid:1.2.208.176.1.1#12345678901)](Organization-b08997bb-4476-4dd0-84dd-2e297f809364.md) | | |



## Resource Content

```json
{
  "resourceType" : "Location",
  "id" : "ambulance",
  "meta" : {
    "profile" : ["http://hl7.dk/fhir/core/StructureDefinition/dk-core-location"]
  },
  "status" : "active",
  "description" : "Ambulance provided by Acme Corp",
  "mode" : "kind",
  "type" : [{
    "coding" : [{
      "system" : "http://terminology.hl7.org/CodeSystem/v3-RoleCode",
      "code" : "AMB",
      "display" : "Ambulance"
    }]
  }],
  "telecom" : [{
    "system" : "phone",
    "value" : "+4523292833",
    "use" : "mobile"
  }],
  "physicalType" : {
    "coding" : [{
      "system" : "http://terminology.hl7.org/CodeSystem/location-physical-type",
      "code" : "ve",
      "display" : "Vehicle"
    }]
  },
  "managingOrganization" : {
    "reference" : "Organization/b08997bb-4476-4dd0-84dd-2e297f809364"
  }
}

```
