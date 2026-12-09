# Center for Diabetes Team Kvalitet - HL7 FHIR Implementation Guide: DK Core v3.8.0

## Example Organization: Center for Diabetes Team Kvalitet

Profile: [Danish Core Organization Profile](StructureDefinition-dk-core-organization.md)

Unnamed Organization (Health center) (urn:oid:1.2.208.176.1.1#1133201000016001)

-------

| | |
| :--- | :--- |
| Type: | Health center |
| Part Of: | [Unnamed Organization (Health center) (urn:oid:1.2.208.176.1.1#633271000016006)](Organization-CenterForDiabetes.md) |
| Other Id: | [DkCentralBusinessRegisterCvr](NamingSystem-cvr.md)/64942212 |



## Resource Content

```json
{
  "resourceType" : "Organization",
  "id" : "CenterForDiabetesTeamKvalitet",
  "meta" : {
    "profile" : ["http://hl7.dk/fhir/core/StructureDefinition/dk-core-organization"]
  },
  "identifier" : [{
    "system" : "urn:oid:1.2.208.176.1.1",
    "value" : "1133201000016001"
  },
  {
    "system" : "http://cvr.dk",
    "value" : "64942212"
  }],
  "type" : [{
    "coding" : [{
      "system" : "http://snomed.info/sct",
      "version" : "http://snomed.info/sct/554471000005108",
      "code" : "264361005"
    }]
  }],
  "partOf" : {
    "reference" : "Organization/CenterForDiabetes"
  }
}

```
