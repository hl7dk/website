# Henvisning vedr. modermærkekræft - HL7 FHIR Implementation Guide: DK Core v3.8.0

## Example ServiceRequest: Henvisning vedr. modermærkekræft

**status**: Active

**intent**: Proposal

**priority**: ASAP

**subject**: [Johnny Male, DoB: 1960-01-02 ( urn:oid:1.2.208.176.1.2#DkCentralPersonRegistryCpr#0201609995)](Patient-john.md)

**authoredOn**: 2021-05-01

**requester**: [Lægerne Hasseris Bymidte (GP (general practitioner) site) (urn:oid:1.2.208.176.1.1#61741000016007)](Organization-LaegerneHasserisBymidte.md)

**reasonCode**: John henvises til onkologisk specialundersøgelse hurtigts muligt pga mistanke om modermærkekræft

**reasonReference**: [Condition Malignant melanoma of skin](Condition-JohnMelanoma.md)



## Resource Content

```json
{
  "resourceType" : "ServiceRequest",
  "id" : "HenvisningFraLageTilSygehus",
  "status" : "active",
  "intent" : "proposal",
  "priority" : "asap",
  "subject" : {
    "reference" : "Patient/john"
  },
  "authoredOn" : "2021-05-01",
  "requester" : {
    "reference" : "Organization/LaegerneHasserisBymidte"
  },
  "reasonCode" : [{
    "text" : "John henvises til onkologisk specialundersøgelse hurtigts muligt pga mistanke om modermærkekræft"
  }],
  "reasonReference" : [{
    "reference" : "Condition/JohnMelanoma"
  }]
}

```
