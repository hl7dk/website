# Else's INR - HL7 FHIR Implementation Guide: DK Core v3.8.0

## Example Observation: Else's INR

Profile: [Danish Core Observation Profile](StructureDefinition-dk-core-observation.md)

**status**: Final

**code**: P—Coagulation, tissue factor-induced; rel.time(actual/norm;INR;IRP 67/40;proc.) = ?

**subject**: [Else Test Lauridsen(official) Female, DoB: 1991-02-02 ( urn:oid:1.2.208.176.1.2#DkCentralPersonRegistryCpr#0201919990)](Patient-else.md)

**effective**: 2023-09-15 09:15:00+0000

**performer**: [Unnamed Organization (urn:oid:1.2.208.176.1.1#275871000016006)](Organization-KliniskBiokemiHBY.md)

**value**: 1 1 (Details: UCUM code1 = '1')



## Resource Content

```json
{
  "resourceType" : "Observation",
  "id" : "ElseINR",
  "meta" : {
    "profile" : ["http://hl7.dk/fhir/core/StructureDefinition/dk-core-observation"]
  },
  "status" : "final",
  "code" : {
    "coding" : [{
      "system" : "http://npu-terminology.org",
      "code" : "NPU01685",
      "display" : "P—Coagulation, tissue factor-induced; rel.time(actual/norm;INR;IRP 67/40;proc.) = ?"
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
    "value" : 1,
    "system" : "http://unitsofmeasure.org",
    "code" : "1"
  }
}

```
