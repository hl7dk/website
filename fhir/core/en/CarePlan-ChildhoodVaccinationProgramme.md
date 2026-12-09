# Childhood vaccination programme for an infant - HL7 FHIR Implementation Guide: DK Core v3.8.0

## Example CarePlan: Childhood vaccination programme for an infant

**status**: Active

**intent**: Plan

**category**: Vaccination programme

**title**: Børnevaccinationsprogrammet

**description**: Danish childhood vaccination programme as described by Statens Serum Institut

**subject**: [Sofie Berggren (official) Female, DoB: 2026-04-15 ( urn:oid:1.2.208.176.1.2#DkCentralPersonRegistryCpr#1504260005)](Patient-ChildImmunizationPatient.md)

**period**: 2026-04-15 --> 2039-09-15

**author**: Statens Serum Institut

> **activity****outcomeReference**: 
* [Immunization: identifier = http://vaccinationsregister.dk/schemas/2013/12/01/VaccinationIdentifier#32300000001; status = completed; vaccineCode = DiTeKiPol-Hib; occurrence[x] = 2026-07-15 10:15:00+0200; recorded = 2026-07-15 10:20:00+0200; primarySource = true](Immunization-ChildImmunizationDiTeKiPolHib1.md)
* [Immunization: identifier = http://vaccinationsregister.dk/schemas/2013/12/01/VaccinationIdentifier#32300000002; status = completed; vaccineCode = Pneumokok konjugeret vaccine; occurrence[x] = 2026-07-15 10:15:00+0200; recorded = 2026-07-15 10:20:00+0200; primarySource = true](Immunization-ChildImmunizationPneumococcal1.md)

> **activity****outcomeReference**: 
* [Immunization: identifier = http://vaccinationsregister.dk/schemas/2013/12/01/VaccinationIdentifier#32300000003; status = completed; vaccineCode = DiTeKiPol-Hib; occurrence[x] = 2026-09-16 09:40:00+0200; recorded = 2026-09-16 09:45:00+0200; primarySource = true](Immunization-ChildImmunizationDiTeKiPolHib2.md)
* [Immunization: identifier = http://vaccinationsregister.dk/schemas/2013/12/01/VaccinationIdentifier#32300000004; status = completed; vaccineCode = Pneumokok konjugeret vaccine; occurrence[x] = 2026-09-16 09:40:00+0200; recorded = 2026-09-16 09:45:00+0200; primarySource = true](Immunization-ChildImmunizationPneumococcal2.md)

> **activity**

### Details

| | | | | | |
| :--- | :--- | :--- | :--- | :--- | :--- |
| - | **Kind** | **Code** | **Status** | **Scheduled[x]** | **Product[x]** |
| * | ServiceRequest | DiTeKiPol-Hib dose 3 | Scheduled | 2027-04-15 --> (ongoing) | diphtheria-haemophilus influenzae B-pertussis-poliomyelitis-tetanus |


> **activity**

### Details

| | | | | | |
| :--- | :--- | :--- | :--- | :--- | :--- |
| - | **Kind** | **Code** | **Status** | **Scheduled[x]** | **Product[x]** |
| * | ServiceRequest | Pneumococcal conjugate vaccine dose 3 | Scheduled | 2027-04-15 --> (ongoing) | pneumococcus, purified polysaccharides antigen conjugated |


> **activity**

### Details

| | | | | | |
| :--- | :--- | :--- | :--- | :--- | :--- |
| - | **Kind** | **Code** | **Status** | **Scheduled[x]** | **Product[x]** |
| * | ServiceRequest | MFR dose 1 (measles, mumps, rubella) | Scheduled | 2027-07-15 --> (ongoing) | measles, combinations with mumps and rubella, live attenuated |


> **activity**

### Details

| | | | | | |
| :--- | :--- | :--- | :--- | :--- | :--- |
| - | **Kind** | **Code** | **Status** | **Scheduled[x]** | **Product[x]** |
| * | ServiceRequest | MFR dose 2 | Scheduled | 2030-04-15 --> (ongoing) | measles, combinations with mumps and rubella, live attenuated |


> **activity**

### Details

| | | | | | |
| :--- | :--- | :--- | :--- | :--- | :--- |
| - | **Kind** | **Code** | **Status** | **Scheduled[x]** | **Product[x]** |
| * | ServiceRequest | DiTeKiPol revaccination | Scheduled | 2031-04-15 --> (ongoing) | diphtheria-pertussis-poliomyelitis-tetanus |


> **activity**

### Details

| | | | | | |
| :--- | :--- | :--- | :--- | :--- | :--- |
| - | **Kind** | **Code** | **Status** | **Scheduled[x]** | **Product[x]** |
| * | ServiceRequest | HPV dose 1 | Scheduled | 2038-04-15 --> (ongoing) | papillomavirus (human types 6, 11, 16, 18, 31, 33, 45, 52, 58) |


> **activity**

### Details

| | | | | | |
| :--- | :--- | :--- | :--- | :--- | :--- |
| - | **Kind** | **Code** | **Status** | **Scheduled[x]** | **Product[x]** |
| * | ServiceRequest | HPV dose 2 | Scheduled | 2038-09-15 --> 2039-05-15 | papillomavirus (human types 6, 11, 16, 18, 31, 33, 45, 52, 58) |




## Resource Content

```json
{
  "resourceType" : "CarePlan",
  "id" : "ChildhoodVaccinationProgramme",
  "status" : "active",
  "intent" : "plan",
  "category" : [{
    "text" : "Vaccination programme"
  }],
  "title" : "Børnevaccinationsprogrammet",
  "description" : "Danish childhood vaccination programme as described by Statens Serum Institut",
  "subject" : {
    "reference" : "Patient/ChildImmunizationPatient"
  },
  "period" : {
    "start" : "2026-04-15",
    "end" : "2039-09-15"
  },
  "author" : {
    "display" : "Statens Serum Institut"
  },
  "activity" : [{
    "outcomeReference" : [{
      "reference" : "Immunization/ChildImmunizationDiTeKiPolHib1"
    },
    {
      "reference" : "Immunization/ChildImmunizationPneumococcal1"
    }]
  },
  {
    "outcomeReference" : [{
      "reference" : "Immunization/ChildImmunizationDiTeKiPolHib2"
    },
    {
      "reference" : "Immunization/ChildImmunizationPneumococcal2"
    }]
  },
  {
    "detail" : {
      "kind" : "ServiceRequest",
      "code" : {
        "text" : "DiTeKiPol-Hib dose 3"
      },
      "status" : "scheduled",
      "scheduledPeriod" : {
        "start" : "2027-04-15"
      },
      "productCodeableConcept" : {
        "coding" : [{
          "system" : "http://www.whocc.no/atc",
          "code" : "J07CA06",
          "display" : "diphtheria-haemophilus influenzae B-pertussis-poliomyelitis-tetanus"
        }]
      }
    }
  },
  {
    "detail" : {
      "kind" : "ServiceRequest",
      "code" : {
        "text" : "Pneumococcal conjugate vaccine dose 3"
      },
      "status" : "scheduled",
      "scheduledPeriod" : {
        "start" : "2027-04-15"
      },
      "productCodeableConcept" : {
        "coding" : [{
          "system" : "http://www.whocc.no/atc",
          "code" : "J07AL02",
          "display" : "pneumococcus, purified polysaccharides antigen conjugated"
        }]
      }
    }
  },
  {
    "detail" : {
      "kind" : "ServiceRequest",
      "code" : {
        "text" : "MFR dose 1 (measles, mumps, rubella)"
      },
      "status" : "scheduled",
      "scheduledPeriod" : {
        "start" : "2027-07-15"
      },
      "productCodeableConcept" : {
        "coding" : [{
          "system" : "http://www.whocc.no/atc",
          "code" : "J07BD52",
          "display" : "measles, combinations with mumps and rubella, live attenuated"
        }]
      }
    }
  },
  {
    "detail" : {
      "kind" : "ServiceRequest",
      "code" : {
        "text" : "MFR dose 2"
      },
      "status" : "scheduled",
      "scheduledPeriod" : {
        "start" : "2030-04-15"
      },
      "productCodeableConcept" : {
        "coding" : [{
          "system" : "http://www.whocc.no/atc",
          "code" : "J07BD52",
          "display" : "measles, combinations with mumps and rubella, live attenuated"
        }]
      }
    }
  },
  {
    "detail" : {
      "kind" : "ServiceRequest",
      "code" : {
        "text" : "DiTeKiPol revaccination"
      },
      "status" : "scheduled",
      "scheduledPeriod" : {
        "start" : "2031-04-15"
      },
      "productCodeableConcept" : {
        "coding" : [{
          "system" : "http://www.whocc.no/atc",
          "code" : "J07CA02",
          "display" : "diphtheria-pertussis-poliomyelitis-tetanus"
        }]
      }
    }
  },
  {
    "detail" : {
      "kind" : "ServiceRequest",
      "code" : {
        "text" : "HPV dose 1"
      },
      "status" : "scheduled",
      "scheduledPeriod" : {
        "start" : "2038-04-15"
      },
      "productCodeableConcept" : {
        "coding" : [{
          "system" : "http://www.whocc.no/atc",
          "code" : "J07BM03",
          "display" : "papillomavirus (human types 6, 11, 16, 18, 31, 33, 45, 52, 58)"
        }]
      }
    }
  },
  {
    "detail" : {
      "kind" : "ServiceRequest",
      "code" : {
        "text" : "HPV dose 2"
      },
      "status" : "scheduled",
      "scheduledPeriod" : {
        "start" : "2038-09-15",
        "end" : "2039-05-15"
      },
      "productCodeableConcept" : {
        "coding" : [{
          "system" : "http://www.whocc.no/atc",
          "code" : "J07BM03",
          "display" : "papillomavirus (human types 6, 11, 16, 18, 31, 33, 45, 52, 58)"
        }]
      }
    }
  }]
}

```
