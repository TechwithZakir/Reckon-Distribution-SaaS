# Users carried over from the previous reckonerp.rdblbd.com

Source: `20261219_183900-reckonerp_rdblbd_com-database.sql.gz`
(in `~/prebuild-backup-20261219` on the server), read into a scratch database.

Old app set: frappe 16.34.0, erpnext 16.35.0, hrms, crm (develop),
reckon_real_estate, reckon_accounts, naidapa_theme. No SaaS platform.

## Logins

| Login | Full name | Type | Enabled | Role profile | Module profile | Time zone | Last login |
|---|---|---|---|---|---|---|---|
| aklas.rdbl@gmail.com | Md Aklas Uddin | System User | yes | Sales | rdbl bd | Asia/Kolkata | 2026-12-09 |
| ariful.rdbl@gmail.com | Md Ariful Islam | System User | yes | Sales | rdbl bd | Asia/Dhaka | 2026-09-10 |
| rdbltdbd@gmail.com | Monir Mostafiz | System User | yes | Sales | rdbl bd | Asia/Dhaka | 2026-09-12 |
| jamal.rdbl@gmail.com | Md. Jamal Hosen | System User | yes | Accounts | Accounts | Asia/Dhaka | 2026-09-26 |

`Administrator` and `Guest` are built in and are not migrated.

## Roles

**aklas.rdbl@gmail.com** (34 roles — effectively the site administrator)
Accounts Manager, Accounts User, Analytics, Auditor, Customer, Dashboard Manager,
Employee, Employee Self Service, Expense Approver, HR Manager, HR User, Inbox User,
Interviewer, Item Manager, Leave Approver, Prepared Report User, Projects Manager,
Projects User, Purchase Manager, Purchase Master Manager, Purchase User,
Reckon Accounts Manager, Reckon Accounts User, Reckon Real Estate Manager,
Reckon Real Estate User, Report Manager, Sales Manager, Sales Master Manager,
Sales User, Stock Manager, Stock User, Supplier, Support Team, System Manager

**jamal.rdbl@gmail.com** (16 roles)
Accounts Manager, Accounts User, Employee, Employee Self Service, Expense Approver,
HR Manager, HR User, Item Manager, Leave Approver, Purchase Manager,
Purchase Master Manager, Reckon Accounts Manager, Reckon Accounts User,
Reckon Real Estate Manager, Sales Master Manager, Stock Manager

**ariful.rdbl@gmail.com** (4 roles)
Reckon Real Estate User, Sales Manager, Sales User, Stock User

**rdbltdbd@gmail.com** (4 roles)
Reckon Real Estate User, Sales Manager, Sales User, Stock User

## Access restrictions (User Permission)

| Login | Allow | Value |
|---|---|---|
| aklas.rdbl@gmail.com | Company | Rafat Developers & Builders Ltd |
| aklas.rdbl@gmail.com | Employee | HR-EMP-00001 |
| ariful.rdbl@gmail.com | Company | Rafat Developers & Builders Ltd |
| ariful.rdbl@gmail.com | Employee | HR-EMP-00002 |
| jamal.rdbl@gmail.com | Company | Rafat Developers & Builders Ltd |
| rdbltdbd@gmail.com | Company | Rafat Developers & Builders Ltd |
| rdbltdbd@gmail.com | Employee | HR-EMP-00003 |

Every user was scoped to the single company **Rafat Developers & Builders Ltd**.
Each also carries 31-32 Block Module rows, which come from the module profile
rather than being set per user.

## What does not transfer as-is

- **Employee links** (HR-EMP-00001/2/3) point at Employee records that do not exist
  on a fresh empty site. Those two permissions can only be recreated after the
  Employees are created.
- **Role Profile** (`Sales`, `Accounts`) and **Module Profile** (`rdbl bd`,
  `Accounts`) are records in their own right and must be recreated before the
  users can reference them.
- Roles that came from apps no longer installed are gone; roles from the new apps
  (`reckon_saas_platform`, `reckon_accounts_saas`, `reckon_hrms`, `reckon_crm`)
  did not exist before and are not in this list.
- **Passwords** are stored as hashes in `__Auth`. They can be copied across so the
  four people keep their current passwords, or each can be reset instead.
