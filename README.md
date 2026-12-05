# Trace

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24858047.svg)](https://doi.org/10.5281/zenodo.24858047) [![Release](https://img.shields.io/github/v/release/harishindl/trace-matrix)](https://github.com/harishindl/trace-matrix/releases) [![License: MIT](https://img.shields.io/badge/license-MIT-blue)](LICENSE)

**Live tool: https://harishindl.github.io/trace-matrix/**

A traceability matrix that runs in your browser. Link user needs to requirements, requirements to risks and tests, and see at a glance what is not covered yet.

Made for small teams in regulated engineering (medical devices, automotive, machinery) who need design-control traceability before they need, or can afford, a full ALM system.

## Features

- **Project templates**: wearable ECG app (IEC 62304), infusion pump (MDR class IIb), rapid troponin test (IVDR class C), electric power steering ECU (ISO 26262).
- **Hazard library** with 26 typical hazards in seven groups following ISO 14971 Annex C, including AI-specific ones.
- **Pick IDs from a list** when linking needs, requirements, risks and tests, and **paste rows from Excel**.
- **Overview** with verification and coverage figures, and eight gap checks: untested requirements, failing tests, uncontrolled risks, risk controls not yet verified, needs without requirements, requirements without a need, tests that verify nothing, and broken links.
- **Editable tables** for user needs, requirements, risks (severity × probability) and tests. Renaming an ID updates every reference to it.
- **Matrix view**: requirements grouped by user need against tests, colour-coded by result. Click a cell to link or unlink.
- **Export to Excel** (.xlsx with requirements, matrix, user needs, risks and tests on separate sheets), JSON (full project, re-importable) and CSV, or print.
- An example project (a wearable ECG patch) to try it out. Delete and load actions can be undone.

## Privacy

No account, no server, no tracking. The project is stored in your browser's local storage. Export JSON to back it up or share it.

## Not a validated system

Trace is a working tool for planning and reviews. If you use it for records in a certified QMS, validate it for your intended use as your procedures require.

## Method, changes and citation

- **[METHOD.md](METHOD.md)** explains the data model, the risk scoring, the gap checks and the standards they follow.
- **[CHANGELOG.md](CHANGELOG.md)** records what changed in each release.
- To cite this tool, use the DOI [10.5281/zenodo.24858047](https://doi.org/10.5281/zenodo.24858047) (always points to the latest version) or the **"Cite this repository"** button on GitHub.

## Author

Harish Thotli. [LinkedIn](https://www.linkedin.com/in/harishthotli)

MIT licence.
