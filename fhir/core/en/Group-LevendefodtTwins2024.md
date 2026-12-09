# Levendefødt tvillinger 2024 - HL7 FHIR Implementation Guide: DK Core v3.8.0

## Example Group: Levendefødt tvillinger 2024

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
  "id" : "LevendefodtTwins2024",
  "type" : "person",
  "actual" : true,
  "name" : "Levendefødt tvillinger 2024",
  "quantity" : 2,
  "member" : [{
    "entity" : {
      "reference" : "Patient/DrengLevendefodt2024",
      "display" : "Dreng Test Levendefødt (tvilling)"
    }
  },
  {
    "entity" : {
      "reference" : "Patient/PigeLevendefodt2024",
      "display" : "Pige Test Levendefødt (tvilling)"
    }
  }]
}

```
