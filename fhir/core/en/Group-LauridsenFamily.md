# Lauridsen familien - HL7 FHIR Implementation Guide: DK Core v3.8.0

## Example Group: Lauridsen familien

* Metadata: Type
  * ?: Person
* Metadata: Actual
  * ?: true
* Metadata: Quantity
  * ?: 7
* Metadata: Generated using version 0.5.6 of the sample-content-ig Liquid templates



## Resource Content

```json
{
  "resourceType" : "Group",
  "id" : "LauridsenFamily",
  "type" : "person",
  "actual" : true,
  "name" : "Lauridsen familien",
  "quantity" : 7,
  "member" : [{
    "entity" : {
      "reference" : "Patient/Einer",
      "display" : "Einer Test Lauridsen (far)"
    }
  },
  {
    "entity" : {
      "reference" : "Patient/Lonni",
      "display" : "Lonni Test Lauridsen (mor)"
    }
  },
  {
    "entity" : {
      "reference" : "Patient/Magnus",
      "display" : "Magnus Test Lauridsen (søn, tvilling)"
    }
  },
  {
    "entity" : {
      "reference" : "Patient/Rasmus",
      "display" : "Rasmus Test Lauridsen (søn, tvilling)"
    }
  },
  {
    "entity" : {
      "reference" : "Patient/ElseLauridsen",
      "display" : "Else Test Lauridsen (datter, trilling)"
    }
  },
  {
    "entity" : {
      "reference" : "Patient/EllenLouise",
      "display" : "Ellen Louise Test Lauridsen (datter, trilling)"
    }
  },
  {
    "entity" : {
      "reference" : "Patient/EK",
      "display" : "EK Test Lauridsen (søn, trilling)"
    }
  }]
}

```
