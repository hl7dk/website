# Danish Core Endpoint Profile - HL7 FHIR Implementation Guide: DK Core v3.8.0

## Resource Profile: Danish Core Endpoint Profile 

### Scope and usage

The Danish Core Endpoint profile represents a point of communication for a Danish health organization. The GLN ([DA] EAN-nummer / lokationsnummer) is carried here as an identifier, and not on [Organization](StructureDefinition-dk-core-organization.md), because a GLN is not guaranteed to identify a single organization in Danish healthcare (e.g. in SOR). This follows the modelling in [EHMI EER](https://build.fhir.org/ig/medcomdk/dk-ehmi-eer/SOR-EER-mapping.html).

The Endpoint is linked to its organization through `Endpoint.managingOrganization`.

**Usages:**

* Examples for this Profile: [Ortopædkirurgisk sengeafdeling](Endpoint-OrthopedicDepartmentEndpoint.md)

You can also check for [usages in the FHIR IG Statistics](https://packages2.fhir.org/xig/resource/hl7.fhir.dk.core|current/StructureDefinition/StructureDefinition-dk-core-endpoint.json)

### Formal Views of Profile Content

 [Description Differentials, Snapshots, and other representations](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#structure-definitions). 

 

Other representations of profile: [CSV](../StructureDefinition-dk-core-endpoint.csv), [Excel](../StructureDefinition-dk-core-endpoint.xlsx), [Schematron](../StructureDefinition-dk-core-endpoint.sch) 



## Resource Content

```json
{
  "resourceType" : "StructureDefinition",
  "id" : "dk-core-endpoint",
  "url" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-endpoint",
  "version" : "3.8.0",
  "name" : "DkCoreEndpoint",
  "title" : "Danish Core Endpoint Profile",
  "status" : "active",
  "date" : "2026-12-09T19:38:05+01:00",
  "publisher" : "HL7 Denmark",
  "contact" : [{
    "name" : "HL7 Denmark",
    "telecom" : [{
      "system" : "url",
      "value" : "http://www.hl7.dk"
    },
    {
      "system" : "email",
      "value" : "dk-affiliate@hl7.dk"
    }]
  }],
  "description" : "HL7 Denmark core profile for an endpoint of a danish health organization. Carries the GLN ([DA] EAN-nummer / lokationsnummer), which identifies a point of communication rather than the organization itself.",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "DK",
      "display" : "Denmark"
    }]
  }],
  "fhirVersion" : "4.0.1",
  "kind" : "resource",
  "abstract" : false,
  "type" : "Endpoint",
  "baseDefinition" : "http://hl7.org/fhir/StructureDefinition/Endpoint",
  "derivation" : "constraint",
  "differential" : {
    "element" : [{
      "id" : "Endpoint",
      "path" : "Endpoint"
    },
    {
      "id" : "Endpoint.identifier",
      "path" : "Endpoint.identifier",
      "slicing" : {
        "discriminator" : [{
          "type" : "value",
          "path" : "system"
        }],
        "rules" : "open"
      },
      "min" : 1
    },
    {
      "id" : "Endpoint.identifier:GLN-ID",
      "path" : "Endpoint.identifier",
      "sliceName" : "GLN-ID",
      "short" : "GLN identifier, [DA] EAN-nummer",
      "min" : 0,
      "max" : "1",
      "type" : [{
        "code" : "Identifier",
        "profile" : ["http://hl7.dk/fhir/core/StructureDefinition/dk-core-gln-identifier"]
      }]
    },
    {
      "id" : "Endpoint.managingOrganization",
      "path" : "Endpoint.managingOrganization",
      "type" : [{
        "code" : "Reference",
        "targetProfile" : ["http://hl7.dk/fhir/core/StructureDefinition/dk-core-organization"]
      }]
    }]
  }
}

```
