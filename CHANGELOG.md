# Changelog

All notable changes to this specification are listed here.
The format follows [Keep a Changelog 1.1.0](https://keepachangelog.com/en/1.1.0/),
and versions follow [Semantic Versioning 2.0.0](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.1.2] - 2026-12-16

### Changed

- The Party model imports release v0.2.0 of the data types model, whose copy replaces `model/imports/data-types.yaml` unchanged.
- The Party model no longer defines its own `LanguageTag` type and uses the one of the data types model, which has the same pattern (DAT-090, DAT-096).
- The generated OWL file names the type `dat:LanguageTag` instead of `party:LanguageTag`. The other generated files do not change.
- The schema holds the version 0.1.2 of this release in its `version` slot, as DMO-060 asks; it held 0.1.0 since the first release. The generated JSON Schema and OWL files carry the new number.
- The `model` job of the continuous integration installs its tools from the hash-pinned lock of the action `setup-example-tools` of `fpsot-org/GitHub-Actions`. `model/requirements.txt` names the same releases, with SQLAlchemy 2.1.10 instead of 2.1.6; the generated files do not change.

## [0.1.1] - 2026-11-18

### Changed

- The background on the principles page cites only the public Apache OFBiz model; the reference to a book is removed.

### Fixed

- The model check sorts the indexes that the SQL generator emits for each table, so the generated file no longer changes between runs, and it now fails when a generator in a pipe fails.

## [0.1.0] - 2026-11-07

### Added

- Principles DMO-001 to DMO-006: models describe data, not behavior; every part is optional and replaceable; no storage, product or module is required; universal data model patterns as Apache OFBiz implements them.
- LinkML rules DMO-010 to DMO-017: one source per model, schema metadata, import of the data types model, descriptions, generated JSON Schema, SQL, OWL and SHACL files, a drift check in the continuous integration, a fixed LinkML release, and examples.
- Name, key and type rules DMO-020 to DMO-024: class names, UUID keys, references, validity intervals with the mapping from OFBiz fromDate and thruDate, and data types.
- Code and contact rules DMO-030 to DMO-036: codes bound to vocabularies, names of persons and organizations, postal addresses, telephone numbers, email addresses and sensitive data.
- Party rules DMO-040 to DMO-047: party, person, organization, party role, party relationship, contact mechanisms, identifications and classifications.
- Audit, history and extension rules DMO-050 to DMO-057, with one extensions object per jurisdiction.
- Version rules DMO-060 to DMO-064, and persistence rules DMO-070 to DMO-073 with the planned tooling.
- LinkML Party model `model/party.yaml`, its generated files, a copy of the data types model, an example Québec profile, examples and the test script `model/test-model.sh`, which checks each example with LinkML, the generated JSON Schema and the generated SHACL shapes.
- Class diagram of the Party subject area, in English and French, under `diagrams/`.
- A `model` job in the continuous integration that runs the test script, as a required check of the main branch (DMO-015), with the tools pinned in `model/requirements.txt`.
- Comparison data for thirteen topics, with Canada and Québec rows.
- How-to guide that builds a small Party example.

[Unreleased]: https://github.com/fpsot-org/fpsot-spec-data-models/compare/v0.1.2...HEAD
[0.1.2]: https://github.com/fpsot-org/fpsot-spec-data-models/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/fpsot-org/fpsot-spec-data-models/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/fpsot-org/fpsot-spec-data-models/releases/tag/v0.1.0
