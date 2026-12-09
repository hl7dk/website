# Levendefødt tvillinger 2016 - HL7 FHIR Implementation Guide: DK Core v3.8.0

## Example Group: Levendefødt tvillinger 2016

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
  "id" : "LevendefodtTwins2016",
  "type" : "person",
  "actual" : true,
  "name" : "Levendefødt tvillinger 2016",
  "quantity" : 2,
  "member" : [{
    "entity" : {
      "reference" : "Patient/DrengLevendefodt2016",
      "display" : "Dreng Test Levendefødt (tvilling)"
    }
  },
  {
    "entity" : {
      "reference" : "Patient/PigeLevendefodt2016",
      "display" : "Pige Test Levendefødt (tvilling)"
    }
  }]
}

```
