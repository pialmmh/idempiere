# DB Changes

All run on the dev DB (`adempiere`/`idempiere` on `localhost:5433`).
iDempiere caches `AD_Window`, `AD_Tab`, `AD_ToolBarButton` in memory — a server
restart (or "Cache Reset" menu action) is required after each change to take effect.

## 1. Grid view as default for every tab

```sql
UPDATE AD_Tab
SET    IsSingleRow = 'N',
       Updated     = now()
WHERE  IsSingleRow = 'Y';
```

- **Affected:** ~1,117 rows on a fresh GardenWorld DB.
- **Effect:** every AD_Tab opens in grid (multi-row) view by default. The previous
  `IsSingleRow='Y'` defaulted to form (single-row) view.
- Combined with the toolbar Toggle button being removed, grid is now the *only* view
  on tab open; form view appears as a separate desktop tab via pencil/dblclick.

**Rollback:**
```sql
UPDATE AD_Tab SET IsSingleRow = 'Y' WHERE IsSingleRow = 'N';
-- (then restart or Cache Reset)
```
Note: rollback re-flips ALL rows — use `WHERE AD_Tab_ID IN (...)` to scope.

---

## 2. Hide the grid Toggle button from the toolbar

```sql
UPDATE AD_ToolBarButton
SET    IsActive = 'N',
       Updated  = now()
WHERE  AD_ToolBarButton_ID IN (200041, 200112);
```

- **200041** = "Window — Multi" (the parent header tab Toggle button).
- **200112** = "Detail — Multi" (the same button on detail panes).
- The toolbar layout pass in `ADWindowToolbar.createToolbar` iterates active
  `AD_ToolBarButton` rows and skips inactive ones, so the button never appears in DOM.
- The Java `setVisible(false)` change on `btnGridToggle` is a defense-in-depth fallback.

**Rollback:**
```sql
UPDATE AD_ToolBarButton SET IsActive = 'Y' WHERE AD_ToolBarButton_ID IN (200041, 200112);
```

---

## 3. All windows behave as Maintenance (no auto-new on open)

```sql
UPDATE AD_Window
SET    WindowType = 'M',
       Updated    = now()
WHERE  WindowType = 'T';
```

- **Affected:** 69 rows (`Sales Order`, `Purchase Order`, `Material Receipt`,
  `Invoice`, `GL Journal`, `Bank Statement`, etc).
- **Effect:** Transaction windows used to enter NEW-record mode on menu click. Now
  they open the search/list grid like Maintenance windows — consistent UX.
- Combined with our `+` interception in `AbstractADWindowContent.onNew`, clicking `+`
  on the toolbar opens a fresh detail tab (form view) for new-record entry, instead of
  inserting an inline new row in the list.

**Rollback:**
```sql
UPDATE AD_Window SET WindowType = 'T' WHERE WindowType = 'M' AND ...;
-- (no easy WHERE for "originally T" — restore from a backup, or maintain a list)
```
For safety, snapshot before flipping next time:
```sql
CREATE TABLE _backup_ad_window_type AS
  SELECT AD_Window_ID, WindowType FROM AD_Window WHERE WindowType = 'T';
```

---

## Cache invalidation

After any of the above changes:
- Click **Cache Reset** in the user's left sidebar Favorites (clears `MTab`, `MWindow`,
  `MToolBarButton` `CCache` instances), OR
- Restart the server: `kill <PID>` + `nohup ./idempiere-server.sh &`.

---

## Verification queries

```sql
-- Confirm 0 tabs left in single-row mode
SELECT COUNT(*) FROM AD_Tab WHERE IsSingleRow = 'Y';

-- Confirm Toggle buttons disabled
SELECT AD_ToolBarButton_ID, ComponentName, IsActive
FROM AD_ToolBarButton WHERE ComponentName = 'Toggle';

-- Confirm window types
SELECT WindowType, COUNT(*) FROM AD_Window WHERE IsActive = 'Y' GROUP BY WindowType;
-- expect: M=344, Q=17, T=0

-- Sanity: Sales Order header tab metadata
SELECT t.AD_Tab_ID, t.Name, t.IsSingleRow, t.IsInsertRecord, t.IsReadOnly, t.ReadOnlyLogic
FROM AD_Tab t WHERE t.AD_Window_ID = 143 ORDER BY t.SeqNo;
```
