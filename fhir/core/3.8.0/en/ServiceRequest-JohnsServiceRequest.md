# Request for nursing care of John. - HL7 FHIR Implementation Guide: DK Core v3.8.0

## Example ServiceRequest: Request for nursing care of John.



## Resource Content

```json
{
  "resourceType" : "ServiceRequest",
  "id" : "JohnsServiceRequest",
  "meta" : {
    "profile" : ["http://hl7.dk/fhir/core/StructureDefinition/dk-core-person-servicerequest"]
  },
  "language" : "da",
  "status" : "active",
  "intent" : "plan",
  "category" : [{
    "coding" : [{
      "system" : "http://snomed.info/sct",
      "version" : "http://snomed.info/sct/554471000005108",
      "code" : "658161000005107",
      "display" : "hjemmesygepleje"
    }]
  }],
  "priority" : "routine",
  "code" : {
    "coding" : [{
      "system" : "http://snomed.info/sct",
      "version" : "http://snomed.info/sct/554471000005108",
      "code" : "225358003",
      "display" : "sårbehandling og -pleje"
    }]
  },
  "orderDetail" : [{
    "coding" : [{
      "system" : "http://snomed.info/sct",
      "version" : "http://snomed.info/sct/554471000005108",
      "code" : "410379003",
      "display" : "overvågning af forbindingskift/sårpleje"
    }]
  }],
  "subject" : {
    "reference" : "Patient/john"
  },
  "reasonCode" : [{
    "coding" : [{
      "system" : "http://hl7.org/fhir/sid/icpc-2",
      "code" : "S97",
      "display" : "Kronisk sår i hud"
    }]
  }]
}

```
