# Jensen familien - HL7 FHIR Implementation Guide: DK Core v3.8.0

## Example Group: Jensen familien

* Metadata: Type
  * ?: Person
* Metadata: Actual
  * ?: true
* Metadata: Quantity
  * ?: 2
* Metadata: Generated using version 0.5.6 of the sample-content-ig Liquid templates



## Resource Content

```json
{
  "resourceType" : "Group",
  "id" : "JensenFamily",
  "type" : "person",
  "actual" : true,
  "name" : "Jensen familien",
  "quantity" : 2,
  "member" : [{
    "entity" : {
      "reference" : "Patient/AndersJensen",
      "display" : "Anders Test Jensen (far)"
    }
  },
  {
    "entity" : {
      "reference" : "Patient/AliJensen",
      "display" : "Ali Test Jensen (søn)"
    }
  }]
}

```
