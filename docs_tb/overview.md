# UX Overview

## Default behaviours we changed

| Stock iDempiere | Customized |
|-----------------|------------|
| List vs form view toggled per tab via toolbar Toggle button; `IsSingleRow` from `AD_Tab` controls default | Toggle button removed from toolbar; **list (grid) view is the default for every tab** |
| Click a row's pencil → row becomes inline-editable | Pencil disabled inline-edit; **pencil click and row double-click open a NEW top-level browser-like tab** in form view, filtered to that single record |
| Detail tabs (Substitute, Related, Order Line, …) shown at the bottom of every window | Detail tabs hidden in list view; **moved to NORTH (top) in detail view**; `[Parent | Substitute | Related | …]` strip with parent (`Order`, `Product`, `Business Partner`) inserted at index 0; parent form lives inside the parent tabpanel |
| Transaction windows (`AD_Window.WindowType='T'`) auto-create a new record on open | All windows behave as Maintenance (`'M'`) — open the search/list. **`+` toolbar button opens a new top-level tab in form view** instead of inserting an inline new row |
| Tab title: `EntityName: <DocumentNo Value Name>` (often duplicated) | List tab: `EntityName` only. Detail tab: `EntityName: <Name | DocumentNo | Value>` (single identifier, picked in that order) |
| `Center` Borderlayout region is fixed-height with limited scroll | Form area uses `overflow-y: auto; max-height: 100%` so tall forms scroll properly |

## Window-by-window experience after customizations

1. **Click any entity in the menu** (Product, Business Partner, Sales Order, …) → search/list grid.
2. **Click `+`** in toolbar → opens a **new desktop tab** with the entity in form view, ready for new-record entry.
3. **Click pencil OR double-click a row** in the grid → opens a **new desktop tab** showing that record in form view, with a top tab strip `[Parent | Child1 | Child2 | …]`.
4. The first tab in the strip is the parent (e.g. `Product`) and is selected by default; clicking children swaps the body to the relevant child tab content.
5. The form tab title reads `EntityName: <identifier>` for detail tabs, just `EntityName` for list tabs.

## What we deliberately did NOT touch

- Document workflow (`DocStatus`, `DocAction`) — completed orders/invoices remain locked per iDempiere's normal `ReadOnlyLogic`.
- Per-role tab restrictions (`AD_ToolBarButtonRestrict`).
- Find / Quick Form / Zoom Across / Print / Process / Workflow toolbar paths.
- Persistence layer (no model or DAO changes).

## Caveats

- Transaction-window auto-new behaviour was a productivity shortcut for data entry. Users coming from stock iDempiere need one extra `+` click now.
- `AD_Window.WindowType='M'` may interact with custom 3rd-party plugins that read it (none in our profile, but worth knowing).
- Document-level read-only states (e.g. completed Order locks Order Line) still apply — not a UI bug.

## Reverse path

Every change is reversible:
- Revert code edits via `git checkout` of original files.
- DB SQL rollbacks listed in [db-changes.md](db-changes.md).
