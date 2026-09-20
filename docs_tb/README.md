# iDempiere UI Customizations — Technical Reference

This folder documents the iDempiere fork's UI customizations layered on top of upstream
release-12 (commit `bb9fa9c`). Two flavours of change apply:

1. **Code edits** in `org.adempiere.ui.zk` (the ZK web UI plugin).
2. **DB-level data changes** in core dictionary tables (`AD_Tab`, `AD_ToolBarButton`,
   `AD_Window`).

| Doc | Purpose |
|------|---------|
| [overview.md](overview.md) | What the customized UX looks like end-to-end |
| [code-changes.md](code-changes.md) | Per-file walkthrough of every Java edit |
| [db-changes.md](db-changes.md) | DB writes, rationale, rollback SQL |
| [build-deploy.md](build-deploy.md) | How to compile / hot-deploy / restart locally |
| [multi-tenant-provisioning.md](multi-tenant-provisioning.md) | SaaS auto-provisioning: REST API over `MSetup` + UserDef profiles |
| [open-questions.md](open-questions.md) | Known gaps & follow-ups |

Backup: branch `customizations-only` on `git@github.com:pialmmh/idempiere.git`
(orphan branch, snapshot of changed files only).
