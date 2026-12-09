# Placeholder for a physician - HL7 FHIR Implementation Guide: DK Core v3.8.0

## Example PractitionerRole: Placeholder for a physician

Profile: [Danish Core PractitionerRole Profile](StructureDefinition-dk-core-practitioner-role.md)

(no practitioner): Primary Care Provider at Unnamed Organization (Health center) (urn:oid:1.2.208.176.1.1#633271000016006)

-------

| | |
| :--- | :--- |
| Active: | true |
| Organization: | [Unnamed Organization (Health center) (urn:oid:1.2.208.176.1.1#633271000016006)](Organization-CenterForDiabetes.md) |
| Role: | Primary Care Provider |
| Specialty: | General medical practice |



## Resource Content

```json
{
  "resourceType" : "PractitionerRole",
  "id" : "PlaceholderPractitionerRole",
  "meta" : {
    "profile" : ["http://hl7.dk/fhir/core/StructureDefinition/dk-core-practitioner-role"]
  },
  "active" : true,
  "organization" : {
    "reference" : "Organization/CenterForDiabetes"
  },
  "code" : [{
    "coding" : [{
      "system" : "http://terminology.hl7.org/CodeSystem/v2-0286",
      "code" : "PP"
    }]
  }],
  "specialty" : [{
    "coding" : [{
      "system" : "http://snomed.info/sct",
      "version" : "http://snomed.info/sct/554471000005108",
      "code" : "408443003"
    }]
  }]
}

```
