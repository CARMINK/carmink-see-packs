# CARM’INK SEE — Cognitive Packs

A public repository for authoring, reviewing and distributing external cognitive education Packs for CARM’INK SEE.

A Pack is a versioned JSON artifact containing knowledge and, when supported by the target SEE environment, governed Procedures. A Pack can provide education; it does not install executable code, grant permissions or establish competence.

## Contents

- [Foundation Packs](packs/foundation/): reusable knowledge and education intended for multiple domains.
- [Domain Packs](packs/domain/): education specific to a profession, subject or operating context.
- [Example](examples/knowledge-example.json): illustrative knowledge-only artifact, not a production Pack.
- [Pack format](docs/PACK-FORMAT.md): public artifact fields and authoring rules.
- [How to author and import a Pack](HOWTO.md)
- [Contribution guidelines](CONTRIBUTING.md)
- [Agent instructions](AGENTS.md): guidance for human and AI-assisted authors.

## Getting started

1. Read the format and authoring guide.
2. Choose a narrow educational objective and identify reliable sources.
3. Create or revise a versioned JSON artifact.
4. Check its structure, educational quality and compatibility requirements.
5. Have an authorized operator preview, import, install and activate it using the target SEE environment's supported Pack workflow.

A fresh SEE environment may have no Packs installed. Published files in this repository are not automatically installed, active, authorized or compatible with any particular environment.

## Repository layout

Store distributable candidate versions as:

```text
packs/foundation/<packId>/<version>.json
packs/domain/<packId>/<version>.json
```

Each file is a complete, standalone JSON manifest. Keep examples separate. Never overwrite a released version with different content.

## Compatibility and status

This repository documents the public artifact format. The target SEE import preview and authorized runtime validation are the authority for compatibility and eligibility. A JSON syntax check alone cannot establish either.

The starter repository contains an illustrative example, not an approved Foundation or Domain curriculum.

## License

The original educational Packs, examples and documentation in this repository are distributed under the **Creative Commons Attribution 4.0 International license (CC BY 4.0)**, except where an item expressly identifies separately licensed or public-domain material.

- [Full license text](LICENSE)
- [Official license information](https://creativecommons.org/licenses/by/4.0/)

You may use, share, adapt and redistribute the licensed material, including for commercial purposes, subject to the license terms. Give appropriate credit, link to the license, preserve applicable attribution notices and indicate changes. No endorsement is implied.

Suggested attribution (adjust to reflect the named contributors and original sources):

> [Pack title or ID], version [version], by [credited contributors], CARM’INK SEE — Cognitive Packs, CC BY 4.0, [public source URL]. [Describe modifications, if any.]

Contributors retain their rights and make their accepted contributions available under CC BY 4.0 to the extent they hold those rights. Preserve any applicable third-party notices. This license does not grant rights to the separate SEE application, proprietary implementation or CARM’INK trademarks.
