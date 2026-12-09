# Mosebryggersen familien - HL7 FHIR Implementation Guide: DK Core v3.8.0

## Example Group: Mosebryggersen familien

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
  "id" : "MosebryggerssenFamily",
  "type" : "person",
  "actual" : true,
  "name" : "Mosebryggersen familien",
  "quantity" : 7,
  "member" : [{
    "entity" : {
      "reference" : "Patient/Schwendlund",
      "display" : "Schwendlund Test Mosebryggersen (far)"
    }
  },
  {
    "entity" : {
      "reference" : "Patient/MayJune",
      "display" : "May June Test Moberg (mor)"
    }
  },
  {
    "entity" : {
      "reference" : "Patient/OddHaugen",
      "display" : "Odd Haugen Test Mosebryggersen (søn)"
    }
  },
  {
    "entity" : {
      "reference" : "Patient/KnutOdvar",
      "display" : "Knut Odvar Test Mosebryggersen (søn)"
    }
  },
  {
    "entity" : {
      "reference" : "Patient/SilleJune",
      "display" : "Sille June Test Mosebrygersen (datter)"
    }
  },
  {
    "entity" : {
      "reference" : "Patient/Sverre",
      "display" : "Sverre Test Mosebryggersen (søn, tvilling)"
    }
  },
  {
    "entity" : {
      "reference" : "Patient/Torre",
      "display" : "Torre Test Mosebryggersen (søn, tvilling)"
    }
  }]
}

```
