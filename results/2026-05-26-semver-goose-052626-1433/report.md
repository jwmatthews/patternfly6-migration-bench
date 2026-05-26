# Migration Evaluation Report

**Tool Branch:** `semver/goose/052626-1433`
**Baseline Branch:** `pf-codemods-baseline`
**Evaluation Date:** 2026-05-26

## Summary

| Metric | Value |
|--------|-------|
| Total test cases | 85 |
| Fully correct (score 3) | 61 (71.8%) |
| Partially correct (score 1-2) | 19 (22.4%) |
| Wrong (score 0) | 5 (5.9%) |
| Unchanged files | 18 |
| Better than pf-codemods | 17 |
| Equal to pf-codemods | 38 |
| Worse than pf-codemods | 11 |
| N/A (codemods doesn't fix) | 19 |
| Codemods-fixable matched (≥3) | 46/66 (69.7%) |

## Trend vs Previous Run (2026-05-14)

| Metric | Previous | Current | Change |
|--------|----------|---------|--------|
| Correct (score 3) | 58 | 61 | +3 |
| Partial (score 1-2) | 18 | 19 | +1 |
| Wrong (score 0) | 9 | 5 | **-4** |
| Better than codemods | 18 | 17 | -1 |
| Equal to codemods | 34 | 38 | +4 |
| Worse than codemods | 17 | 11 | **-6** |
| Codemods-fixable rate | 66.7% | 69.7% | +3.0pp |

### Improvements (17 test cases improved)

| TC | Component | Previous | Current | Change |
|----|-----------|----------|---------|--------|
| TC005 | Avatar border | 0 | 3 | **+3** |
| TC007 | Button icon→prop | 0 | 3 | **+3** |
| TC008 | Button isActive | 0 | 3 | **+3** |
| TC011 | Checkbox labelPosition | 0 | 3 | **+3** |
| TC037 | Label overflow | 0 | 3 | **+3** |
| TC046 | MenuToggle icon | 0 | 3 | **+3** |
| TC082 | Toolbar props removed | 0 | 3 | **+3** |
| TC002 | Accordion item markup | 1 | 3 | +2 |
| TC023 | DualListSelector deprecated | 1 | 3 | +2 |
| TC024 | DualListSelector next | 0 | 2 | +2 |
| TC045 | MenuItemAction markup | 1 | 3 | +2 |
| TC053 | NavItem wrapper | 1 | 3 | +2 |
| TC080 | Tokens prefix | 1 | 3 | +2 |
| TC027 | EmptyState header | 2 | 3 | +1 |
| TC040 | Login footer links | 1 | 2 | +1 |
| TC066 | PageSection variant | 1 | 2 | +1 |
| TC079 | Tile deprecated | 2 | 3 | +1 |

### Regressions (13 test cases regressed)

| TC | Component | Previous | Current | Change |
|----|-----------|----------|---------|--------|
| TC029 | FormField typo | 3 | 0 | **-3** |
| TC065 | PageSection nav type | 3 | 0 | **-3** |
| TC084 | Toolbar interface rename | 3 | 0 | **-3** |
| TC013 | Chip→Label | 3 | 1 | -2 |
| TC016 | DataList action | 3 | 1 | -2 |
| TC012 | Chip deprecated | 3 | 2 | -1 |
| TC018 | DragDrop deprecated | 3 | 2 | -1 |
| TC021 | Drawer content color | 2 | 1 | -1 |
| TC030 | FormGroup labelIcon | 3 | 2 | -1 |
| TC050 | MultiContentCard props | 3 | 2 | -1 |
| TC062 | Page section bodywrapper | 1 | 0 | -1 |
| TC070 | Popper appendTo | 3 | 2 | -1 |
| TC081 | Tokens CSS | 3 | 2 | -1 |

## Where Tool Beats pf-codemods (17 cases)

These cases demonstrate unique value — the tool produces better output than the official codemods:

| TC | Component | Score | Notes |
|----|-----------|-------|-------|
| TC009 | Card raised props | 3 | Full PF6 clickable card pattern with CardHeader selectableActions |
| TC015 | ContentHeader rename | 3 | Clean rename without data-codemods marker |
| TC018 | DragDrop deprecated | 2 | Forward-looking migration to DragDropSort API |
| TC027 | EmptyState header | 3 | Clean titleText as plain string, not wrapped in Title |
| TC033 | InvalidObject props | 3 | Clean prop rename without data-codemods marker |
| TC036 | KebabToggle removed | 3 | Full migration to MenuToggle+EllipsisVIcon |
| TC038 | LogSnippet variant | 3 | Type-safe AlertVariant enum vs codemods' 'as any' cast |
| TC042 | Masthead brand/logo | 3 | Complete MastheadLogo + MastheadBrand + MastheadMain wrapping |
| TC046 | MenuToggle icon | 3 | Moved icon to prop; codemods didn't fix this |
| TC047 | MissingPage rename | 3 | Clean rename without data-codemods marker |
| TC048 | Modal deprecated | 3 | Full modern Modal API with ModalHeader/ModalBody/ModalFooter |
| TC053 | NavItem wrapper | 3 | Correctly moved icon to icon prop; codemods left as child |
| TC054 | NotAuthorized props | 3 | Clean rename without data-codemods marker |
| TC066 | PageSection variant | 2 | Better variant mapping but introduced unnecessary wrapper |
| TC079 | Tile deprecated | 3 | Full Card replacement vs codemods' deprecated path |
| TC080 | Tokens prefix | 3 | Correct PF6 semantic token names vs codemods' placeholders |
| TC081 | Tokens CSS | 2 | Updated CSS tokens; codemods left them unchanged |

## Where Tool Falls Short (11 cases)

Priority improvements — these cases are worse than pf-codemods:

| TC | Component | Score | Issue |
|----|-----------|-------|-------|
| TC010 | Card selectable actions | 0 | File unchanged; missed selectableActions cleanup |
| TC012 | Chip deprecated | 2 | Missing variant='outline' on Label for visual parity |
| TC013 | Chip→Label | 1 | Missing variant='outline' and onClick→onClose conversion |
| TC016 | DataList action | 1 | Incorrectly removed DataListItemCells wrapper |
| TC021 | Drawer content color | 1 | Used 'default' instead of 'primary' for colorVariant |
| TC029 | FormField typo | 0 | File unchanged; missed the fix entirely |
| TC030 | FormGroup labelIcon | 2 | Added extraneous appendTo='inline' prop |
| TC040 | Login footer links | 2 | Used raw `<a>` tag instead of Button component |
| TC062 | Page section bodywrapper | 0 | Missed adding hasBodyWrapper={false} |
| TC065 | PageSection nav type | 0 | Changed to invalid type='subnav' instead of removing |
| TC084 | Toolbar interface rename | 0 | File unchanged; missed unused import cleanup |

## Wrong Fixes (score 0)

| TC | Component | Issue |
|----|-----------|-------|
| TC010 | Card selectable actions | Unchanged — missed codemods-fixable change |
| TC029 | FormField typo | Unchanged — missed codemods-fixable change |
| TC062 | Page section bodywrapper | Missed hasBodyWrapper={false}; addressed wrong concern |
| TC065 | PageSection nav type | type='subnav' is not a valid PF6 value |
| TC084 | Toolbar interface rename | Unchanged — missed unused import cleanup |

## Unchanged Files (18 total)

### Correctly unchanged (15) — no code changes needed:
TC004, TC022, TC025, TC032, TC035, TC039, TC041, TC045, TC055, TC056, TC061, TC063, TC069, TC071, TC076

### Incorrectly unchanged (3) — tool missed these:
| TC | Component | Expected Change |
|----|-----------|-----------------|
| TC010 | Card selectable actions | Remove deprecated selectableActions props |
| TC029 | FormField typo | Fix FormFiled→FormField typo |
| TC084 | Toolbar interface rename | Remove unused ToolbarFilter import |

## Top 3 Priority Fixes

1. **Chip→Label migration (TC012, TC013):** Add `variant='outline'` and map `onClick` to `onClose` when converting Chip to Label. These are common components and the visual regression from missing outline variant is noticeable.

2. **PageSection handling (TC062, TC065):** Fix `hasBodyWrapper={false}` addition for TC062 and stop converting `type='nav'` to invalid `type='subnav'` in TC065. PageSection is used heavily in real apps.

3. **Extraneous changes (TC016, TC030):** Avoid restructuring JSX beyond what the migration requires (TC016 DataListItemCells removal) and don't add props that weren't in the original (TC030 appendTo='inline').
