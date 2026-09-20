# Multi-Tenant Auto-Provisioning

## Goal

Turn iDempiere into a SaaS-style multi-tenant platform where new tenants can
self-register online and get fully provisioned automatically — no DBA, no
manual UI clicks, no half-broken AD trees.

A new tenant signup should result in:

1. A working `AD_Client` with org tree, accounting schema, calendar/period,
   default price list, document types, and BP record.
2. An admin user + a normal user, both able to log in immediately.
3. A pre-applied **UserDef profile** so the tenant's UI matches the SaaS
   product flavor we're selling them (e.g. "slim orders view": only
   `DocumentNo`, `DateOrdered`, `C_BPartner_ID`, `GrandTotal`, `DocStatus`).
4. A response payload usable by the signup frontend — `clientId`, `adminUserId`,
   login URL, initial password (or password-reset link).

## Why not raw SQL

Tenant creation in iDempiere is ~30+ INSERTs across interlinked tables:
`AD_Client`, `AD_Org`, `AD_Tree_*` (org/menu/account/BP/product), `AD_Role`,
`AD_Role_OrgAccess`, `AD_User`, `AD_User_Roles`, `C_AcctSchema`, `C_Element`,
`C_ElementValue` (loaded from CoA CSV), `C_Calendar`, `C_Year`, `C_Period`,
`C_Currency` link, `M_PriceList`, `C_DocType`, `C_BPartner` for the tenant
itself. Easy to leave half-broken (missing trees → empty menu, missing periods
→ can't post). Not a path we should walk.

## The right API surface

iDempiere already has the provisioning logic encapsulated. The Initial Client
Setup form is just a UI on top of `org.compiere.model.MSetup`:

```java
MSetup ms = new MSetup(ctx, windowNo, isDryRun);

ms.createClient(clientName, orgValue, orgName, adminUser, normalUser,
                phone, phone2, fax, email, taxId,
                adminEmail, normalEmail, setInitialPassword);

ms.createAccounting(currencyKP,
                    useProductDim, useBPDim, useProjectDim,
                    useCampaignDim, useSalesRegionDim, useActivityDim,
                    coaFile, useDefaultCoA, inactivateDefaults);

ms.createEntities(countryId, cityName, regionId, currencyId, postal, address1);

PrintUtil.setupPrintForm(ms.getAD_Client_ID(), null);
```

Reference:
- `org.adempiere.base.process/src/org/adempiere/process/InitialClientSetup.java:273-301`
  (the `SvrProcess` that the Initial Client Setup form runs)
- `org.idempiere.test/src/org/idempiere/test/base/InitialClientSetupTest.java:64`
  (parameter shape end-to-end, runnable as JUnit)
- `org.adempiere.base/src/org/compiere/model/MSetup.java` (the actual builder)

UserDef layer (column reorder, hide, rename — per client/role/user, no core
edits) uses sibling model classes:
- `MUserDefWin` (`AD_UserDef_Win`) — pin to `AD_Window_ID` + `AD_Client_ID` +
  optional `AD_Role_ID` / `AD_User_ID`
- `MUserDefTab` (`AD_UserDef_Tab`) — overrides per `AD_Tab_ID`
- `MUserDefField` (`AD_UserDef_Field`) — per-field `SeqNo`, `SeqNoGrid`,
  `IsDisplayed`, `IsDisplayedGrid`, `Name`

Runtime merges these on top of `AD_Field` at window load — originals untouched,
fully reversible by deleting the UserDef rows.

## Architecture

```
┌──────────────────────────┐
│ External signup frontend │
└──────────┬───────────────┘
           │ POST /api/tenants  { clientName, orgName, adminUser, ... }
           ▼
┌──────────────────────────┐    OSGi bundle: org.tb.provisioning
│ ProvisioningServlet      │    HTTP service registration
│  - input validation      │
│  - Trx boundary          │
└──────────┬───────────────┘
           │
           ▼
┌──────────────────────────┐
│ TenantProvisioner (Java) │
│   1. MSetup.createClient │
│   2. createAccounting    │
│   3. createEntities      │
│   4. setupPrintForm      │
│   5. applyUserDefProfile │
└──────────┬───────────────┘
           │
           ▼
   { clientId, adminUserId, normalUserId, loginUrl, initialPassword }
```

### REST contract (draft)

```
POST /api/tenants
Authorization: Bearer <provisioning-token>
Content-Type: application/json

{
  "clientName":   "BTCL",
  "orgValue":     "HQ",
  "orgName":      "BTCL HQ",
  "adminUser":    "btcl_admin",
  "adminEmail":   "admin@btcl.example",
  "normalUser":   "btcl_user",
  "normalEmail":  "user@btcl.example",
  "currencyIso":  "USD",
  "countryName":  "Bangladesh",
  "cityName":     "Dhaka",
  "useDefaultCoA": true,
  "userDefProfile": "slim-orders"
}

→ 200 OK
{
  "clientId":      1000017,
  "adminUserId":   1000042,
  "normalUserId":  1000043,
  "loginUrl":      "https://erp.example/webui",
  "initialPasswordSet": true,
  "appliedProfiles": ["slim-orders"]
}
```

### UserDef profiles

Profiles live as JSON resources in the bundle, e.g.
`profiles/slim-orders.json`:

```json
{
  "name": "slim-orders",
  "windows": [
    {
      "windowName": "Sales Order",
      "tabs": [
        {
          "tabName": "Order",
          "fields": [
            { "columnName": "DocumentNo",    "seqNoGrid": 10, "isDisplayedGrid": "Y" },
            { "columnName": "DateOrdered",   "seqNoGrid": 20, "isDisplayedGrid": "Y" },
            { "columnName": "C_BPartner_ID", "seqNoGrid": 30, "isDisplayedGrid": "Y" },
            { "columnName": "GrandTotal",    "seqNoGrid": 40, "isDisplayedGrid": "Y" },
            { "columnName": "DocStatus",     "seqNoGrid": 50, "isDisplayedGrid": "Y" },
            { "columnName": "*",             "isDisplayedGrid": "N" }
          ]
        }
      ]
    }
  ]
}
```

Applier resolves names → IDs (scoped by AD_Client_ID), creates `MUserDefWin`/
`MUserDefTab`/`MUserDefField` rows, applies wildcard hides last.

## Rollout plan

### Phase 1 — One-shot (derisk MSetup against our customizations)

Build a `SvrProcess` `ProvisionTenantQuick` that hard-codes BTCL params and
invokes `MSetup` + the UserDef applier. Deploy as a class into the running
plugin, run once via the iDempiere process runner. Validates that:

- our reparented DetailPane / forced grid view code doesn't break
  `MSetup`'s window/tab probing
- UserDef profile is correctly merged at runtime against our modified
  `ADTabpanel`/`CompositeADTabbox`
- `WindowType='M'` change doesn't trip MSetup's defaults

### Phase 2 — REST bundle

New OSGi bundle `org.tb.provisioning`:
- Registers an HTTP servlet via `org.osgi.service.http.HttpService`
- Bearer-token auth (token in `AD_SysConfig`)
- Wraps phase-1 logic in a transactional servlet
- JSON in / JSON out (Jackson — already on iDempiere classpath via
  `org.idempiere.fhir.*` deps; verify before adding)

### Phase 3 — Signup integration

External React signup form (separate repo, port in 7000 range per project
convention) → calls `/api/tenants` → polls for completion → redirects user
to `/webui` with prefilled login.

## Open questions

- **Login UX after signup**: do we email the initial password, force reset on
  first login, or use a one-time signed login link? (`MSetup.createClient`
  with `setInitialPassword=true` sets the password to the username — fine for
  internal but unsafe for SaaS. Need a post-step that randomizes + emails or
  marks the user `IsExpired='Y'`.)
- **CoA selection**: hardcode default for SaaS, or expose a country-driven
  CoA picker? `AccountingDefaultsOnly.csv` is fine for most; some tenants
  may need country-specific (e.g. Bangladesh-specific accounts).
- **Tenant subdomain / branding**: out of scope for v1, but the response
  shape should already include `clientId` so the gateway can route
  `<tenant>.erp.example` → set `AD_Client_ID` context.
- **Quota / rate-limit on /api/tenants**: open endpoint = abuse risk. Min:
  bearer token. Better: signup token issued by a separate SaaS portal.
- **Rollback on partial failure**: `MSetup.rollback()` exists and the
  `SvrProcess` already wires it; the REST wrapper must mirror that on every
  exception path.
- **UserDef profile drift**: when iDempiere upstream renames a column
  (`C_BPartner_ID` is stable, but custom fields aren't), the JSON profile
  silently no-ops on missing names. Need a validation pass at bundle load
  that logs unresolved column names per profile.

## Out of scope (for now)

- Tenant deletion / decommissioning (iDempiere has no clean uninstall path
  for a client; it's a separate hard problem).
- Cross-tenant data migration / merging.
- Per-tenant custom fields beyond UserDef (would require dynamic
  `AD_Column` creation — possible via `MColumn` + `sync()` but a much bigger
  surface to harden).
- Tenant-specific plugin loading (one OSGi runtime serves all tenants).
