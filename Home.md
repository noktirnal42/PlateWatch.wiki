# PlateWatch

PlateWatch is an open-source, on-device-first fleet accountability system for macOS, iOS, watchOS, and a CloudKit-backed reference server.

The project is intentionally fleet-focused. It is not a DMV lookup service, a private-person identification system, or a hosted camera archive. Evidence and enrichment are bounded by the project’s legal/ethics rules and every published enrichment requires a source citation.

## Start here

- [Getting Started](Getting-Started)
- [Hub Operations](Hub-Operations)
- [Officer Research](Officer-Research)
- [Model and Dataset Status](Model-and-Dataset-Status)

## Current status

The macOS Hub builds successfully from `main`. Records & FOIA → People includes public-capacity officer research, weekly automation, cited findings, officer-file archive import/export, documents and exhibits, and review-boundary controls. The workflow remains human-reviewable: research produces pending leads and does not silently confirm identity or findings.

The state plate classifier has a measured baseline, but it is not registered or wired into evidence decisions. See [Model and Dataset Status](Model-and-Dataset-Status) for the current coverage and real-photo results.

## Source repository

[PlateWatch on GitHub](https://github.com/noktirnal42/PlateWatch)
