# Public Cognitive Pack file format

This guide describes the external file contract. It is not a formal JSON Schema or a replacement for validation in the target SEE environment. Environment-dependent identifiers must be confirmed before operational use.

For an introduction to the wider CARM’INK SEE research and engineering initiative, visit the [official CARM’INK website](https://carmink.com). For collaboration or questions about SEE and Pack use cases, see the [official contact page](https://carmink.com/contact).

## Artifact

- One direct JSON object; do not wrap it in a manifest envelope.
- UTF-8, recommended extension `.json`.
- Maximum size: 10 MiB.
- At least one content item.
- `version` identifies the Pack version, not a format version.

## Manifest fields

| Field | Type | Required | Meaning |
| --- | --- | --- | --- |
| `packId` | string | Yes | Stable nonblank logical identifier |
| `version` | string | Yes | Nonblank Pack version; immutable once published |
| `type` | string | Yes | `FOUNDATION` or `DOMAIN` |
| `provenance` | object of strings | No | Author, public source or other provenance references |
| `ontologyProfileDependencies` | string array | No | Exact required ontology-profile identities |
| `requiredCapabilityClasses` | string array | No | Exact required capability identities recognized by target |
| `verificationExpectations` | string array | No | Verification expectations, not evidence of verification |
| `constraints` | object of strings | No | Supported scope, governance and dependency declarations |
| `content` | array of objects | Yes | Nonempty list of uniquely keyed education items |

Optional maps and arrays may be supplied empty. Map keys and string values in the manifest string maps must be nonblank. Array values should be distinct and nonblank.

## Public repository provenance conventions

For original contributions licensed under CC BY 4.0, record the following string entries in the existing `provenance` map when preparing repository artifacts:

```json
{
  "license": "CC-BY-4.0",
  "licenseUrl": "https://creativecommons.org/licenses/by/4.0/",
  "attribution": "Name of the author or credited contributors"
}
```

Record appropriate public source references and changes for adapted material, including any separately applicable rights and attribution notices. Additional provenance entries must have string values. Where item-specific credits are necessary, provide them in the existing structured content or accompanying repository documentation and keep them tied to the relevant items. Do not record private details.

For new candidate artifacts distributed through this repository, the following optional string entries can identify the public project and make its official channels discoverable when a Pack is shared independently:

```json
{
  "repository": "https://github.com/CARMINK/carmink-see-packs",
  "projectWebsite": "https://carmink.com",
  "projectContact": "https://carmink.com/contact"
}
```

These entries belong inside the existing `provenance` map. They describe the distribution project, not the authorship of third-party material, the factual source of individual educational claims, or an endorsement. They carry no runtime semantics, create no network dependency, and impose no obligation to contact CARM’INK or visit its website. Do not rewrite an immutable published Pack version to add these links.

These are public-repository authoring conventions, not mandatory fields added to the SEE schema. They neither prove that rights were obtained nor alter runtime governance. See [CONTRIBUTING.md](../CONTRIBUTING.md) and [LICENSE](../LICENSE).

## Content item fields

| Field | Type | Required | Meaning |
| --- | --- | --- | --- |
| `itemKey` | string | Yes | Nonblank key unique within the Pack |
| `contentKind` | string | Yes | `KNOWLEDGE` or `PROCEDURE` |
| `unitType` | string | Yes | Nonblank knowledge unit type; Procedure requires `GOVERNED_PROCEDURE` |
| `text` | string | Yes | Nonblank educational text |
| `structuredFields` | object | No | Structured JSON content with a documented purpose |
| `governedProcedure` | object | Conditional | Empty or omitted for Knowledge; required and nonempty for Procedure |
| `applicabilityTags` | string array | Yes | Nonempty applicability labels; use confirmed tags |

Applicability tags are normalized to uppercase. Prefer consistent ordering and deduplication. Use stable keys and deterministic item ordering. An open string field does not mean every string has supported runtime semantics.

## Governed Procedures

For a `PROCEDURE` item, use `unitType: "GOVERNED_PROCEDURE"`. The `governedProcedure` object accepts:

| Field | Type | Required |
| --- | --- | --- |
| `reference` | nonblank string, unique in Pack | Yes |
| `operationIntent` | nonblank string, supported by target | Yes |
| `validationStatus` | `CANDIDATE` or `VALIDATED` | Yes |
| `minimumMaturity` | `UNKNOWN`, `ASSISTED`, `LEARNED`, `TRUSTED`, `AUTONOMOUS` | No |
| `version` | string | No |
| `ontologyType` | string | No |
| `requiredCapabilities` | string array | No |
| `conditions` | object of strings | No |
| `complete` | boolean | No |
| `primitiveComposition` | boolean | No |
| `requiresHumanKnowledge` | boolean | No |
| `requiresEngineering` | boolean | No |
| `requiresResource` | boolean | No |

Use the exact supported operation intent and capability names supplied by the target environment or an authorized maintainer. A label merely passing structural validation is not proof of operation support. Use `VALIDATED` only with appropriate review evidence. Procedure metadata does not implement a capability; do not add invented input/output contract fields to the manifest.

## Scope, governance and dependencies

Use one concrete sector in `constraints.sector` when authoring. Blank or `ALL` is invalid. The current documented fallback is `default` if omitted; this does not imply access in all sectors. Confirm the target sector and eligibility.

The following governance declarations are supported:

```json
{
  "security": "CORE_IAM_AND_POLICY",
  "competence": "NOT_GRANTED_BY_PACK",
  "constitutionalOverride": "FORBIDDEN"
}
```

These declarations preserve runtime authority; they cannot grant privileges, readiness, competence or override policy.

When genuinely needed, use `dependsOnPacks` (or `requiresPacks`, not both) and/or `compatibleWith` in the constraints map. Their values are comma-separated exact `packId@version` identities. Required dependencies must be available as published versions and active before dependent activation. Compatibility references must be available as published versions. Do not declare hypothetical dependencies.

## Versioning and integrity

Use readable, stable IDs; semantic-style versions such as `1.0.0` are the repository convention. The import artifact has no declared digest or contract-version field. The target SEE environment calculates integrity information. Do not hand-edit a released artifact, even for formatting. Corrections require a new version; preview and import must use identical bytes.

See [the example](../examples/knowledge-example.json) for the complete structure of a simple Knowledge artifact. It is illustrative and has not been runtime validated.
