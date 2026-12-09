# Seasonal vaccination programme for a person aged 65+ - HL7 FHIR Implementation Guide: DK Core v3.8.0

## Example CarePlan: Seasonal vaccination programme for a person aged 65+

**status**: Active

**intent**: Plan

**category**: Vaccination programme

**title**: Sæsonvaccination af personer på 65 år og derover

**description**: Seasonal influenza and COVID-19 vaccination offered to people aged 65 and over, as described by Statens Serum Institut

**subject**: [Johnny Male, DoB: 1960-01-02 ( urn:oid:1.2.208.176.1.2#DkCentralPersonRegistryCpr#0201609995)](Patient-john.md)

**period**: 2025-09-01 --> 2026-03-31

**author**: Statens Serum Institut

> **activity****outcomeReference**: [Immunization: identifier = http://vaccinationsregister.dk/schemas/2013/12/01/VaccinationIdentifier#32206056656; status = completed; vaccineCode = Influvac mod Influenza; occurrence[x] = 2025-09-30 09:11:14+0200; recorded = 2025-09-30 09:11:14+0200; primarySource = true; lotNumber = T-036021; note = CoverageDuration: 1 year](Immunization-JohnImmunizationInfluvac.md)

> **activity**

### Details

| | | | | | |
| :--- | :--- | :--- | :--- | :--- | :--- |
| - | **Kind** | **Code** | **Status** | **Scheduled[x]** | **Product[x]** |
| * | ServiceRequest | COVID-19 seasonal vaccination | Scheduled | 2025-09-01 --> 2026-03-31 | covid-19, RNA-based vaccine |




## Resource Content

```json
{
  "resourceType" : "CarePlan",
  "id" : "SeasonalVaccinationProgramme65Plus",
  "status" : "active",
  "intent" : "plan",
  "category" : [{
    "text" : "Vaccination programme"
  }],
  "title" : "Sæsonvaccination af personer på 65 år og derover",
  "description" : "Seasonal influenza and COVID-19 vaccination offered to people aged 65 and over, as described by Statens Serum Institut",
  "subject" : {
    "reference" : "Patient/john"
  },
  "period" : {
    "start" : "2025-09-01",
    "end" : "2026-03-31"
  },
  "author" : {
    "display" : "Statens Serum Institut"
  },
  "activity" : [{
    "outcomeReference" : [{
      "reference" : "Immunization/JohnImmunizationInfluvac"
    }]
  },
  {
    "detail" : {
      "kind" : "ServiceRequest",
      "code" : {
        "text" : "COVID-19 seasonal vaccination"
      },
      "status" : "scheduled",
      "scheduledPeriod" : {
        "start" : "2025-09-01",
        "end" : "2026-03-31"
      },
      "productCodeableConcept" : {
        "coding" : [{
          "system" : "http://www.whocc.no/atc",
          "code" : "J07BN01",
          "display" : "covid-19, RNA-based vaccine"
        }]
      }
    }
  }]
}

```
