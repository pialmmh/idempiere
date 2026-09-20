# Code Changes — Walkthrough

All edits live in **`org.adempiere.ui.zk`** plugin (`org.adempiere.ui.zk/WEB-INF/src/`).
The plugin is the ZK web UI; modifying these classes affects every AD_Window globally
(no per-entity branching is needed).

## File map

| File | Classes touched | Public surface added |
|------|-----------------|----------------------|
| `org/adempiere/webui/adwindow/ADWindowToolbar.java` | `ADWindowToolbar` | (none — single property change) |
| `org/adempiere/webui/adwindow/GridTabRowRenderer.java` | `GridTabRowRenderer` | (none — early-return) |
| `org/adempiere/webui/adwindow/CompositeADTabbox.java` | `CompositeADTabbox` | `static boolean openInNewWindowFormView(IADTabpanel)` |
| `org/adempiere/webui/adwindow/ADTabpanel.java` | `ADTabpanel` | `setHeaderContentVisible`, `reparentFormTo`, `forceFormView`, `getFormContainer` |
| `org/adempiere/webui/adwindow/DetailPane.java` | `DetailPane` | `addParentTab`, `getParentTabpanel`, `setContentAreaVisible`, `isParentTabSelected`; private `parentTabOffset`, `adj(int)` |
| `org/adempiere/webui/adwindow/AbstractADWindowContent.java` | `AbstractADWindowContent` | (none — `onNew()` interception, `getDialogHeader` simplification via `AEnv`) |
| `org/adempiere/webui/desktop/TabbedDesktop.java` | `TabbedDesktop` | (none — sets `_OpenedAsDetail` context flag in `openWindow`) |
| `org/adempiere/webui/apps/AEnv.java` | `AEnv` | `getDialogHeader` rewrite |

---

## 1. `ADWindowToolbar.java` — hide grid Toggle

```java
btnGridToggle = createButton("Toggle", "Multi", "Toggle");
btnGridToggle.setTooltiptext(btnGridToggle.getTooltiptext()+ "    Alt+T");
btnGridToggle.setVisible(false);   // ← added
```

Defense-in-depth. The primary control is `AD_ToolBarButton.IsActive='N'` (DB) which makes
the toolbar layout pass skip the button entirely. This `setVisible(false)` is harmless
extra coverage if a future DB row reverts.

---

## 2. `GridTabRowRenderer.java` — disable inline editing

```java
public void editCurrentRow() {
    // Inline grid editing disabled — edits go through new-tab form view.
    if (true) return;
    // ... original body kept below for reversibility
}
```

`editCurrentRow` is the central method that turns grid cells into editors. With
this early-return, no codepath (keyboard shortcut, programmatic call, click) can put
a row into edit mode in any window.

---

## 3. `CompositeADTabbox.java` — pencil/double-click + parent tab + scroll

### 3a. Pencil click → open new tab

The original handler routed `DetailPane.ON_EDIT_EVENT` (fired when the row's pencil
indicator is clicked) to `adWindowPanel.onToggle()` which switched the same tab
between grid and form view. We intercept first:

```java
tabPanel.getGridView().addEventListener(DetailPane.ON_EDIT_EVENT, new EventListener<Event>() {
    @Override
    public void onEvent(Event event) throws Exception {
        GridView gridView = (GridView) event.getTarget();
        if (!gridView.isDetailPaneMode()) {
            if (!openInNewWindowFormView(tabPanel))   // ← new path
                adWindowPanel.onToggle();             // fallback for header tabs without record
        }
    }
});
```

`openInNewWindowFormView` is a new static helper:

```java
static boolean openInNewWindowFormView(IADTabpanel tabPanel) {
    if (tabPanel == null) return false;
    GridTab gt = tabPanel.getGridTab();
    if (gt == null || gt.getTabLevel() != 0) return false;   // header tabs only
    int recordId = gt.getRecord_ID();
    if (recordId <= 0) return false;
    String keyCol = gt.getKeyColumnName();
    int windowId = gt.getAD_Window_ID();
    MQuery q = MQuery.getEqualQuery(keyCol, recordId);
    SessionManager.getAppDesktop().openWindow(windowId, q, null);
    return true;
}
```

Returns `true` when it consumed the event; caller falls back to the original toggle for
detail rows (where opening a new top-level window for a child wouldn't make sense).

### 3b. Synthesizing the parent tab in DetailPane

When the first level-1 child is added (`createDetailPane()` called the first time),
we conditionally insert a synthetic parent tab and reparent the parent form into it:

```java
int wno = headerTab.getGridTab().getWindowNo();
boolean detailMode = "Y".equals(Env.getContext(Env.getCtx(), wno, "_OpenedAsDetail"));
if (detailMode) {
    String parentLabel = headerTab.getGridTab().getName();
    detailPane.addParentTab(parentLabel, null);
    if (headerTab instanceof ADTabpanel ap) {
        Tabpanel parentPanel = detailPane.getParentTabpanel();
        if (parentPanel != null) ap.reparentFormTo(parentPanel);
        ap.forceFormView();
    }
}
```

`_OpenedAsDetail` is set by `TabbedDesktop.openWindow` when the window is being opened
with a query (i.e. via pencil/dblclick). For list-mode windows the flag is absent and
this whole block is skipped — the original layout stays.

### 3c. Skip child auto-select when parent is selected

`updateTabState` originally re-selected a child when the current selection's
`getADTabpanel(idx)` returned `null`. With our parent at index `-1` (child semantics),
that returns `null` → it would always re-select a child away from the parent. Guard:

```java
if (headerTab.getDetailPane().isParentTabSelected()) {
    // nothing to do — keep parent selected
} else if (headerTab.getDetailPane().getADTabpanel(selected) == null
        || !headerTab.getDetailPane().isTabVisible(selected)) {
    // original re-select loop
}
```

---

## 4. `ADTabpanel.java` — North placement, force form, helpers

### 4a. DetailPane goes to NORTH not SOUTH

```java
North north = borderLayout.getNorth();
if (north == null) {
    north = new North();
    borderLayout.appendChild(north);
    north.addEventListener(Events.ON_OPEN, this);
    north.addEventListener(Events.ON_SLIDE, this);
}
north.appendChild(component);

north.setVisible(form != null && form.isVisible());
north.setOpen(true);                                   // ← always open
LayoutUtils.removeSclass("slide", north);              // ← clear collapsed sclass
ZKUpdateUtil.setHeight(formContainer.getNorth(), "85vh");
```

`setOpen(true)` was important — for some Document windows, the per-window "open detail"
preference defaulted to closed and rendered the entire NORTH region with `display:none`.

All sibling references throughout the file flipped `formContainer.getSouth()` →
`formContainer.getNorth()` (replace_all).

### 4b. Track form visibility in `switchRowPresentation`

```java
@Override
public void switchRowPresentation() {
    if (form.isVisible()) {
        form.setVisible(false);
        ((HtmlBasedComponent)form.getParent()).setStyle("");
    } else {
        form.setVisible(true);
        ((HtmlBasedComponent)form.getParent()).setStyle("overflow-y: auto; max-height: 100%;");
    }
    setGroupTabboxVisibility();
    listPanel.setVisible(!form.isVisible());
    if (listPanel.isVisible()) { listPanel.refresh(gridTab); listPanel.scrollToCurrentRow(); listPanel.invalidate(); }
    else { listPanel.deactivate(); }
    if (formContainer != null && formContainer.getNorth() != null) {
        formContainer.getNorth().setVisible(form.isVisible());     // hide DetailPane in list view
    }
    Events.sendEvent(this, new Event(ON_SWITCH_VIEW_EVENT, this));
}
```

### 4c. New public methods

```java
public Borderlayout getFormContainer() { return formContainer; }

public void reparentFormTo(Component newParent) {
    Component formDiv = form.getParent();              // the "adtab-form" Vlayout
    if (formDiv != null && formDiv.getParent() != newParent) {
        formDiv.setParent(newParent);                  // moves form + tabbox + listPanel
    }
}

public void forceFormView() {
    form.setVisible(true);
    if (form.getParent() instanceof HtmlBasedComponent c) {
        c.setStyle("overflow-y: auto; max-height: 100%;");
    }
    if (listPanel != null) listPanel.setVisible(false);
}
```

`reparentFormTo` moves the **form's container Vlayout** (which holds form + group tabbox
+ listPanel together), not just the `Grid form` widget — so the whole header content
stays cohesive when relocated into the parent tabpanel.

---

## 5. `DetailPane.java` — parentTabOffset translation

Single biggest change. We insert a synthetic Tab+Tabpanel at index 0 of the existing
`tabbox`, and translate every public child-index API by `parentTabOffset` (0 normally,
1 after `addParentTab`).

### 5a. Field + helper

```java
private int parentTabOffset = 0;
private EventListener<Event> parentTabSelectListener;
private int adj(int childIdx) { return childIdx + parentTabOffset; }
```

### 5b. `addParentTab` — inserts the synthetic tab

```java
public void addParentTab(String label, EventListener<Event> onParentSelect) {
    if (parentTabOffset > 0) return;
    Tabs tabs = tabbox.getTabs();         // create if null
    Tabpanels tabpanels = tabbox.getTabpanels();
    Tab parentTab = new Tab(label);
    Tabpanel parentPanel = new Tabpanel();
    parentPanel.setStyle("overflow-y:auto; overflow-x:hidden;");
    if (tabs.getChildren().isEmpty()) tabs.appendChild(parentTab);
    else                              tabs.insertBefore(parentTab, tabs.getChildren().get(0));
    if (tabpanels.getChildren().isEmpty()) tabpanels.appendChild(parentPanel);
    else                                   tabpanels.insertBefore(parentPanel, tabpanels.getChildren().get(0));
    parentTabOffset = 1;
    parentTabSelectListener = onParentSelect;
    parentTab.setSelected(true);
    tabbox.setSelectedIndex(0);
    prevSelectedIndex = 0;
    // defer-select to defeat any subsequent selection change during init
    Events.echoEvent("onForceSelectParentTab", this, null);
    addEventListener("onForceSelectParentTab", e -> {
        if (parentTabOffset > 0 && tabbox.getSelectedIndex() != 0) tabbox.setSelectedIndex(0);
    });
}
```

The deferred `onForceSelectParentTab` covers a race where iDempiere's own init
post-events change the selected tab; the echo fires after them and re-selects parent.

### 5c. Indexed APIs translated

| API (caller-facing semantics: child index) | Internal translation |
|---|---|
| `getSelectedIndex()` returns -1 when parent is selected | `tabbox.getSelectedIndex() - parentTabOffset` |
| `setSelectedIndex(i)` | `tabbox.setSelectedIndex(i + parentTabOffset)` |
| `getTabcount()` returns child count only | `tabs.size() - parentTabOffset` |
| `getADTabpanel(i)` returns null for i<0 | uses `adj(i)` |
| `setTabVisibility(i, v)` / `isTabVisible(i)` / `setTabEnabled(i, v)` / `isTabEnabled(i)` | use `adj(i)` |
| `updateToolbar` / `updateProcessToolbar` / `disableToolbar` | use `adj(getSelectedIndex())` |
| `fireActivateDetailEvent` | early-returns when parent is selected (no IADTabpanel to activate) |

### 5d. Existing onSelect listener gains a parent branch

```java
tabbox.addEventListener(Events.ON_SELECT, new EventListener<Event>() {
    @Override
    public void onEvent(Event event) throws Exception {
        if (parentTabSelectListener != null) parentTabSelectListener.onEvent(event);
        if (isParentTabSelected()) {
            Executions.getCurrent().setAttribute(TABBOX_ONSELECT_ATTRIBUTE, Boolean.TRUE);
            return;                                     // skip detail-activate
        }
        fireActivateDetailEvent();
        Events.postEvent(new Event(ON_POST_SELECT_TAB_EVENT, DetailPane.this));
        Executions.getCurrent().setAttribute(TABBOX_ONSELECT_ATTRIBUTE, Boolean.TRUE);
    }
});
```

`isParentTabSelected()` is `parentTabOffset > 0 && tabbox.getSelectedIndex() < parentTabOffset`.

---

## 6. `AbstractADWindowContent.java` — intercept `+`

Top of `onNew()`:

```java
public void onNew() {
    boolean isDetailMode = "Y".equals(Env.getContext(Env.getCtx(), curWindowNo, "_OpenedAsDetail"));
    boolean isHeaderTab  = adTabbox.getSelectedIndex() == 0;
    if (!isDetailMode && isHeaderTab && gridWindow != null) {
        Env.setContext(Env.getCtx(), "_ForceOpenAsDetail", "Y");
        SessionManager.getAppDesktop().openWindow(gridWindow.getAD_Window_ID(), null,
            new Callback<ADWindow>() {
                @Override public void onCallback(ADWindow w) {
                    if (w != null && w.getADWindowContent() != null) {
                        w.getADWindowContent().onNew();   // recurse in the new window — now in detail mode
                    }
                }
            });
        return;
    }
    // ... original onNew body (BEFORE_NEW validator + onNewCallback)
}
```

The session-level `_ForceOpenAsDetail` flag is consumed by `TabbedDesktop.openWindow` on
the very next window creation, then cleared. Pairs with detail-mode logic in `CompositeADTabbox`.

---

## 7. `TabbedDesktop.openWindow` — set `_OpenedAsDetail` flag

```java
public void openWindow(int windowId, MQuery query, Callback<ADWindow> callback) {
    final ADWindow adWindow = new ADWindow(Env.getCtx(), windowId, query);
    final DesktopTabpanel tabPanel = new DesktopTabpanel();
    int windowNo = adWindow.getADWindowContent().getWindowNo();
    boolean forceDetail = "Y".equals(Env.getContext(Env.getCtx(), "_ForceOpenAsDetail"));
    if (forceDetail) Env.setContext(Env.getCtx(), "_ForceOpenAsDetail", "");   // consume
    if (query != null || forceDetail) {
        Env.setContext(Env.getCtx(), windowNo, "_OpenedAsDetail", "Y");
    }
    // ... rest unchanged
}
```

Two ways a window is treated as "detail":
1. Caller passed a non-null `MQuery` (pencil/dblclick path).
2. `_ForceOpenAsDetail` session flag (the `+` path).

---

## 8. `AEnv.getDialogHeader` — clean tab title

```java
public static String getDialogHeader(Properties ctx, int windowNo, String prefix) {
    StringBuilder sb = new StringBuilder();
    if (prefix != null) sb.append(prefix);
    if (windowNo > 0) {
        sb.append(Env.getContext(ctx, windowNo, "_WinInfo_WindowName", false));
        if ("Y".equals(Env.getContext(ctx, windowNo, "_OpenedAsDetail", false))) {
            String identifier = Env.getContext(ctx, windowNo, "Name", false);
            if (Util.isEmpty(identifier)) identifier = Env.getContext(ctx, windowNo, 0, "Name", false);
            if (Util.isEmpty(identifier)) identifier = Env.getContext(ctx, windowNo, "DocumentNo", false);
            if (Util.isEmpty(identifier)) identifier = Env.getContext(ctx, windowNo, 0, "DocumentNo", false);
            if (Util.isEmpty(identifier)) identifier = Env.getContext(ctx, windowNo, "Value", false);
            if (Util.isEmpty(identifier)) identifier = Env.getContext(ctx, windowNo, 0, "Value", false);
            if (!Util.isEmpty(identifier)) sb.append(": ").append(identifier);
        }
    }
    String header = sb.toString().trim();
    if (header.length() == 0) header = ThemeManager.getBrowserTitle();
    if (header.endsWith(":")) header = header.substring(0, header.length()-1);
    return header;
}
```

List tabs (no `_OpenedAsDetail`) → bare window name. Detail tabs → `Name: identifier`,
single source picked in priority order (Name → DocumentNo → Value).

---

## Summary of helper API surface

```java
// ADTabpanel
public Borderlayout getFormContainer()
public void reparentFormTo(Component newParent)
public void forceFormView()
public void setHeaderContentVisible(boolean visible)   // legacy hook, kept for completeness

// DetailPane
public void addParentTab(String label, EventListener<Event> onParentSelect)
public Tabpanel getParentTabpanel()
public boolean isParentTabSelected()
public void setContentAreaVisible(boolean visible)

// CompositeADTabbox
static boolean openInNewWindowFormView(IADTabpanel tabPanel)
```

These additions are non-breaking: existing iDempiere code doesn't call them, so reverting
them is a delete-only operation if needed.
