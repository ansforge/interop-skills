# interop-skills

*Version française : [README.md](README.md)*

Health interoperability skills for France, packaged as a [Claude Code](https://claude.com/claude-code) plugin and usable by any compatible AI assistant (Claude, Mistral, ...), maintained by the ANS (Agence du Numérique en Santé / French Digital Health Agency).

## What is this for?

If you implement or produce FHIR resources in France (API, FHIR server, storage, batch...), these skills help your AI assistant (Claude, Mistral, or other) find **the right spec at the right time**: which FHIR version to use, existing IG for your use case, French terminologies, CI-SIS governance — rather than reinventing a solution that already has a specification, or building on an outdated one.

## Available skills

- **[fhir-france-implementer-en](fhir-france-implementer-en/SKILL.md)** — For developers who implement or produce FHIR resources (API, FHIR server, storage, batch...): which FHIR version to use (R4/R5/R6, EHDS alignment), catalogue of published IGs (FR Core, ANS guides, OSIRIS...), terminologies (SMT, NOS), CI-SIS governance. Does not cover IG authoring/publishing (FSH/SUSHI, release) — see `fhir-france-ig-builder-en` below.
- **[fhir-france-implementer](fhir-france-implementer/SKILL.md)** — Synchronized French twin of `fhir-france-implementer-en`, same content, same sources.
- **[fhir-france-ig-builder-en](fhir-france-ig-builder-en/SKILL.md)** — For French FHIR IG authors/editors: starting an IG from the ANS template repo, FSH/SUSHI conventions (naming, aliases, bindings), Git/GitHub workflow (branch + PR, ANS template), release preparation (CI-SIS status ↔ `sushi-config.yaml`/`publication-request.json` mapping, change-log, milestones). Does not cover consuming already-published FHIR resources — see `fhir-france-implementer-en` above.
- **[fhir-france-ig-builder](fhir-france-ig-builder/SKILL.md)** — Synchronized French twin of `fhir-france-ig-builder-en`, same content, same sources.

## Installation

### Via the Claude Code plugin marketplace (recommended)

```
claude plugin marketplace add ansforge/interop-skills
claude plugin install fhir-france-implementer-en@interop-skills
```

To write or publish a FHIR IG, also install (or install instead) the `fhir-france-ig-builder-en` skill:

```
claude plugin install fhir-france-ig-builder-en@interop-skills
```

Or, in an interactive Claude Code session:

```
/plugin marketplace add ansforge/interop-skills
/plugin install fhir-france-implementer-en@interop-skills
/plugin install fhir-france-ig-builder-en@interop-skills
```

The French versions install the same way (`fhir-france-implementer`, `fhir-france-ig-builder`). Install only one language per skill: the French and English versions are twins.

### Manual installation (without the plugin system)

Clone or copy the folder of the skill you want (`fhir-france-implementer-en/` or `fhir-france-ig-builder-en/`, or their French versions) into your Claude Code skills directory:

- For all your projects: `~/.claude/skills/<skill-name>/`
- For a given project: `<your-project>/.claude/skills/<skill-name>/`

## Contributing

A use case not covered by an existing IG? Before designing an ad hoc solution, write a **statement of need** (*expression de besoin*) to the ANS — the official entry point of the CI-SIS governance process (see `fhir-france-implementer-en/references/gouvernance-cisis.md`).

A spec referenced here has a concrete problem (ambiguity, implementation question, suggestion)? Feedback is welcome via the **GitHub issues of the relevant repo** (e.g. `github.com/ansforge/<repo>/issues`).

To suggest an improvement to these skills themselves, open an issue or a PR on this repository.

## License

This repository is distributed under the Apache License 2.0 — see the [LICENSE](LICENSE) file.
