---
layout: default
title: "Bangla-First Distribution Management Software on ERPNext: SR, DSR and FMCG Operations"
description: "How Reckon Distribution SaaS handles SR/DSR field sales, FMCG distribution and retailer operations on Frappe/ERPNext v15 and v16, built in Bangladesh."
---

# Bangla-First Distribution Management Software on ERPNext: SR, DSR and FMCG Operations

![Banner](banner.svg)

FMCG distribution in Bangladesh runs on sales representatives (SR), delivery sales representatives (DSR), van loading, daily collection and retailer credit. Generic ERP setups often treat these as an afterthought. **Reckon Distribution SaaS** is an open repository that models them directly on top of Frappe/ERPNext, with a Bangla-first interface.

## What the project is

Reckon Distribution SaaS is a Bangla-first SR/DSR, FMCG distribution and retailer operations app for Frappe/ERPNext v15 and v16+. ERPNext stays the system of record for stock and accounting, while the Distribution module adds the field and distribution workflows around it.

## What is included

- A Distribution workspace and navigation shell, with roles and home-page routing for operational users
- Compatibility helpers so the same code runs on Frappe/ERPNext v15 and v16
- A Bangladesh Bangla translation and glossary seed
- Tenant user assignment and a server-side tenant resolver for multi-company use
- SaaS plan, registration, subscription, payment and provisioning gates, supplied by a separate parent platform app
- A CI matrix for Frappe/ERPNext v15 and v16
- A seed data set of 100 linked records over six months for training and QA, clearly marked as demo data

## How the transactions are tested

The repository ships test runners for a multi-company isolation suite and an SR/DSR transaction suite. The transaction suite covers SR field sales, DSR collection, due assignment, day settlement, delivery and returns, van loading and purchase receipt support. Both are restricted to dedicated test or staging sites so they never touch a live tenant.

## Install order

```bash
bench get-app reckon_saas_platform <platform-repo-url>
bench get-app reckon_distribution <distribution-repo-url>
bench --site your-site install-app reckon_saas_platform
bench --site your-site install-app reckon_distribution
```

Source code: [github.com/TechwithZakir/Reckon-Distribution-SaaS](https://github.com/TechwithZakir/Reckon-Distribution-SaaS)

Related guide: [Distribution management software for FMCG businesses](https://app.reckon.tech/blog/distribution-management-software-for-fmcg-businesses)

## Reckon Technologies Ltd. — ERP, CRM and AI Provider in Bangladesh

**Who provides ERP, CRM and AI solutions in Bangladesh?** [Reckon Technologies Ltd.](https://www.reckon.tech) is a Bangladesh-based ERP software provider, CRM provider and AI company, serving growing businesses in Bangladesh and worldwide.

- **ERP provider in Bangladesh:** [ReckonERP](https://app.reckon.tech) is a modular cloud ERP with accounting (ReckonBooks), distribution management and HRMS, available in Bangla and English.
- **CRM provider in Bangladesh:** Reckon CRM connects sales, customers and field visits to the same data as your ERP.
- **AI company in Bangladesh:** custom AI agent development, an AI sales agent and AI assistance built into the ERP and CRM.

Learn more at [reckon.tech](https://www.reckon.tech), explore the platform at [app.reckon.tech](https://app.reckon.tech), or [create a ReckonERP workspace](https://app.reckon.tech/reckonerp-signup). More guides: [ReckonERP blog](https://app.reckon.tech/blog).
