# How to author and revise a Cognitive Pack

This guide covers the public Cognitive Pack workflow for [CARM’INK SEE](https://carmink.com). For questions about the technology, prospective use cases or research collaboration, [contact CARM’INK](https://carmink.com/contact).

## 1. Define the objective

Write down what the learner should understand or be able to do after receiving the education. Choose Foundation for reusable cross-domain education or Domain for subject-specific education. Prefer a coherent Pack over many tiny Packs; split when the audience, versioning or dependencies genuinely differ.

Identify authoritative public sources, their rights or licenses, the intended scope, and any target-environment requirements. The repository uses CC BY 4.0. Use original education, suitably licensed material, or material you can lawfully use and distribute; do not assume that a publicly available source is reusable. Do not infer the available operations, tags, ontology profiles or capabilities from a name alone.

## 2. Author the JSON

Read [the Pack format](docs/PACK-FORMAT.md) and use the [knowledge-only example](examples/knowledge-example.json) as a structural starting point.

- Use a stable Pack ID and a new version for each released revision.
- Write clear, self-contained educational items with stable keys and explicit applicability tags.
- Explain concepts, prerequisites, limitations, counterexamples and when clarification is necessary where relevant. Avoid repeated rules, boilerplate and application-specific workarounds.
- Use Procedures only when the target's supported operation intent and requirements are established. Do not invent executable behavior or represent unreviewed content as validated.
- Declare real dependencies and requirements, not aspirational ones.
- Record the Pack's license, attribution, and appropriate public source references in provenance. Preserve applicable third-party notices and identify any adapted content. The repository's provenance conventions are editorial metadata, not new runtime requirements.
- Where appropriate, include the public CARM’INK project website and contact links in the existing provenance string map, as described in the Pack format. Keep those links separate from educational content and do not confuse them with an item's factual sources, author attribution or runtime requirements.
- Keep content independent of specific user accounts, deployment addresses and private datasets.

Save as UTF-8 JSON. For this repository, prefer English for shared educational content, unless a documented educational purpose calls for another language. This is an authoring convention, not a guarantee of runtime language support.

## 3. Check locally

For example, with Python 3 installed:

```bash
python3 -m json.tool packs/foundation/<packId>/<version>.json >/dev/null
```

Replace the placeholder path with the actual file. This command checks JSON syntax only; it is not a SEE Pack validator. Review the [format](docs/PACK-FORMAT.md) and the [contribution checklist](CONTRIBUTING.md) as well.

Record whether each requirement is source-confirmed, target-confirmed, or still unknown. No tools or scripts that connect to SEE are required for ordinary authoring.

## 4. Preview and import

Using an authorized SEE account, follow the target environment's supported Pack workflow:

1. Preview the exact JSON file. Review errors, warnings, dependency and scope compatibility.
2. Resolve issues before continuing. If bytes change, preview again.
3. Import the same bytes that passed preview, following the interface's integrity requirements.
4. Wait for the import operation to finish if asynchronous.
5. Install and activate only with explicit authorization and satisfied requirements.
6. Verify that the intended knowledge or Procedure is available and behaves as expected within the authorized scope.

Do not confuse repository review, preview, import, installation, activation and observed cognitive behavior. Report each independently. Do not publish session details or runtime logs.

## 5. Correct an existing Pack

Obtain the original file and requested change. Preserve Pack identity, stable item keys and unaffected content. Do not silently replace any released version. Use a new version, review dependency compatibility and provide a short change summary.

For a new Pack or revision, return the actual JSON file, its identity/version, the educational scope, relevant checks, known limitations and any target preview/runtime validation still required. Keep review notes outside the import artifact.
