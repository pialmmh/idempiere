# Open Questions / Known Gaps

## 1. Tall-form scroll bottom reach

`overflow-y: auto; max-height: 100%;` on the form's parent div makes most forms
scrollable. Some users have observed that **expanding a collapsible field group**
(`Group` widget) adds rows below the visible area and the scrollbar doesn't track
the new content size. May need to invalidate / re-flex the parent on group expand.

**Possible fix:** add a `Group.ON_OPEN` listener that calls `invalidate()` on the
form's div.

## 2. Per-window detail-pane "open by default" preference is overridden

`setOpen(true)` + `removeSclass("slide", north)` in `setDetailPane` forces the NORTH
region to start expanded. The original code respected `isOpenDetailPane()` (per-user
preference). For iDempiere users who have customized this preference, our change
ignores it.

Trade-off: keeping `isOpenDetailPane()` caused some Document windows to render
DetailPane with `display:none`. We chose consistency over preference.

## 3. `+` interception path for child detail tabs

Currently `+` interception runs only for **header tabs** (selected index 0 in adTabbox).
Inside the DetailPane, child tabs have their own `+` button (in their per-tab toolbar).
Those still create inline rows in the child grid.

This is probably correct (a child line is contextual to its parent record, not a
top-level entity), but it's worth noting.

## 4. Multi-tenant context-flag race

`_ForceOpenAsDetail` is a session-level Env context flag. If two windows are being
opened in rapid succession in the same session (unlikely in practice but possible
via scripted UI), the flag could be consumed by the wrong window.

**Possible fix:** pass the intent inline to `openWindow`, e.g. add a
`openWindow(int windowId, MQuery query, boolean forceDetail, Callback)` overload.

## 5. `parentTabOffset` index translation coverage

Roughly 20 callsites in `DetailPane` were translated. There may be additional callers
in 3rd-party iDempiere plugins or in less-trafficked parts of the codebase that
assume index 0 = first child. Watch for off-by-one errors when interacting with:
- `DetailPane.setADTabpanel(int, ...)`
- `DetailPane.setTabVisibility(int, boolean)`
- `DetailPane.setTabEnabled(int, boolean)`

## 6. Sales Order detail body was empty until we forced `north.setOpen(true)`

Root cause: per-window collapsed-detail-pane preference. Now fixed for all windows.
But the *original* setting may resurface for new entity windows installed by future
plugins. If a window's DetailPane shows up empty, check its `display:none` state on
the `.z-north` element first.

## 7. Document workflow buttons in detail tab

Documents (Sales Order, Invoice) have additional toolbar buttons specific to
document workflow (Complete, Void, Reverse). After our reparent, these still
appear in the **detail-pane's per-child toolbar** (Order Line, etc.). The parent
form's toolbar is the standard iDempiere window toolbar above the desktop tab.

If you need DocAction buttons on the parent tab itself within DetailPane, that's
a separate feature.

## 8. Backup branch is orphan

`pialmmh/idempiere` branch `customizations-only` is an orphan branch (no parent
commit). To **apply** it on a fresh iDempiere clone:

```bash
git clone https://github.com/idempiere/idempiere.git
cd idempiere
git checkout bb9fa9c              # the upstream commit we branched from
git remote add fork git@github.com:pialmmh/idempiere.git
git fetch fork customizations-only
git checkout fork/customizations-only -- org.adempiere.ui.zk/WEB-INF/src/  # cherry-pick file changes
```

Then run the DB migrations from [db-changes.md](db-changes.md), build, deploy, restart.

A future improvement: do a non-shallow clone, push the proper branch with full
history, and use a normal merge/rebase workflow.
