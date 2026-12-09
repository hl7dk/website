# Else's sodium - HL7 FHIR Implementation Guide: DK Core v3.8.0

## Example Observation: Else's sodium

Profile: [Danish Core Observation Profile](StructureDefinition-dk-core-observation.md)

**status**: Final

**code**: P—Sodium ion; subst.c. = ? mmol/L

**subject**: [Else Test Lauridsen(official) Female, DoB: 1991-02-02 ( urn:oid:1.2.208.176.1.2#DkCentralPersonRegistryCpr#0201919990)](Patient-else.md)

**effective**: 2023-09-15 09:15:00+0000

**performer**: [Unnamed Organization (urn:oid:1.2.208.176.1.1#275871000016006)](Organization-KliniskBiokemiHBY.md)

**value**: 150 mmol/L (Details: UCUM codemmol/L = 'mmol/L')



## Resource Content

```json
{
  "resourceType" : "Observation",
  "id" : "ElseNatrium",
  "meta" : {
    "profile" : ["http://hl7.dk/fhir/core/StructureDefinition/dk-core-observation"]
  },
  "status" : "final",
  "code" : {
    "coding" : [{
      "system" : "http://npu-terminology.org",
      "code" : "NPU03429",
      "display" : "P—Sodium ion; subst.c. = ? mmol/L"
    }]
  },
  "subject" : {
    "reference" : "Patient/else"
  },
  "effectiveDateTime" : "2023-09-15T09:15:00.000Z",
  "performer" : [{
    "reference" : "Organization/KliniskBiokemiHBY"
  }],
  "valueQuantity" : {
    "value" : 150,
    "system" : "http://unitsofmeasure.org",
    "code" : "mmol/L"
  }
}

```
