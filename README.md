# License Audit

Detect license conflicts in your npm dependencies. Upload or paste `package.json` to scan.

**[Live Demo →](https://yurukusa.github.io/license-audit/)**

## Features

- Fetch license info from npm registry API for all dependencies
- SPDX-compliant categorization: permissive, weak-copyleft, copyleft, public domain, unknown
- Conflict detection: GPL in non-GPL projects, AGPL, Apache+GPL-2.0 incompatibility
- Donut chart visualization + filterable table
- CSV export and clipboard report
- Drag-and-drop file upload

## Usage

1. Upload or paste your `package.json`
2. Click "Scan" to fetch license data from npm
3. Review conflicts and category breakdown

## Tech

- Single HTML file, vanilla JavaScript
- No dependencies, no build step
- Uses npm registry API (no auth required)

## Part of [Dev Toolkit](https://yurukusa.github.io/dev-toolkit/)

431 free developer tools. No signup, no ads, no tracking.

## License

MIT
