# Risk Register

## Active Risks

| ID | Severity | Risk | Mitigation | Status |
|----|----------|------|------------|--------|
| R1 | HIGH | Script loading order change may break dependencies | Preserved exact original script order in index.html. All window.* globals maintained. | Mitigated |
| R2 | HIGH | CSS specificity changes from consolidation | Kept all original selectors. Merged !important only where frost-theme was redundant. | Mitigated |
| R3 | MEDIUM | Patch chain integrity after file splitting | All patches kept in patches-merged.js in original order. Final patches in separate files loaded last. | Mitigated |
| R4 | MEDIUM | Missing HTML elements after body restructuring | Compared all DOM IDs between original and new index.html. All elements preserved. | Mitigated |
| R5 | LOW | CSS variable consolidation may have naming conflicts | All 4 :root blocks merged with no conflicts (each had unique variable names). | Resolved |
| R6 | MEDIUM | Browser caching of individual files vs single file | Multiple small files may increase initial load time. Recommend HTTP/2 or bundler for production. | Accepted |
| R7 | LOW | Line extraction boundaries may cut code mid-expression | Verified using script tag boundaries from grep. Each file starts/ends at exact `<script>`/`</script>` lines. | Resolved |

## Resolved Risks

| ID | Risk | Resolution |
|----|------|------------|
| R8 | Dead code removal may break hidden dependencies | Deferred dead code removal. All code preserved as-is for behavior equivalence. |
| R9 | TypedArray world data migration may corrupt saves | Deferred to future phase. Current extraction preserves original Array-of-Arrays structure. |
