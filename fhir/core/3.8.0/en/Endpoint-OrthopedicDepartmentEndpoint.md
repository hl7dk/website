# Example hospital department endpoint - HL7 FHIR Implementation Guide: DK Core v3.8.0

## Example Endpoint: Example hospital department endpoint

Profile: [Danish Core Endpoint Profile](StructureDefinition-dk-core-endpoint.md)

Ortopædkirurgisk sengeafdeling (HL7 FHIR (Endpoint Connection Type#hl7-fhir-rest)): https://example.org/fhir

-------

| | |
| :--- | :--- |
| Status: | Active |
| Address: | [https://example.org/fhir](https://example.org/fhir) |
| Connection Type: | [Endpoint Connection Type: hl7-fhir-rest](http://terminology.hl7.org/7.5.0/CodeSystem-endpoint-connection-type.html#endpoint-connection-type-hl7-fhir-rest)(HL7 FHIR) |
| Payload Type: | Any |
| Managed By: | [Ortopædkirurgisk sengeafdeling (Surgical ward) (urn:oid:1.2.208.176.1.1#12345678901)](Organization-8510eec9-180b-4e9c-95b6-02fad9f853d3.md) |



## Resource Content

```json
{
  "resourceType" : "Endpoint",
  "id" : "OrthopedicDepartmentEndpoint",
  "meta" : {
    "profile" : ["http://hl7.dk/fhir/core/StructureDefinition/dk-core-endpoint"]
  },
  "identifier" : [{
    "system" : "http://www.gs1.org/gln",
    "value" : "5798002472264"
  }],
  "status" : "active",
  "connectionType" : {
    "system" : "http://terminology.hl7.org/CodeSystem/endpoint-connection-type",
    "code" : "hl7-fhir-rest"
  },
  "name" : "Ortopædkirurgisk sengeafdeling",
  "managingOrganization" : {
    "reference" : "Organization/8510eec9-180b-4e9c-95b6-02fad9f853d3"
  },
  "payloadType" : [{
    "coding" : [{
      "system" : "http://terminology.hl7.org/CodeSystem/endpoint-payload-type",
      "code" : "any"
    }]
  }],
  "address" : "https://example.org/fhir"
}

```
