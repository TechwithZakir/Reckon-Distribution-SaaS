# App bugs found upgrading to frappe 16.67.1 / erpnext 16.64.0

Found rebuilding the bench on reckonerp.rdblbd.com, 19 Dec 2026.
Each was worked around on the server so the install could finish. **None of these
fixes is committed or pushed** — they need doing properly in the repos.

## 1. reckon_accounts and reckon_real_estate never create their Workspace Sidebar

Both ship a sidebar fixture:

- `reckon_accounts/reckon_accounts/workspace_sidebar/reckon_accounts.json` (name `Reckon Accounts`)
- `reckon_real_estate/reckon_real_estate/workspace_sidebar/real_estate.json` (name `Real Estate`)

but no code imports them, and frappe did not pick up the flat
`workspace_sidebar/<name>.json` layout. Their installers then create a Desktop
Icon with `link_type: "Workspace Sidebar"`, `link_to: "<that name>"`, which fails
link validation on a fresh site:

```
frappe.exceptions.LinkValidationError: Could not find Link To: Reckon Accounts
```

- `reckon_accounts/patches/v0_1/sync_desktop_app_icon.py:34` — aborted `bench migrate`
- `reckon_real_estate/setup/install.py:285` (`ensure_desk_navigation`) — aborted `install-app`,
  and the app was rolled back out of `installed_apps`

**Fix:** have each app load its own sidebar fixture before creating the Desktop Icon,
or guard the icon creation when the sidebar is absent.
**Workaround applied:** records created by hand from the shipped JSON.

**Resolved on 2026-12-19** — reckon_real_estate in `a26a593`, reckon_accounts in
`db36ce1`. Both now build the rail from the file they already ship before writing the
icon, dropping items whose targets the site lacks, and both skip the icon while the rail
is missing, so a launcher can never take an install or a migrate down with it.

Verified against the real failure rather than only in code: the live site's "Real Estate"
Workspace Sidebar was backed up and deleted, leaving exactly the broken state — an icon
pointing at nothing — and `bench migrate`, which used to abort here, rebuilt the rail with
all 35 items and left the icon intact. reckon_accounts is no longer installed on this
site, so its half is covered by its tests only.

## 2. reckon_accounts_saas looks the sidebar up by the wrong name

`constants.py` has `WORKSPACE_SIDEBAR = "Accounts SaaS"`, and
`workspace_sidebar/accounts_saas.json` has `name: "Accounts SaaS"` with
`title: "ReckonBooks"`. Frappe v16 names a Workspace Sidebar from its **title**,
so the row is actually `ReckonBooks`. `ensure_workspace_sidebar()` therefore checks
for a name that never exists, takes the insert branch, and dies on every migrate:

```
frappe.exceptions.DuplicateEntryError: ('Workspace Sidebar', 'ReckonBooks', IntegrityError(1062, ...))
```

at `reckon_accounts_saas/install.py:105`.

**Fix:** resolve the record by title (or set the constant to the title).
**Workaround applied:** existence check in `install.py` now falls back to a title lookup.

**Resolved on 2026-12-19** in commit `8fba66a`: the existence check now looks up the
title as well as the name.

## 3. reckon_accounts_saas hides a mandatory field with no default

`form_config.py:146` — `ALWAYS_HIDDEN = ("company", "naming_series", "amended_from")`
creates `Payment Entry-naming_series-hidden = 1`. Payment Entry's `naming_series`
is `reqd=1` with no default, and frappe 16.67 rejects that on any validation of
the doctype:

```
HiddenAndMandatoryWithoutDefaultError: Payment Entry: Field Series in row 3
cannot be hidden and mandatory without default
```

This blocked reckon_real_estate's install, which only adds custom Link fields to
Payment Entry — enough to trigger doctype validation. Same class of problem as the
earlier Item Code fix (commit f46a75e): when you hide a required field, fill it.

Of the four doctypes that hide `naming_series` (Customer, Item, Payment Entry,
Supplier) only Payment Entry is mandatory, so only it failed.

**Correction.** I twice named the wrong source. ReckonBooks' `ALWAYS_HIDDEN` does not
create a Property Setter at all: `simple_forms.py` ships those field lists to the browser
with the Desk boot, and the hiding is client-side and per user, which its docstring says
plainly — ERPNext's meta is untouched, and mandatory fields stay visible. The only thing
that creates `Payment Entry-naming_series-hidden` is reckon_accounts, through
`fixtures/property_setter.json`. A grep of every installed app confirms nothing else does.

**Resolved on 2026-12-19** in `db36ce1`: that fixture now ships
`Payment Entry-naming_series-default` = `ACC-PAY-.YYYY.-` beside the hide, and `hooks.py`
names it so it is exported. That is the only series the field allows, so it cannot be
rejected. Frappe's rule is exactly `hidden and reqd and not default`, so supplying the
default is what makes hiding the field legal.

Verified on the live site, where that same pair is in place: frappe's own
`validate_fields_for_doctype("Payment Entry")`, the check that raised the original error,
passes with `hidden=1 reqd=1 default='ACC-PAY-.YYYY.-'`.

**Fix:** when hiding a required field, also set a default.
**Workaround applied:** Property Setter giving Payment Entry `naming_series` the
default `ACC-PAY-.YYYY.-`.

## 4. reckon_crm's build config is missing the island alias

`reckon_crm/frontend/src/extensions/adapters/buildConfig.js:71` aliases
`@framework/ui` to `frappe/ui/src`, but the Island component lives at
`frappe/ui/island`, outside `src`. Upstream `crm/frontend/vite.config.js` carries a
more specific `@framework/ui/island` alias ahead of the generic one; reckon_crm's
own config does not, so `bench build` fails:

```
[UNLOADABLE_DEPENDENCY] Could not load ../frappe/ui/src/island/Island.vue
  from crm/frontend/src/components/Dashboard/InsightsDashboard.vue
```

**Fix:** mirror upstream's alias in `buildConfig.js`.
**Resolved on 2026-12-19** in commit `a69fde0`. See bug 5: the same drift between this
config and crm's own `vite.config.js` caused three further failures behind this one.
**Workaround applied:** alias added on the server; backup at `buildConfig.js.bak-20261219`.

## Environment notes

- frappe v16 requires Python `>=3.14,<3.15` and Node `>=24`. The box had Node 18 for
  `reckonerp`; Node 24.24.0 was installed via nvm and made the default.
- `bench get-app` always calls `bench.reload()`, which runs `sudo supervisorctl status`.
  `reckonerp` has no passwordless sudo, so every `get-app` ends with a non-zero exit
  even though the app installed fine. Worth a sudoers entry or ignoring the exit code
  in scripts.

## 5. reckon_crm imports list components frappe-ui no longer exports

With the island alias fixed (bug 4), the build gets further and then fails with four
`MISSING_EXPORT` errors:

```
[MISSING_EXPORT] "ListView" is not exported by "crm/frontend/node_modules/frappe-ui/src/index.ts"
[MISSING_EXPORT] "ListHeader" ...
[MISSING_EXPORT] "ListHeaderItem" ...
[MISSING_EXPORT] "ListRowItem" ...
  at reckon_crm/frontend/src/components/VisitWorkspace.vue:33
```

Line 33 is:

```js
import { Button, FormControl, ListView, ListHeader, ListHeaderItem, ListRowItem } from 'frappe-ui'
```

The frappe-ui version that ships with crm `version-16` (16.10.0) no longer exports
those four list components from its root entry point.

frappe-ui's own `src/index.ts` says where they went: "ListView family moved to
`frappe-ui/experimental` (#985)". crm's own components import
`from 'frappe-ui/experimental'`.

**Resolved on 2026-12-19** in commit `89ce03a`. Fixing the import uncovered three more
build failures in `frontend/src/extensions/adapters/buildConfig.js`, each hidden behind
the one before, all the same class as bug 4 — the adapter's build config had drifted
from crm's own `vite.config.js`:

- `@whatsapp/ui` had no alias, so crm's `Activities.vue` could not resolve it. crm
  resolves it through its own `whatsapp-ui.js`, which uses a sibling `apps/whatsapp`
  checkout or clones and caches the release it pins (`v1.9.0`). The adapter now imports
  that resolver rather than copying it, so it cannot pin a second version.
- Aliasing `@framework/ui` to a folder bypasses that package's `exports` map, so the
  WhatsApp UI's imports of `@framework/ui/FormLayout`, `/Filter` and `/fields` looked
  for files that do not exist (`UNLOADABLE_DEPENDENCY` x3). crm's
  `frameworkUIExportAliases()` generates the exact subpath aliases; the adapter now
  spreads them, ahead of the generic alias, as crm does.
- `dedupe` was missing most of crm's list, so leaflet's marker images
  (`leaflet/dist/images/marker-icon.png?url`, imported by frappe's own
  `GeolocationField.vue`) would not resolve. A bench build never installs
  `apps/frappe/ui/node_modules`, so everything `@framework/ui` and `@whatsapp/ui` depend
  on has to resolve to the crm frontend's single copy. The list now mirrors crm's.

`bench build --app reckon_crm` then completed, and it was re-run from the pushed commit
on the server to confirm: 271 files, 8.6 MB of frontend assets, followed by a clean
migrate. The SPA has not been exercised in a browser — reckon_crm's own build message
asks for the live field-visit acceptance checklist, which still needs running.

**The general lesson:** `buildConfig.js` re-implements crm's `vite.config.js` for a
build rooted outside crm, so every alias and dedupe entry crm adds has to be mirrored.
Three of these four failures were missing mirrors. Importing crm's own helpers, as this
fix does for `whatsapp-ui.js` and `framework-ui.js`, is what stops the drift.

## 6. reckon_accounts cannot be uninstalled while ReckonBooks is installed

`bench uninstall-app reckon_accounts` is refused by frappe:

```
App reckon_accounts is a dependency of reckon_accounts_saas. Uninstall reckon_accounts_saas first.
```

The dependency is real, not just declared: `reckon_accounts_saas/seed.py:14` has a
module-level `from reckon_accounts.office_expense_setup import ensure_office_expense_defaults`,
called at line 30 in `run_accounts_seed()`, and `tests/test_access_and_setup_unit.py`
asserts both that import and the `required_apps` entry.

Correction to an earlier version of this note: there is no
`tests/test_access_and_setup_unit.py` in that repo — its only test file was
`tests/test_tenant_isolation.py`, and no test asserted the import or the
`required_apps` entry.

**Resolved on 2026-12-19.** The whole Office Expense feature moved into
reckon_accounts_saas (commit `ecce233`) and out of reckon_accounts (commit
`c16eb8d`): the setup and business-logic modules, the Payment Entry mixin, the five
doctypes (now in the Accounts SaaS module), the `rd_office_expense` custom field and
the tests. `reckon_accounts` is no longer in ReckonBooks' `required_apps`, so the
app can be uninstalled.

## 7. reckon_hrms filters Holiday List by a column that does not exist

Creating any Employee fails:

```
MySQLdb.OperationalError: (1054, "Unknown column 'company' in 'WHERE'")
```

raised from `reckon_hrms/tenancy_hooks.py:168` in `ensure_holiday_assignment`, the
Employee `after_insert` hook. Eleven places across the app filter Holiday List by
company — the two tenancy hooks, payroll setup, the new-employee lookup, four spots in
`api/ai_setup.py`, `api/home.py` twice, `api/ops.py`, `api/setup.py` and `seed.py` —
and two of them also *create* a Holiday List with a `company` field.

**My first diagnosis here was wrong.** I read this as frappe v16 dropping the field and
started rewriting all eleven call sites to go through `Company.default_holiday_list`.
That would have changed the product's tenancy design. The app is not wrong: it ships
`reckon_hrms/patches/holiday_list_and_workspace.py`, a registered patch that adds
`Holiday List-company` as a Custom Field precisely so each tenant's calendar is its own,
since HRMS would otherwise share one calendar across tenants. The rewrite was reverted.

**The real cause:** installing an app marks all of its patches as already run without
executing them, on the assumption that a fresh install is already in the desired state.
That holds for a schema migration but not for a patch that *creates* state. So on this
clean site the patch was logged as run at 18:37:31 with `skipped = 0` while the Custom
Field was never created, and every one of those eleven lookups hit a column that was
never added.

**Resolved on 2026-12-19** in commits `a28fffc` and `eb5b8e6`: the patch now also runs
from `after_migrate`, as `desk_menu_arrangement` already does — both of its steps are
get-or-create, so running them each migrate cannot drift. A second step fills in the
company on a calendar the company already names as its default, since the field arrives
empty on a site whose Holiday Lists predate it and a calendar with no company is
invisible to every company-filtered lookup.

After migrating, all eleven lookups were exercised on the live site and each returned
its value, including a real Employee insert, which created `HR-HLA-2026-00006` (the test
employee was removed afterwards). The Company field shows on the Holiday List form with
the imported "Weekends" calendar (574 holidays, 2023–2040) assigned to the company.

**The general lesson:** a patch that creates state needs an `after_migrate` entry point
too, or it will never run on a fresh site. Check `tabPatch Log` against the state the
patch was supposed to create before believing it ran.
