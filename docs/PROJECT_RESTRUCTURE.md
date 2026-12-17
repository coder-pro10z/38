# Project Architecture Restructure (v2.0)

## Overview
To improve maintainability and developer ergonomics, the project transitioned from a flat root-directory architecture to a standard segmented layout.

## Structural Changes
The following core directories were established:

### `data/`
- Serves as the central repository for all JSON datasets, configurations, and generated outputs.
- **Key Files**: `scenarios.json`, `merged.json`, `glossary.json`, `category_config.json`, etc.
- **Frontend Fetch**: The `index.html` dashboard now requests these files via `data/[filename].json`.

### `scripts/`
- Houses all Node.js utility scripts responsible for generating, extracting, compiling, and merging the datasets.
- **Refactoring**: All internal paths within these scripts dynamically resolve dataset locations using `path.join(__dirname, '../data')` and documentation locations using `path.join(__dirname, '../docs')`.

### `docs/`
- Centralized location for all supplementary project documentation (`.md` and `.txt`), excluding the root `README.md`.
- Maintains architectural specs, bug backlogs, UI designs, and interview question schemas.

## Developer Workflow Impact
- **Running Pipeline Scripts**: All data pipeline scripts must now be executed from the root using the `scripts/` prefix (e.g., `node scripts/merge_datasets.js`).
- **Serving the App**: The local web server (e.g., Python `http.server` or Node `serve`) should still be executed from the root directory so it can serve `index.html` and resolve `data/` correctly.
