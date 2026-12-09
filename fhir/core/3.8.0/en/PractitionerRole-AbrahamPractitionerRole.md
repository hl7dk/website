# Licensed physician in primary care - HL7 FHIR Implementation Guide: DK Core v3.8.0

## Example PractitionerRole: Licensed physician in primary care

Profile: [Danish Core PractitionerRole Profile](StructureDefinition-dk-core-practitioner-role.md)

Abraham Murakami: Primary Care Provider at Unnamed Organization (Health center) (urn:oid:1.2.208.176.1.1#633271000016006)

-------

| | |
| :--- | :--- |
| Active: | true |
| Practitioner: | [Abraham Murakami](Practitioner-AbrahamLaege.md) |
| Organization: | [Unnamed Organization (Health center) (urn:oid:1.2.208.176.1.1#633271000016006)](Organization-CenterForDiabetes.md) |
| Role: | Primary Care Provider |
| Specialty: | General medical practice |
| Availability: | * Monday, Tuesday, Wednesday: 09:00:00 - 15:30:00
* Thursday, Friday: 09:00:00 - 12:00:00
 |



## Resource Content

```json
{
  "resourceType" : "PractitionerRole",
  "id" : "AbrahamPractitionerRole",
  "meta" : {
    "profile" : ["http://hl7.dk/fhir/core/StructureDefinition/dk-core-practitioner-role"]
  },
  "active" : true,
  "practitioner" : {
    "reference" : "Practitioner/AbrahamLaege"
  },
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
  }],
  "availableTime" : [{
    "daysOfWeek" : ["mon", "tue", "wed"],
    "availableStartTime" : "09:00:00",
    "availableEndTime" : "15:30:00"
  },
  {
    "daysOfWeek" : ["thu", "fri"],
    "availableStartTime" : "09:00:00",
    "availableEndTime" : "12:00:00"
  }]
}

```
