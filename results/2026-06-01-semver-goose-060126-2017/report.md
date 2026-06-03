# Migration Evaluation Report

**Tool Branch:** `semver/goose/060126-2017`
**Baseline Branch:** `pf-codemods-baseline`
**Run Date:** 2026-06-01

## Summary

| Metric | Value |
|--------|-------|
| Total test cases | 85 |
| Fully correct (score 3) | 71 (84%) |
| Partially correct (score 1-2) | 11 (13%) |
| Wrong/missed (score 0) | 3 (4%) |
| Better than codemods | 20 |
| Equal to codemods | 40 |
| Worse than codemods | 6 |
| Codemods-fixable parity | 56/66 (85%) |
| Unique value (beyond codemods) | 15/19 |

## Trend vs Previous Run

**Previous:** `semver/goose/052626-2327` (2026-05-27)

| Metric | Previous | Current | Delta |
|--------|----------|---------|-------|
| Fully correct | 65 | 71 | +6 |
| Partially correct | 14 | 11 | -3 |
| Wrong/missed | 6 | 3 | -3 |
| Better than codemods | 14 | 20 | +6 |
| Equal to codemods | 43 | 40 | -3 |
| Worse than codemods | 9 | 6 | -3 |
| Codemods-fixable parity | 50/66 (76%) | 56/66 (85%) | +6 |

### Improvements (score went up) — 6 cases

| TC | Component | Previous | Current | Change |
|----|-----------|----------|---------|--------|
| TC018 | DragDrop deprecated | 0 | 3 | +3 |
| TC023 | DualListSelector deprecated | 0 | 3 | +3 |
| TC024 | DualListSelector next | 0 | 3 | +3 |
| TC049 | Modal next | 2 | 3 | +1 |
| TC080 | Tokens prefix | 2 | 3 | +1 |
| TC085 | Toolbar spacer | 2 | 3 | +1 |

### Regressions (score went down) — 0 cases

No regressions.

## Head-to-Head: Codemods-Fixable (66 cases)

| TC | Component | Tool Score | vs Codemods | Status | Notes |
|----|-----------|-----------|-------------|--------|-------|
| TC010 | Card selectable actions | 0 | worse | MISS | File unchanged — no migration applied |
| TC029 | FormField typo | 0 | worse | MISS | Typo rename not applied (test design limitation) |
| TC012 | Chip deprecated | 2 | worse | LOSE | Missing variant='outline' for Chip visual parity |
| TC013 | Chip to Label | 2 | worse | LOSE | Missing variant='outline' and onClick→onClose |
| TC016 | DataListAction | 2 | worse | LOSE | Unnecessary structural changes beyond migration |
| TC021 | Drawer content color | 1 | worse | LOSE | Used 'default' instead of 'primary' |
| TC009 | Card raised props | 3 | better | WIN | Preserved selectability with isSelectable |
| TC015 | ContentHeader rename | 3 | better | WIN | Clean rename, no data-codemods |
| TC018 | DragDrop deprecated | 3 | better | WIN | Migrated to modern DragDropSort API |
| TC023 | DualListSelector deprecated | 3 | better | WIN | Migrated to composable DualListSelector API |
| TC024 | DualListSelector next | 3 | better | WIN | Migrated to composable DualListSelector API |
| TC027 | EmptyState header | 3 | better | WIN | Plain string titleText (more idiomatic) |
| TC033 | InvalidObject props | 3 | better | WIN | Full rename + prop updates, no data-codemods |
| TC036 | KebabToggle removed | 2 | better | WIN | Migrated to MenuToggle API (slightly non-idiomatic) |
| TC042 | Masthead brand logo | 3 | better | WIN | Full MastheadLogo + MastheadBrand + MastheadMain |
| TC046 | MenuToggle icon | 3 | better | WIN | Moved icon to icon prop (codemods left unchanged) |
| TC047 | Missing page | 3 | better | WIN | Full rename + prop updates, no data-codemods |
| TC048 | Modal deprecated | 3 | better | WIN | Migrated to composable ModalHeader/ModalBody/ModalFooter |
| TC049 | Modal next | 3 | better | WIN | Full composable Modal migration with ModalBody |
| TC053 | NavItem wrapper | 3 | better | WIN | Removed wrapper AND moved icon to icon prop |
| TC054 | NotAuthorized | 3 | better | WIN | Full rename to UnauthorizedAccess, no data-codemods |
| TC062 | PageSection body wrapper | 3 | better | WIN | Correctly mapped variant='light' to 'default' |
| TC066 | PageSection variant | 3 | better | WIN | Correct variant mapping (light→default, dark→secondary) |
| TC079 | Tile deprecated | 3 | better | WIN | Replaced with Card (modern) vs deprecated import |
| TC080 | Tokens prefix | 3 | better | WIN | Correct PF6 token names vs codemods placeholder |
| TC081 | Tokens CSS | 3 | better | WIN | Updated CSS tokens (codemods doesn't fix CSS) |
| TC001 | Accordion content | 3 | equal | MATCH | isHidden correctly removed |
| TC003 | Accordion toggle | 3 | equal | MATCH | isExpanded moved to AccordionItem |
| TC004 | Data codemods cleanup | 2 | equal | MATCH | Partial cleanup of data-codemods attributes |
| TC005 | Avatar border | 3 | equal | MATCH | border→isBordered |
| TC006 | Banner variant | 3 | equal | MATCH | variant→color with correct mappings |
| TC007 | Button icon | 3 | equal | MATCH | Icon moved to icon prop |
| TC008 | Button isActive | 3 | equal | MATCH | isActive→isClicked |
| TC011 | Checkbox | 3 | equal | MATCH | isLabelBeforeButton→labelPosition='start' |
| TC014 | Label color props | 3 | equal | MATCH | cyan→teal, gold→yellow |
| TC019 | DrawerHead hasNoPadding | 3 | equal | MATCH | hasNoPadding removed |
| TC020 | Drawer colorVariant | 3 | equal | MATCH | light-200→secondary |
| TC025 | Duplicate imports | 3 | equal | MATCH | Design limitation — nothing to fix |
| TC026 | EmptyState exports | 3 | equal | MATCH | Removed deprecated exports |
| TC028 | ErrorState props | 3 | equal | MATCH | errorTitle→titleText, errorDescription→bodyText |
| TC030 | FormGroup labelIcon | 3 | equal | MATCH | labelIcon→labelHelp |
| TC031 | HelperTextItem | 3 | equal | MATCH | hasIcon and isDynamic removed |
| TC037 | Label overflow | 3 | equal | MATCH | isOverflowLabel→variant='overflow' |
| TC038 | LogSnippet variant | 3 | equal | MATCH | leftBorderVariant→variant |
| TC040 | Login footer links | 2 | equal | MATCH | Restructured but used <a> instead of Button |
| TC043 | Masthead bgcolor | 3 | equal | MATCH | backgroundColor removed |
| TC044 | Masthead structure | 2 | equal | MATCH | Added MastheadLogo but toggle not nested in MastheadMain |
| TC050 | MultiContentCard | 3 | equal | MATCH | Removed deprecated props |
| TC051 | Nav tertiary | 3 | equal | MATCH | tertiary→horizontal-subnav |
| TC052 | Nav theme | 3 | equal | MATCH | theme removed |
| TC057 | Page header | 3 | equal | MATCH | header→masthead |
| TC058 | Page tertiary grouped | 3 | equal | MATCH | isTertiaryNavGrouped→isHorizontalSubnavGrouped |
| TC059 | Page tertiary width | 3 | equal | MATCH | isTertiaryNavWidthLimited→isHorizontalSubnavWidthLimited |
| TC060 | Page tertiary nav | 3 | equal | MATCH | tertiaryNav→horizontalSubnav |
| TC063 | PageHeaderToolsItem | 3 | equal | MATCH | Design limitation — placeholder div |
| TC064 | PageNavigation | 3 | equal | MATCH | PageNavigation removed, Nav placed directly |
| TC065 | PageSection nav type | 3 | equal | MATCH | type='nav'→type='subnav' |
| TC068 | PageSidebar theme | 3 | equal | MATCH | theme removed |
| TC073 | Switch labelOff | 3 | equal | MATCH | labelOff removed |
| TC074 | Tabs isSecondary | 3 | equal | MATCH | isSecondary→isSubtab |
| TC075 | Tabs light300 | 3 | equal | MATCH | light300→secondary |
| TC077 | Text to Content | 3 | equal | MATCH | Full Text→Content migration |
| TC082 | Toolbar props | 3 | equal | MATCH | usePageInsets removed |
| TC083 | Toolbar chip→label | 3 | equal | MATCH | All chip props renamed to label |
| TC084 | Toolbar interface | 3 | equal | MATCH | No actual interfaces to rename in test |
| TC085 | Toolbar spacer | 3 | equal | MATCH | spacer→gap |

## Head-to-Head: Beyond Codemods (19 cases)

| TC | Component | Tool Score | Status | Notes |
|----|-----------|-----------|--------|-------|
| TC039 | LogViewer stylesheet | 0 | MISS | Placeholder test — no CSS import to update |
| TC002 | Accordion item markup | 1 | PARTIAL | Removed isExpanded but didn't move to AccordionItem |
| TC072 | Slider CSS variable | 1 | PARTIAL | Updated v5→v6 prefix but missed --Left→--InsetInlineStart |
| TC078 | Th CSS variables | 1 | PARTIAL | Updated v5→v6 prefix but missed semantic renames |
| TC017 | Deprecated components | 3 | FIXED | Migrated deprecated Dropdown to modern PF6 API |
| TC022 | Drawer head panel body | 3 | FIXED | Correctly left unchanged |
| TC032 | HelperTextItem screenreader | 3 | FIXED | Correctly left unchanged |
| TC034 | JumpLinksItem href | 3 | FIXED | Added required href prop |
| TC035 | JumpLinksItem markup | 3 | FIXED | Correctly left unchanged |
| TC041 | Login main header | 3 | FIXED | Correctly left unchanged |
| TC045 | MenuItemAction markup | 3 | FIXED | Correctly left unchanged |
| TC055 | NotificationBadge markup | 3 | FIXED | Correctly left unchanged |
| TC056 | NotificationDrawerHeader | 3 | FIXED | Correctly left unchanged |
| TC061 | Page body wrapper | 3 | FIXED | Correctly left unchanged |
| TC067 | PageSection variant type | 3 | FIXED | Updated variant='light'→'default' |
| TC069 | Pagination markup | 3 | FIXED | Correctly left unchanged |
| TC070 | Popper appendTo | 3 | FIXED | Migrated deprecated Select to new PF6 API |
| TC071 | Simple file upload | 3 | FIXED | Design limitation — correctly left unchanged |
| TC076 | Tabs scroll markup | 3 | FIXED | Correctly left unchanged |

## Action Items

1. **TC010 Card selectable actions** — Add rule to detect and simplify `selectableActions` on CardHeader (remove deprecated sub-props like `selectableActionId`, `name`).

2. **TC021 Drawer content color** — Fix the `colorVariant='no-background'` mapping: should become `colorVariant='primary'` or remove the prop, not `'default'`.

3. **TC072/TC078 CSS semantic renames** — The tool correctly updates `v5`→`v6` prefixes in CSS but misses the semantic property renames (`--Left`→`--InsetInlineStart`, `--Right`→`--InsetInlineEnd`). Add these mappings to the CSS fix rules.
