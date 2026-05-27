# Migration Evaluation Report

**Tool Branch:** `semver/goose/052626-2327`
**Baseline Branch:** `pf-codemods-baseline`
**Run Date:** 2026-05-27

## Summary

| Metric | Value |
|--------|-------|
| Total test cases | 85 |
| Fully correct (score 3) | 65 (76%) |
| Partially correct (score 1-2) | 14 (16%) |
| Wrong/missed (score 0) | 6 (7%) |
| Better than codemods | 14 |
| Equal to codemods | 43 |
| Worse than codemods | 9 |
| Codemods-fixable parity | 50/66 (76%) |
| Unique value (beyond codemods) | 15/19 |

## Trend vs Previous Run

**Previous:** `semver/goose/052626-1433` (2026-05-26)

| Metric | Previous | Current | Delta |
|--------|----------|---------|-------|
| Fully correct | 61 | 65 | +4 |
| Partially correct | 19 | 14 | -5 |
| Wrong/missed | 5 | 6 | +1 |
| Better than codemods | 17 | 14 | -3 |
| Equal to codemods | 38 | 43 | +5 |
| Worse than codemods | 11 | 9 | -2 |
| Codemods-fixable parity | 46/66 (70%) | 50/66 (76%) | +4 |

### Improvements (score went up) — 9 cases

| TC | Component | Previous | Current | Change |
|----|-----------|----------|---------|--------|
| TC013 | Chip to Label | 1 | 2 | +1 |
| TC016 | DataListAction | 1 | 2 | +1 |
| TC030 | FormGroup labelIcon | 2 | 3 | +1 |
| TC050 | MultiContentCard props | 2 | 3 | +1 |
| TC062 | PageSection body wrapper | 0 | 3 | +3 |
| TC065 | PageSection nav type | 0 | 3 | +3 |
| TC067 | PageSection variant type | 2 | 3 | +1 |
| TC077 | Text to Content | 2 | 3 | +1 |
| TC084 | Toolbar interface rename | 0 | 3 | +3 |

### Regressions (score went down) — 5 cases

| TC | Component | Previous | Current | Change |
|----|-----------|----------|---------|--------|
| TC002 | Accordion item markup | 3 | 1 | -2 |
| TC018 | DragDrop deprecated | 2 | 0 | -2 |
| TC023 | DualListSelector deprecated | 3 | 0 | -3 |
| TC024 | DualListSelector next | 2 | 0 | -2 |
| TC039 | LogViewer stylesheet | 3 | 0 | -3 |

## Head-to-Head: Codemods-Fixable (66 cases)

| TC | Component | Tool Score | vs Codemods | Status | Notes |
|----|-----------|-----------|-------------|--------|-------|
| TC010 | Card selectable actions | 0 | worse | MISS | File unchanged — no migration applied |
| TC018 | DragDrop deprecated | 0 | worse | MISS | Import path left unchanged |
| TC023 | DualListSelector deprecated | 0 | worse | MISS | File unchanged |
| TC024 | DualListSelector next | 0 | worse | MISS | File unchanged |
| TC029 | FormField typo | 0 | worse | MISS | Typo rename not applied |
| TC012 | Chip deprecated | 2 | worse | LOSE | Missing variant='outline' for visual parity |
| TC013 | Chip to Label | 2 | worse | LOSE | Missing variant='outline' and onClick→onClose |
| TC016 | DataListAction | 2 | worse | LOSE | Unnecessary structural changes beyond migration |
| TC021 | Drawer content color | 1 | worse | LOSE | Used 'default' instead of 'primary' |
| TC009 | Card raised props | 3 | better | WIN | Preserved selectability with PF6 CardHeader pattern |
| TC027 | EmptyState header | 3 | better | WIN | Plain string titleText (more idiomatic than codemods' Title wrapper) |
| TC033 | InvalidObject props | 3 | better | WIN | Full rename to MissingPage + prop renames, no data-codemods |
| TC036 | KebabToggle removed | 2 | better | WIN | Migrated to modern MenuToggle API (slightly non-idiomatic) |
| TC042 | Masthead brand logo | 3 | better | WIN | Full MastheadLogo + MastheadBrand + MastheadMain restructure |
| TC046 | MenuToggle icon | 3 | better | WIN | Moved icon to icon prop (codemods left unchanged) |
| TC047 | Missing page | 3 | better | WIN | Full rename + prop updates, cleaner than codemods |
| TC048 | Modal deprecated | 3 | better | WIN | Migrated to composable ModalHeader/ModalBody/ModalFooter |
| TC053 | NavItem wrapper | 3 | better | WIN | Removed wrapper AND moved icon to icon prop |
| TC060 | Page tertiary nav | 3 | better | WIN | Renamed prop, variable, and fixed Nav variant |
| TC066 | PageSection variant | 3 | better | WIN | Correct variant mappings (codemods removed variants entirely) |
| TC079 | Tile deprecated | 3 | better | WIN | Replaced with Card (codemods only moved to deprecated) |
| TC080 | Tokens prefix | 2 | better | WIN | Semantic token mapping (uncertain accuracy) |
| TC081 | Tokens CSS | 3 | better | WIN | Updated CSS tokens (codemods can't fix CSS) |
| TC001 | Accordion content | 3 | equal | MATCH | isHidden correctly removed |
| TC003 | Accordion toggle | 3 | equal | MATCH | isExpanded moved to AccordionItem |
| TC004 | Data codemods cleanup | 2 | equal | MATCH | Meta-test: both left data-codemods unchanged |
| TC005 | Avatar border | 3 | equal | MATCH | border→isBordered |
| TC006 | Banner variant | 3 | equal | MATCH | variant→color with gold→yellow |
| TC007 | Button icon | 3 | equal | MATCH | Icon moved to icon prop |
| TC008 | Button isActive | 3 | equal | MATCH | isActive→isClicked |
| TC011 | Checkbox | 3 | equal | MATCH | isLabelBeforeButton→labelPosition='start' |
| TC014 | Label color props | 3 | equal | MATCH | cyan→teal, gold→yellow |
| TC015 | ContentHeader rename | 3 | equal | MATCH | ContentHeader→PageHeader |
| TC019 | DrawerHead hasNoPadding | 3 | equal | MATCH | hasNoPadding removed |
| TC020 | Drawer colorVariant | 3 | equal | MATCH | light-200→secondary |
| TC025 | Duplicate imports | 3 | equal | MATCH | Design limitation — both left unchanged |
| TC026 | EmptyState exports | 3 | equal | MATCH | Removed deprecated imports |
| TC028 | ErrorState props | 3 | equal | MATCH | errorTitle→titleText, errorDescription→bodyText |
| TC030 | FormGroup labelIcon | 3 | equal | MATCH | labelIcon→labelHelp |
| TC031 | HelperTextItem | 3 | equal | MATCH | hasIcon and isDynamic removed |
| TC037 | Label overflow | 3 | equal | MATCH | isOverflowLabel→variant='overflow' |
| TC038 | LogSnippet variant | 3 | equal | MATCH | leftBorderVariant→variant |
| TC040 | Login footer links | 2 | equal | MATCH | Restructured but used <a> instead of Button |
| TC043 | Masthead bgcolor | 3 | equal | MATCH | backgroundColor removed |
| TC044 | Masthead structure | 2 | equal | MATCH | MastheadLogo added but MastheadToggle placement off |
| TC049 | Modal next | 2 | equal | MATCH | Partial composable API migration |
| TC050 | MultiContentCard props | 3 | equal | MATCH | Removed deprecated props |
| TC051 | Nav tertiary | 3 | equal | MATCH | tertiary→horizontal-subnav |
| TC052 | Nav theme | 3 | equal | MATCH | theme='dark' removed |
| TC054 | NotAuthorized | 3 | equal | MATCH | Full rename to UnauthorizedAccess + props |
| TC057 | Page header | 3 | equal | MATCH | header→masthead |
| TC058 | Page tertiary grouped | 3 | equal | MATCH | isTertiaryNavGrouped→isHorizontalSubnavGrouped |
| TC059 | Page tertiary width | 3 | equal | MATCH | isTertiaryNavWidthLimited→isHorizontalSubnavWidthLimited |
| TC062 | PageSection body wrapper | 3 | equal | MATCH | variant='light'→'default', hasBodyWrapper not needed |
| TC063 | PageHeaderToolsItem | 3 | equal | MATCH | Design limitation — both left unchanged |
| TC064 | PageNavigation | 3 | equal | MATCH | PageNavigation removed, Nav placed directly |
| TC065 | PageSection nav type | 3 | equal | MATCH | type='nav'→type='subnav' |
| TC068 | PageSidebar theme | 3 | equal | MATCH | theme='dark' removed |
| TC073 | Switch labelOff | 3 | equal | MATCH | labelOff removed |
| TC074 | Tabs isSecondary | 3 | equal | MATCH | isSecondary→isSubtab |
| TC075 | Tabs light300 | 3 | equal | MATCH | light300→secondary |
| TC077 | Text to Content | 3 | equal | MATCH | Full Text→Content migration |
| TC082 | Toolbar props | 3 | equal | MATCH | usePageInsets removed |
| TC083 | Toolbar chip→label | 3 | equal | MATCH | All chip props renamed to label |
| TC084 | Toolbar interface | 3 | equal | MATCH | No type refs to rename — both unchanged |
| TC085 | Toolbar spacer | 2 | equal | MATCH | spacer→gap (same approach as codemods) |

## Head-to-Head: Beyond Codemods (19 cases)

| TC | Component | Tool Score | Status | Notes |
|----|-----------|-----------|--------|-------|
| TC002 | Accordion item markup | 1 | PARTIAL | Removed isExpanded but didn't relocate to AccordionItem |
| TC039 | LogViewer stylesheet | 0 | MISS | CSS import path not updated |
| TC072 | Slider CSS variable | 1 | PARTIAL | Updated prefix but missed --Left→--InsetInlineStart rename |
| TC078 | Th CSS variables | 1 | PARTIAL | Updated prefix but missed --Left/--Right renames |
| TC017 | Deprecated components | 3 | FIXED | Migrated deprecated Dropdown to modern PF6 API |
| TC022 | Drawer head panel body | 3 | FIXED | Correctly left unchanged |
| TC032 | HelperTextItem screen reader | 3 | FIXED | Correctly left unchanged |
| TC034 | JumpLinksItem href | 3 | FIXED | Added required href prop |
| TC035 | JumpLinksItem markup | 3 | FIXED | Correctly left unchanged |
| TC041 | Login main header | 3 | FIXED | Correctly left unchanged |
| TC045 | MenuItemAction markup | 3 | FIXED | Correctly left unchanged |
| TC055 | NotificationBadge markup | 3 | FIXED | Correctly left unchanged |
| TC056 | NotificationDrawerHeader | 3 | FIXED | Correctly left unchanged |
| TC061 | Page body wrapper | 3 | FIXED | Correctly left unchanged |
| TC067 | PageSection variant type | 3 | FIXED | Updated variant='light'→'default' |
| TC069 | Pagination markup | 3 | FIXED | Correctly left unchanged |
| TC070 | Popper appendTo | 3 | FIXED | Proactively migrated to new Select API |
| TC071 | Simple file upload | 3 | FIXED | Correctly left unchanged |
| TC076 | Tabs scroll markup | 3 | FIXED | Correctly left unchanged |

## Action Items

1. **Fix DualListSelector migrations (TC023, TC024):** Both files left unchanged. Need rules to move DualListSelector imports to `@patternfly/react-core/deprecated`. These are regressions from the previous run.

2. **Fix DragDrop deprecated migration (TC018):** File left unchanged. Need a rule to move DragDrop/Draggable/Droppable imports to `@patternfly/react-core/deprecated`. Regression from previous run.

3. **Fix CSS variable renames (TC072, TC078):** Tool correctly updates `--pf-v5-*` to `--pf-v6-*` prefix but misses the property name changes (`--Left` to `--InsetInlineStart`, `--Right` to `--InsetInlineEnd`). Need rules that handle both prefix AND property name changes in CSS variables.
