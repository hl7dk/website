# Danish Core Immunization Profile - HL7 FHIR Implementation Guide: DK Core v3.8.0

## Resource Profile: Danish Core Immunization Profile 

### Scope and usage

The Danish Core Immunization profile represents an **administered** vaccination — a dose that was actually given. Like the other dk-core profiles it is not bound to a particular source system: any Danish system that records an administered vaccination can exchange it with this profile.

Det Danske Vaccinationsregister (DDV) is the central, authoritative register of vaccinations in Denmark, and in practice most vaccination data exchanged in a Danish context either originates from or is reported to DDV. Everything that follows specifically from that — how the DDV elements are carried, and which parts of the DDV data model cannot be represented at all — is collected in [Det Danske Vaccinationsregister (DDV)](#det-danske-vaccinationsregister-ddv) at the bottom of this page, so that the general documentation of the profile stays system-independent.

#### Status

The profile represents administered vaccinations, so in practice only two of the `status` values occur:

* `completed` — the vaccination was administered.
* `entered-in-error` — the registration has been retracted or deleted.

`status = #not-done` together with `statusReason` is how FHIR expresses that a vaccination was **not** given. A source system that only records administered vaccinations cannot produce that combination, and it cannot be derived after the fact. Consumers must therefore not infer a refusal or an omission from the absence of an `Immunization` resource.

#### Confidentiality and private-marking

In Denmark, a citizen may choose to **private-mark** a specific vaccination. A private-marked vaccination is administered on equal footing with every other registration — private-marking is **not** a refusal and does **not** change `status`. It means only that the record must not be made visible unless the responsible health professional invokes [**værdispring**](https://www.retsinformation.dk/eli/mt/1998/161) (break-the-glass) or holds the citizen's consent.

This is modelled the same way dk-core marks confidential data on [DkCorePatient](StructureDefinition-dk-core-patient.md): a security label

```
meta.security = http://terminology.hl7.org/CodeSystem/v3-Confidentiality#R   // "Restricted"

```

A private-marked vaccination is a **complete** registration. It carries the same elements — `performer`, `lotNumber` (aka batch number), notes — as any other vaccination; only its visibility differs. Implementers must not treat private-marking as a reason to strip data from the resource.

Two points are deliberately left to the implementer, because a profile cannot express them:

* **Consuming-application behaviour.** Systems consuming dk-core Immunization resources are expected to treat a `#R` (Restricted) security label as a private-mark: signal to the clinician that something is hidden, suppress it from normal display, and release it only under **værdispring** or consent. The profile can label the data, but it cannot enforce this behaviour in the consuming application.
* **The access threshold itself.** This profile intentionally does not — and cannot — define when **værdispring** is legitimate. That threshold follows from Sundhedsloven and the guidance of the responsible authorities, not from the profile. Nobody should assume the profile covers it.

Private-marking affects what an individual clinician sees, not what the register knows: a private-marked vaccination still counts fully in vaccination coverage statistics.

#### Vaccination courses and next dose

`protocolApplied` carries the vaccination course or series that an administration is part of.

A **computable "next dose due"** is not part of this profile, and it should not be added as an extension — for interval or multi-dose vaccines such as Twinrix that information is clinically important, but modelling it on the `Immunization` resource is not compliant FHIR design. `Immunization` records a dose that **was** given; a dose that is **due** is a plan. The recommended design is:

* organise the vaccination treatment as a whole in a plan element — a `ServiceRequest` or a `CarePlan`;
* link each `Immunization` (the doses actually given) to that plan. FHIR R4 `Immunization` has no element for referencing a plan (`basedOn` only exists from R5), so the link is made from the plan side, e.g. `CarePlan.activity.outcomeReference` pointing to the `Immunization`;
* have an `Encounter` or `Appointment` (the next dose) reference the same plan.

This is an implementation concern rather than a profile concern, and it is documented here so that implementers do not reach for an extension on `Immunization` instead.

#### Vaccine coding

The vaccine is carried as free text in `vaccineCode.text` together with up to three codings, sliced on `vaccineCode.coding`:

* **`ATC`** — the WHO ATC code. The ATC code must descend from J07, given that J07 functions as the root supertype concept for vaccines in the [ATC classification](https://www.who.int/tools/atc-ddd-toolkit/atc-classification). This is enforced, not merely stated: the slice carries a **required** binding to [VaccineATCCodes](ValueSet-dk-core-vaccine-atc-codes.md), which is the intensional expansion of everything under J07, so a non-vaccine ATC code fails validation.
* **`SCTVaccineCode`** — a SNOMED CT code for the vaccine, which MAY be added where known.
* **`DdvVaccine`** — the numeric vaccine identifier assigned by Statens Serum Institut and used in DDV; see the [Mappings](StructureDefinition-dk-core-immunization-mappings.md) tab.

Target diseases are carried in `protocolApplied.targetDisease`, each with its own coding.

Many of the non-mandatory data elements inherited from the generic FHIR Immunization resource remain optional here and will only be populated in certain cases.

-------

### Det Danske Vaccinationsregister (DDV)

This section is **DDV-specific**. It documents how the Danish national vaccination register maps onto the profile, and is relevant only when the vaccination originates from — or is reported to — DDV. Nothing in this section constrains an implementation that does not use DDV.

Authoritative DDV XML schemas are published at [wiki.fmk-teknik.dk/fmk:ddv:extensions:e1](https://wiki.fmk-teknik.dk/fmk:ddv:extensions:e1) with target namespace `http://vaccinationsregister.dk/schemas/2013/12/01` (interface 1.4.0 + extension E1). Service delivery is described at [nspop.dk](https://www.nspop.dk/pages/releaseview.action?pageId=31798109). The complete field-by-field mapping is published on the [Mappings](StructureDefinition-dk-core-immunization-mappings.md) tab of this profile, which is the single source of truth for it; this section only covers the points where the DDV data model has a consequence for the profile.

#### Administered vaccinations, and why planned ones are out of scope

DDV exposes administered vaccinations (`Vaccinations`) and recommended/planned vaccinations (`PlannedVaccinations`) through separate services. Only administered vaccinations are in scope for this profile; **planned vaccinations are outside the scope of the Danish Core Immunization profile**.

This is also what makes `status = #not-done` / `statusReason` underivable in a DDV context: a citizen who declines or omits a recommended vaccination leaves no `Vaccination` record — a refusal is never written there — and the history of `PlannedVaccinations` cannot be retrieved via the interface, so the refusal cannot be inferred from the planned side either.

#### Where the field-level mapping lives

The element-by-element correspondence — `ActiveStatus` as a deletion marker (and `Slettet` credibility), `VaccinationVersionIdentifier` and `meta.versionId`, `NegativeConsentIndicator` as private-marking, `BatchNumber`, the effectuator fields, `EffectuatedPlannedItem` and `CoverageDuration`, `IsPrevious` / `VaccinationCredibility` / `ConfirmedByPrescriptionServer`, and the unmapped `SSIDrug` — is documented on the [Mappings](StructureDefinition-dk-core-immunization-mappings.md) tab and is not repeated here. Note that:

* A DDV `Vaccination` is **always** an administered vaccination, and a private-marked one is not a refusal and does not change `status` — see [Confidentiality and private-marking](#confidentiality-and-private-marking).
* DDV, as the centrally governed system of record, carries responsibility for traceability of adverse events and product defects.
* `CoverageDuration` is not a substitute for a plan element and must not be parsed as a computable "next dose due" — see [Vaccination courses and next dose](#vaccination-courses-and-next-dose).

#### Identifying DDV as the source system

A registration sourced from DDV should carry

```
meta.source = http://vaccinationsregister.dk/schemas/2013/12/01

```

the authoritative DDV XML schema namespace. DDV does not publish a separate canonical URI for the register as a system, so the schema namespace serves as its identifier; this is the same root the DDV identifier and coding systems are built on.

**Usages:**

* Examples for this Profile: [Immunization/ChildImmunizationDiTeKiPolHib1](Immunization-ChildImmunizationDiTeKiPolHib1.md), [Immunization/ChildImmunizationDiTeKiPolHib2](Immunization-ChildImmunizationDiTeKiPolHib2.md), [Immunization/ChildImmunizationPneumococcal1](Immunization-ChildImmunizationPneumococcal1.md), [Immunization/ChildImmunizationPneumococcal2](Immunization-ChildImmunizationPneumococcal2.md)... Show 3 more, [Immunization/JohnImmunizationCitizenReported](Immunization-JohnImmunizationCitizenReported.md), [Immunization/JohnImmunizationInfluvac](Immunization-JohnImmunizationInfluvac.md) and [Immunization/JohnImmunizationNegativeConsent](Immunization-JohnImmunizationNegativeConsent.md)

You can also check for [usages in the FHIR IG Statistics](https://packages2.fhir.org/xig/resource/hl7.fhir.dk.core|current/StructureDefinition/StructureDefinition-dk-core-immunization.json)

### Formal Views of Profile Content

 [Description Differentials, Snapshots, and other representations](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#structure-definitions). 

 

Other representations of profile: [CSV](../StructureDefinition-dk-core-immunization.csv), [Excel](../StructureDefinition-dk-core-immunization.xlsx), [Schematron](../StructureDefinition-dk-core-immunization.sch) 



## Resource Content

```json
{
  "resourceType" : "StructureDefinition",
  "id" : "dk-core-immunization",
  "url" : "http://hl7.dk/fhir/core/StructureDefinition/dk-core-immunization",
  "version" : "3.8.0",
  "name" : "DkCoreImmunization",
  "title" : "Danish Core Immunization Profile",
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
  "description" : "HL7 Denmark core profile for an administered vaccination, aligned with Det Danske Vaccinationsregister (DDV)",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "DK",
      "display" : "Denmark"
    }]
  }],
  "fhirVersion" : "4.0.1",
  "mapping" : [{
    "identity" : "dk-core-immunization-ddv",
    "uri" : "https://wiki.fmk-teknik.dk/fmk:ddv:extensions:e1",
    "name" : "Det Danske Vaccinationsregister (DDV)"
  }],
  "kind" : "resource",
  "abstract" : false,
  "type" : "Immunization",
  "baseDefinition" : "http://hl7.org/fhir/StructureDefinition/Immunization",
  "derivation" : "constraint",
  "differential" : {
    "element" : [{
      "id" : "Immunization",
      "path" : "Immunization",
      "mapping" : [{
        "identity" : "dk-core-immunization-ddv",
        "map" : "Vaccination",
        "comment" : "**DDV Vaccination (namespace `http://vaccinationsregister.dk/schemas/2013/12/01`).**"
      }]
    },
    {
      "id" : "Immunization.meta.versionId",
      "path" : "Immunization.meta.versionId",
      "mapping" : [{
        "identity" : "dk-core-immunization-ddv",
        "map" : "Vaccination.VaccinationVersionIdentifier",
        "comment" : "Revision number of the vaccination. DDV uses it to detect that a record was changed by someone else since it was read and to reject the update; this corresponds to FHIR's own versioning, see https://hl7.org/fhir/R4/http.html#concurrency."
      }]
    },
    {
      "id" : "Immunization.meta.source",
      "path" : "Immunization.meta.source",
      "short" : "Register or system the vaccination was recorded in, where one can be identified",
      "mapping" : [{
        "identity" : "dk-core-immunization-ddv",
        "map" : "Vaccination",
        "comment" : "Fixed to the DDV schema namespace `http://vaccinationsregister.dk/schemas/2013/12/01` for records sourced from DDV."
      }]
    },
    {
      "id" : "Immunization.meta.security",
      "path" : "Immunization.meta.security",
      "short" : "[DA] Privatmarkering",
      "mapping" : [{
        "identity" : "dk-core-immunization-ddv",
        "map" : "Vaccination.NegativeConsentIndicator",
        "comment" : "`NegativeConsentIndicator = true` is a citizen private-marking (not a refusal); the vaccination is still effectuated. Carried as `meta.security = http://terminology.hl7.org/CodeSystem/v3-Confidentiality#R`, mirroring DkCorePatient. Only visible via værdispring/consent."
      }]
    },
    {
      "id" : "Immunization.identifier",
      "path" : "Immunization.identifier",
      "slicing" : {
        "discriminator" : [{
          "type" : "value",
          "path" : "system"
        }],
        "description" : "Slice identifier by system to carry the DDV VaccinationIdentifier",
        "ordered" : false,
        "rules" : "open"
      }
    },
    {
      "id" : "Immunization.identifier:DdvVaccinationId",
      "path" : "Immunization.identifier",
      "sliceName" : "DdvVaccinationId",
      "short" : "[DA] DDV vaccinationsid",
      "min" : 0,
      "max" : "1",
      "mapping" : [{
        "identity" : "dk-core-immunization-ddv",
        "map" : "Vaccination.VaccinationIdentifier",
        "comment" : "Numeric DDV identifier of the vaccination (positive long)."
      }]
    },
    {
      "id" : "Immunization.identifier:DdvVaccinationId.system",
      "path" : "Immunization.identifier.system",
      "min" : 1,
      "fixedUri" : "http://vaccinationsregister.dk/schemas/2013/12/01/VaccinationIdentifier"
    },
    {
      "id" : "Immunization.identifier:DdvVaccinationId.value",
      "path" : "Immunization.identifier.value",
      "min" : 1
    },
    {
      "id" : "Immunization.status",
      "path" : "Immunization.status",
      "short" : "Status of the vaccination - an administered vaccination is completed",
      "mapping" : [{
        "identity" : "dk-core-immunization-ddv",
        "map" : "Vaccination.ActiveStatus",
        "comment" : "`ActiveStatus = true` (Status=A) is `completed`; `ActiveStatus = false` (Status=D, deleted) is `entered-in-error`. `ActiveStatus` is a deletion marker, not a clinical status: a Vaccination may exist in several versions with Status=A, and on deletion the latest version gets Status=D. A `VaccinationCredibility` of `Slettet` (deleted) is likewise `entered-in-error` - it is a deletion, not an origin. DDV does not record refusals/omissions, so `not-done`/`statusReason` cannot be derived."
      }]
    },
    {
      "id" : "Immunization.statusReason",
      "path" : "Immunization.statusReason",
      "short" : "Reason the vaccination was not administered - not used by this profile"
    },
    {
      "id" : "Immunization.vaccineCode",
      "path" : "Immunization.vaccineCode",
      "mapping" : [{
        "identity" : "dk-core-immunization-ddv",
        "map" : "Vaccination.Vaccine",
        "comment" : "Structured DDV `Vaccine` (VaccineName + ATC + Disease[] + SSIDrug[] + …). `SSIDrug[]` (SSI-defined medicinal products) has no home on the R4 `Immunization` resource and is not mapped."
      }]
    },
    {
      "id" : "Immunization.vaccineCode.coding",
      "path" : "Immunization.vaccineCode.coding",
      "slicing" : {
        "discriminator" : [{
          "type" : "value",
          "path" : "system"
        }],
        "description" : "Slice vaccineCode.coding by system to accommodate ATC or SNOMED CT coding alongside the DDV VaccineName free text",
        "ordered" : false,
        "rules" : "open"
      }
    },
    {
      "id" : "Immunization.vaccineCode.coding:ATC",
      "path" : "Immunization.vaccineCode.coding",
      "sliceName" : "ATC",
      "short" : "WHO ATC code for the vaccine, descending from J07",
      "min" : 0,
      "max" : "1",
      "binding" : {
        "strength" : "required",
        "valueSet" : "http://hl7.dk/fhir/core/ValueSet/dk-core-vaccine-atc-codes"
      },
      "mapping" : [{
        "identity" : "dk-core-immunization-ddv",
        "map" : "Vaccination.Vaccine.ATC.Code / ATC.Text",
        "comment" : "WHO ATC code, which must descend from J07 - see the profile documentation on vaccine coding."
      }]
    },
    {
      "id" : "Immunization.vaccineCode.coding:ATC.system",
      "path" : "Immunization.vaccineCode.coding.system",
      "min" : 1,
      "fixedUri" : "http://www.whocc.no/atc"
    },
    {
      "id" : "Immunization.vaccineCode.coding:ATC.code",
      "path" : "Immunization.vaccineCode.coding.code",
      "min" : 1
    },
    {
      "id" : "Immunization.vaccineCode.coding:SCTVaccineCode",
      "path" : "Immunization.vaccineCode.coding",
      "sliceName" : "SCTVaccineCode",
      "short" : "SNOMED CT code for the vaccine",
      "min" : 0,
      "max" : "1"
    },
    {
      "id" : "Immunization.vaccineCode.coding:SCTVaccineCode.system",
      "path" : "Immunization.vaccineCode.coding.system",
      "min" : 1,
      "patternUri" : "http://snomed.info/sct"
    },
    {
      "id" : "Immunization.vaccineCode.coding:SCTVaccineCode.code",
      "path" : "Immunization.vaccineCode.coding.code",
      "min" : 1
    },
    {
      "id" : "Immunization.vaccineCode.coding:DdvVaccine",
      "path" : "Immunization.vaccineCode.coding",
      "sliceName" : "DdvVaccine",
      "short" : "[DA] DDV vaccineid",
      "min" : 0,
      "max" : "1",
      "mapping" : [{
        "identity" : "dk-core-immunization-ddv",
        "map" : "Vaccination.Vaccine.VaccineIdentifier",
        "comment" : "SSI numeric vaccine identifier."
      }]
    },
    {
      "id" : "Immunization.vaccineCode.coding:DdvVaccine.system",
      "path" : "Immunization.vaccineCode.coding.system",
      "min" : 1,
      "fixedUri" : "http://vaccinationsregister.dk/schemas/2013/12/01/VaccineIdentifier"
    },
    {
      "id" : "Immunization.vaccineCode.coding:DdvVaccine.code",
      "path" : "Immunization.vaccineCode.coding.code",
      "min" : 1
    },
    {
      "id" : "Immunization.vaccineCode.text",
      "path" : "Immunization.vaccineCode.text",
      "mapping" : [{
        "identity" : "dk-core-immunization-ddv",
        "map" : "Vaccination.Vaccine.VaccineName",
        "comment" : "Free-text product name (≤100 chars)."
      }]
    },
    {
      "id" : "Immunization.patient",
      "path" : "Immunization.patient",
      "type" : [{
        "code" : "Reference",
        "targetProfile" : ["http://hl7.dk/fhir/core/StructureDefinition/dk-core-patient"]
      }],
      "mapping" : [{
        "identity" : "dk-core-immunization-ddv",
        "map" : "Patient",
        "comment" : "Vaccinated patient (CPR reference in DDV)."
      }]
    },
    {
      "id" : "Immunization.occurrence[x]",
      "path" : "Immunization.occurrence[x]",
      "mapping" : [{
        "identity" : "dk-core-immunization-ddv",
        "map" : "Vaccination.EffectuatedDateTime / Vaccination.Effectuated.EffectuatedDateTime",
        "comment" : "Time the vaccination was administered."
      }]
    },
    {
      "id" : "Immunization.recorded",
      "path" : "Immunization.recorded",
      "mapping" : [{
        "identity" : "dk-core-immunization-ddv",
        "map" : "Vaccination.Created.CreatedDateTime",
        "comment" : "Time the vaccination record was created in DDV."
      }]
    },
    {
      "id" : "Immunization.primarySource",
      "path" : "Immunization.primarySource",
      "short" : "Whether the record was captured by the party that administered the vaccination",
      "mapping" : [{
        "identity" : "dk-core-immunization-ddv",
        "map" : "Vaccination.IsPrevious",
        "comment" : "`IsPrevious = true` is `primarySource = false`: the effectuation happened at a different time, place and/or by a different person than the registration - e.g. vaccinations received abroad or before DDV registration became legally required. Such records may be created by health professionals or by the citizen; which one is reflected in `VaccinationCredibility`. A registration made by the administering party is `primarySource = true`."
      }]
    },
    {
      "id" : "Immunization.reportOrigin",
      "path" : "Immunization.reportOrigin",
      "short" : "Source of the record when it was not captured by the administering party",
      "mapping" : [{
        "identity" : "dk-core-immunization-ddv",
        "map" : "Vaccination.VaccinationCredibility",
        "comment" : "Credibility/origin of a secondarily reported registration, used when `primarySource = false`. Code with an `immunization-origin` concept where one corresponds and carry the DDV wording in `reportOrigin.text`. Enum values: `Oprettet af læge / medhjælp`; `Oprettet af borger` (`recall`); `Udleveret på apotek`; `Udleveret på apotek og godkendt af læge`; `Oprettet af læge eller oprettet af borger og godkendt af læge`; `Oprettet på baggrund af data fra Sygesikringsregisteret` (`jurisdiction`); `Slettet` (not an origin - maps to `status = entered-in-error`)."
      }]
    },
    {
      "id" : "Immunization.lotNumber",
      "path" : "Immunization.lotNumber",
      "short" : "Vaccine lot number. Also known as batch number",
      "mapping" : [{
        "identity" : "dk-core-immunization-ddv",
        "map" : "Vaccination.BatchNumber",
        "comment" : "Lot / batch number. Always recorded in DDV, regardless of what a given exchange exposes. DDV, as the centrally governed system of record, carries responsibility for tracing adverse events and product defects."
      }]
    },
    {
      "id" : "Immunization.performer.actor",
      "path" : "Immunization.performer.actor",
      "short" : "Who administered the vaccination - a structured reference is preferred over a free-text display",
      "type" : [{
        "code" : "Reference",
        "targetProfile" : ["http://hl7.dk/fhir/core/StructureDefinition/dk-core-practitioner",
        "http://hl7.dk/fhir/core/StructureDefinition/dk-core-practitioner-role",
        "http://hl7.dk/fhir/core/StructureDefinition/dk-core-organization"]
      }],
      "mapping" : [{
        "identity" : "dk-core-immunization-ddv",
        "map" : "Vaccination.Effectuated.EffectuatedByName / AuthorisationIdentifier / EffectuatedByOrganisationName / Number",
        "comment" : "Who effectuated the vaccination. DDV often provides this as free text (`EffectuatedByName`, max 200 characters); map to `actor.display` when no structured reference is available, or resolve `AuthorisationIdentifier` (autorisationsnummer) / `EffectuatedByOrganisationName` / `Number` / `Type` to a DkCorePractitioner / DkCoreOrganization reference where possible."
      }]
    },
    {
      "id" : "Immunization.note",
      "path" : "Immunization.note",
      "short" : "Additional information about the vaccination without a dedicated element",
      "comment" : "Do not use `note` for information that has a dedicated element. Provenance of the registration belongs in `primarySource` / `reportOrigin`, and a planned next dose belongs in a plan element referenced by this resource - see the profile documentation.",
      "mapping" : [{
        "identity" : "dk-core-immunization-ddv",
        "map" : "Vaccination.CoverageDuration",
        "comment" : "`CoverageDuration` is not a structured duration in the DDV interface and must not be parsed as a computable next-dose-due. `Vaccination.ConfirmedByPrescriptionServer` is deliberately not mapped - it is subsumed by `VaccinationCredibility`, which is carried in `reportOrigin`."
      }]
    },
    {
      "id" : "Immunization.protocolApplied",
      "path" : "Immunization.protocolApplied",
      "short" : "Vaccination course or series that the administration is part of",
      "mapping" : [{
        "identity" : "dk-core-immunization-ddv",
        "map" : "Vaccination.EffectuatedPlannedItem",
        "comment" : "When the effectuation is part of a planned vaccination course/series, course information is found in the DDV `EffectuatedPlannedItem` element."
      }]
    },
    {
      "id" : "Immunization.protocolApplied.targetDisease",
      "path" : "Immunization.protocolApplied.targetDisease",
      "mapping" : [{
        "identity" : "dk-core-immunization-ddv",
        "map" : "Vaccination.Vaccine.Disease[]",
        "comment" : "Target disease(s) with optional DiseaseIdentifier + DiseaseName(DK) + ATC."
      }]
    }]
  }
}

```
