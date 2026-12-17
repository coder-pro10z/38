# Single Source of Truth (SSOT) Architecture Plan

## Goal
Consolidate the fragmented JSON datasets into a single, unified database (`database.json`). Instead of loading 6 different JSON files dynamically, the frontend will fetch this master database once and handle dataset switching natively in-memory via array filtering.

## Open Questions
> [!IMPORTANT]
> **Progress Tracking Migration**: Currently, user progress (Done/Review/Revisit) is segregated per dataset (e.g., `hexaview_r1_ratings`). With an SSOT, I recommend **unifying the ratings** using the unique Question ID (`Q0001` - `Q0254`) as the key. This means if you mark a question as "Done" in one interview deck, it will carry over when you view that same question in the default list. **Do you approve this unified tracking?**

> [!WARNING]
> **Data Pipeline Scripts**: Since we are establishing a single `database.json`, the old data pipeline scripts that merged and generated these files (`scripts/merge_datasets.js`, `scripts/generate_hexaview_json.js`, etc.) will become obsolete because developers will now edit the SSOT directly. **Should I delete these scripts, or move them to an `archive/` folder for historical reference?**

## Proposed Changes

### 1. Data Consolidation (`data/`)
- Rename `data/merged.json` to `data/database.json`. This will become the master SSOT.
- Delete the fragmented raw files: 
  - `scenarios.json`
  - `hexaview_r1.json`
  - `hexaview_r2.json`
  - `noventiq_r1.json`
  - `infra_azure.json`
  - `infinite_locus.json`
  - `infinite_locus_interview.json`
  - `hr_behavioral.json`

### 2. Frontend Refactor (`index.html`)
- **Global Initialization**: Modify the startup logic to fetch `data/database.json` exactly once and store it in memory (`window.globalDatabase`).
- **Dataset Switching**: Completely rewrite the `selectDataset(type)` function. Remove all 7 `fetch()` calls. Instead, filter `window.globalDatabase` on the fly:
  - If `type === 'merged'`, return the entire array.
  - If `type === 'hexaview_r1'`, return `globalDatabase.filter(q => q.sourceDataset === 'hexaview_r1')`.
- **State Management**: Refactor `ratings` logic to load and save to a single `global_interview_ratings` localStorage key, tracking progress strictly by `q.id`.

### 3. Cleanup & Documentation
- Handle the obsolete Node.js pipeline scripts based on your answer to the open question above.
- Update `README.md` and `docs/PROJECT_RESTRUCTURE.md` to document the SSOT architecture and the removal of the multi-file compilation step.

## Verification Plan
### Automated Tests
- N/A (Frontend driven)

### Manual Verification
1. Start the local server (`python3 -m http.server 8000`).
2. Open the dashboard and verify that all 254 questions load instantly.
3. Use the Interviews dropdown to switch between Hexaview, Noventiq, Azure Infra, etc. Verify that the UI correctly filters the questions instantly with zero network requests.
4. Mark a question as "Done" in the Hexaview deck, switch to the "All Questions" deck, and verify that the question is still marked as "Done".
