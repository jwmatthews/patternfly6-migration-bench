# Migration Evaluation Report

**Tool Branch:** `semver/goose/060426-0128`
**Baseline Branch:** `pf-codemods-baseline`
**Run Date:** 2026-06-04

## Summary

| Metric | Value |
|--------|-------|
| Total test cases | 85 |
| Fully correct (score 3) | 75 (88.2%) |
| Partially correct (score 1-2) | 6 (7.1%) |
| Wrong/harmful (score 0) | 4 (4.7%) |
| Files unchanged by tool | 16 |
| Better than pf-codemods | 16 |
| Equal to pf-codemods | 43 |
| Worse than pf-codemods | 7 |
| **Codemods-fixable parity** | **58/66 (87.9%)** |
| **Unique value (beyond codemods)** | **17/19** |

## Trend vs Previous Run (2026-06-01)

Previous run: `semver/goose/060126-2017` — 71/85 correct (83.5%)
Current run: `semver/goose/060426-0128` — 75/85 correct (88.2%)

**Net change: +4 correct, +4.7pp**

### Improvements (score went up) — 7 cases

| TC | Component | Previous | Current | Change |
|----|-----------|----------|---------|--------|
| TC002 | Accordion item | 1 | 3 | +2 |
| TC012 | Chip deprecated | 2 | 3 | +1 |
| TC016 | DataListAction | 2 | 3 | +1 |
| TC036 | KebabToggle | 2 | 3 | +1 |
| TC039 | LogViewer stylesheet | 0 | 3 | +3 |
| TC040 | Login footer links | 2 | 3 | +1 |
| TC044 | Masthead structure | 2 | 3 | +1 |

### Regressions (score went down) — 5 cases

| TC | Component | Previous | Current | Change |
|----|-----------|----------|---------|--------|
| TC024 | DualListSelector next | 3 | 2 | -1 |
| TC072 | Slider CSS variable | 1 | 0 | -1 |
| TC078 | Th CSS variables | 1 | 0 | -1 |
| TC079 | Tile deprecated | 3 | 2 | -1 |
| TC080 | Tokens prefix | 3 | 2 | -1 |

## Head-to-Head: Codemods-Fixable (66 cases)

| TC | Component | Tool Score | vs Codemods | Status | Notes |
|----|-----------|:----------:|:-----------:|:------:|-------|
| TC010 | Card selectable actions | 0 | worse | MISS | File unchanged; selectableActions not simplified |
| TC029 | FormField typo | 0 | worse | MISS | File unchanged; FormFiled typo not fixed |
| TC013 | Chip to Label | 2 | worse | LOSE | Used onClick instead of onClose for closeable labels |
| TC021 | Drawer content color | 1 | worse | LOSE | Used colorVariant='default' instead of 'primary' |
| TC024 | DualListSelector next | 2 | worse | LOSE | Partial composable API migration; missing List/ListItem |
| TC079 | Tile deprecated | 2 | worse | LOSE | Card replacement more aggressive than deprecated path |
| TC080 | Tokens prefix | 2 | worse | LOSE | Changed semantic token names, not just prefix |
| TC004 | Data codemods cleanup | 2 | better | WIN | Partially removed data-codemods (baseline left all) |
| TC009 | Card raised props | 3 | better | WIN | Full PF6 selectableActions pattern; baseline only removed props |
| TC012 | Chip deprecated | 3 | better | WIN | Replaced with Label/LabelGroup (preferred migration) |
| TC016 | DataListAction | 3 | better | WIN | Simplified structure; cleaner than baseline |
| TC018 | DragDrop deprecated | 3 | better | WIN | Migrated to DragDropSort; baseline only moved to /deprecated |
| TC023 | DualListSelector deprecated | 3 | better | WIN | Full composable API migration; baseline moved to /deprecated |
| TC027 | EmptyState header | 3 | better | WIN | Plain string titleText (correct); baseline wrapped in Title |
| TC033 | InvalidObject | 3 | better | WIN | Clean migration without data-codemods artifacts |
| TC036 | KebabToggle | 3 | better | WIN | Full MenuToggle migration; baseline left unchanged |
| TC038 | LogSnippet variant | 3 | better | WIN | Used AlertVariant enum (more idiomatic) |
| TC040 | Login footer links | 3 | better | WIN | Simpler anchor approach vs complex Button spreading |
| TC042 | Masthead brand logo | 3 | better | WIN | Added MastheadMain wrapper in addition to Logo rename |
| TC046 | MenuToggle icon | 3 | better | WIN | Moved icon to prop; baseline left inline |
| TC053 | NavItem wrapper | 3 | better | WIN | Moved icon to icon prop; baseline only removed wrapper |
| TC066 | PageSection variant | 3 | better | WIN | Preserved variant semantics; baseline removed entirely |
| TC081 | CSS Tokens | 3 | better | WIN | Migrated CSS tokens; pf-codemods doesn't fix CSS |
| TC001 | Accordion content | 3 | equal | MATCH | isHidden prop correctly removed |
| TC003 | Accordion toggle | 3 | equal | MATCH | isExpanded moved to AccordionItem |
| TC005 | Avatar | 3 | equal | MATCH | border replaced with isBordered |
| TC006 | Banner | 3 | equal | MATCH | variant replaced with color; gold to yellow |
| TC007 | Button icon | 3 | equal | MATCH | Icons moved to icon prop |
| TC008 | Button isActive | 3 | equal | MATCH | isActive renamed to isClicked |
| TC011 | Checkbox | 3 | equal | MATCH | isLabelBeforeButton to labelPosition='start' |
| TC014 | Label color props | 3 | equal | MATCH | cyan to teal, gold to yellow |
| TC015 | ContentHeader rename | 3 | equal | MATCH | ContentHeader to PageHeader |
| TC019 | Drawer hasNoPadding | 3 | equal | MATCH | hasNoPadding removed |
| TC020 | Drawer colorVariant | 3 | equal | MATCH | light-200 to secondary |
| TC025 | Duplicate imports | 3 | equal | MATCH | Test limitation; both unchanged |
| TC026 | EmptyState exports | 3 | equal | MATCH | Removed EmptyStateHeader/Icon imports |
| TC028 | ErrorState props | 3 | equal | MATCH | errorTitle/errorDescription renamed |
| TC030 | FormGroup labelIcon | 3 | equal | MATCH | labelIcon to labelHelp |
| TC031 | HelperTextItem | 3 | equal | MATCH | hasIcon and isDynamic removed |
| TC037 | Label overflow | 3 | equal | MATCH | isOverflowLabel to variant='overflow' |
| TC043 | Masthead bgColor | 3 | equal | MATCH | backgroundColor removed |
| TC044 | Masthead structure | 3 | equal | MATCH | MastheadMain wrapping correct |
| TC047 | Missing page | 3 | equal | MATCH | InvalidObject to MissingPage |
| TC048 | Modal deprecated | 3 | equal | MATCH | Migrated to new composable Modal API |
| TC049 | Modal next | 3 | equal | MATCH | Migrated to new composable Modal API |
| TC050 | MultiContentCard | 3 | equal | MATCH | Removed leftBorderVariant and withHeaderBorder |
| TC051 | Nav tertiary | 3 | equal | MATCH | tertiary to horizontal-subnav |
| TC052 | Nav theme | 3 | equal | MATCH | theme prop removed |
| TC054 | NotAuthorized | 3 | equal | MATCH | Renamed to UnauthorizedAccess with prop renames |
| TC057 | Page header | 3 | equal | MATCH | header to masthead |
| TC058 | Page tertiaryNav grouped | 3 | equal | MATCH | isTertiaryNavGrouped renamed |
| TC059 | Page tertiaryNav width | 3 | equal | MATCH | isTertiaryNavWidthLimited renamed |
| TC060 | Page tertiaryNav | 3 | equal | MATCH | tertiaryNav to horizontalSubnav |
| TC062 | Page section bodywrapper | 3 | equal | MATCH | variant='light' to 'default' |
| TC063 | PageHeaderToolsItem | 3 | equal | MATCH | Test limitation; placeholder div |
| TC064 | PageNavigation | 3 | equal | MATCH | PageNavigation removed; Nav placed directly |
| TC065 | PageSection nav type | 3 | equal | MATCH | type='nav' to type='subnav' |
| TC068 | PageSidebar theme | 3 | equal | MATCH | theme prop removed |
| TC073 | Switch labelOff | 3 | equal | MATCH | labelOff removed |
| TC074 | Tabs isSecondary | 3 | equal | MATCH | isSecondary to isSubtab |
| TC075 | Tabs light300 | 3 | equal | MATCH | variant='light300' to 'secondary' |
| TC077 | Text to Content | 3 | equal | MATCH | Text/TextContent to Content |
| TC082 | Toolbar props | 3 | equal | MATCH | usePageInsets removed |
| TC083 | Toolbar chip to label | 3 | equal | MATCH | All chip props renamed to label |
| TC084 | Toolbar interface rename | 3 | equal | MATCH | No type imports to migrate; test limitation |
| TC085 | Toolbar spacer | 3 | equal | MATCH | spacer to gap |

## Head-to-Head: Beyond Codemods (19 cases)

| TC | Component | Tool Score | Status | Notes |
|----|-----------|:----------:|:------:|-------|
| TC072 | Slider CSS variable | 0 | MISS | Updated class selector but missed --Left to --InsetInlineStart |
| TC078 | Th CSS variables | 0 | MISS | Updated class selector but missed --Left/--Right to --InsetInlineStart/--InsetInlineEnd |
| TC002 | Accordion item | 3 | FIXED | Correctly moved isExpanded to AccordionItem |
| TC017 | Deprecated components | 3 | FIXED | Migrated old Dropdown to MenuToggle pattern |
| TC022 | Drawer head | 3 | FIXED | Correctly left unchanged (no changes needed) |
| TC032 | HelperTextItem screenReader | 3 | FIXED | Correctly left unchanged (behavioral change) |
| TC034 | JumpLinksItem href | 3 | FIXED | Added required href prop |
| TC035 | JumpLinksItem markup | 3 | FIXED | Correctly left unchanged |
| TC039 | LogViewer stylesheet | 3 | FIXED | No import to migrate; correctly unchanged |
| TC041 | Login main header | 3 | FIXED | Correctly left unchanged |
| TC045 | MenuItemAction markup | 3 | FIXED | Correctly left unchanged |
| TC055 | NotificationBadge markup | 3 | FIXED | Correctly left unchanged |
| TC056 | NotificationDrawer header | 3 | FIXED | Correctly left unchanged |
| TC061 | Page body wrapper | 3 | FIXED | Cleaned up unused imports |
| TC067 | PageSection variant-type | 3 | FIXED | Updated variant='light' to 'default' |
| TC069 | Pagination markup | 3 | FIXED | Correctly left unchanged |
| TC070 | Popper appendTo | 3 | FIXED | Migrated deprecated Select to new PF6 API |
| TC071 | SimpleFileUpload aria | 3 | FIXED | No changes needed; correctly unchanged |
| TC076 | Tabs scroll markup | 3 | FIXED | Correctly left unchanged |

## Action Items

1. **Fix CSS variable name migrations (TC072, TC078):** The tool updates CSS class selectors from `pf-v5-` to `pf-v6-` but fails to update CSS variable names. `--Left`/`--Right` must become `--InsetInlineStart`/`--InsetInlineEnd`. This is a systematic issue in the CSS variable renaming rules.

2. **Fix React token prefix mapping (TC080):** The tool changes semantic token names instead of just updating the prefix (e.g., `global_spacer_md` becomes `t_global_spacer_300` instead of `t_global_spacer_md`). The token mapping table needs correction to preserve semantic equivalence.

3. **Fix DrawerContent colorVariant mapping (TC021):** The tool maps `colorVariant='no-background'` to `'default'` instead of the correct `'primary'`. Update the colorVariant migration rule.
