# Awesome-Bank-Feed-Automation

# Awesome Bank Feed Automation [![Awesome](https://awesome.re)](https://awesome.re)



Top Bank Feed Automation (Opensource) 🌟 Star if you like it! 🌟



A curated list of the best open-source bank feed automation & open banking integration software, Open Banking / PSD2 / HBCI / FinTS & OFX banking connectors (AqBanking / Woob / Open Bank Project), self-hosted personal & business finance managers with automated bank sync (Firefly III / Actual Budget / Maybe), open-source ERP & accounting suites with bank reconciliation (Odoo / ERPNext / Akaunting), bank statement parsers (MT940 / CAMT.053 / OFX / QIF), and commercial SaaS bank feed & open banking platforms.



## Contents



- [Open-Source Software](#open-source-software)

  - [Open Banking APIs, Bank Scrapers & Direct Bank Feed Protocols (Plaid / Tink / TrueLayer Alternatives)](#open-banking-apis-bank-scrapers--direct-bank-feed-protocols-plaid--tink--truelayer-alternatives)

  - [Self-Hosted Personal & Business Finance Apps with Automated Bank Sync](#self-hosted-personal--business-finance-apps-with-automated-bank-sync)

  - [Open-Source Accounting & ERP Suites with Bank Reconciliation (Xero / QuickBooks Alternatives)](#open-source-accounting--erp-suites-with-bank-reconciliation-xero--quickbooks-alternatives)

  - [Plain-Text Accounting Bank Importers & Automated Categorization Engines](#plain-text-accounting-bank-importers--automated-categorization-engines)

  - [Bank Statement Parsers (MT940, CAMT.053, OFX, QIF, CSV & PDF)](#bank-statement-parsers-mt940-camt053-ofx-qif-csv--pdf)

  - [Workflow Automation & Financial Ledger Sync Engines](#workflow-automation--financial-ledger-sync-engines)

- [SaaS / Hosted Platforms](#saas--hosted-platforms)

- [Contributing](#contributing)

- [License](#license)



---



## Open-Source Software



### Open Banking APIs, Bank Scrapers & Direct Bank Feed Protocols (Plaid / Tink / TrueLayer Alternatives)



* [Open Bank Project (TESOBE)](https://openbankproject.com) - Leading open-source API platform for banks and fintechs providing standardized PSD2/Open Banking endpoints for account aggregation, transaction feeds, and payment initiation. ([Source Code](https://github.com))

* [AqBanking](https://aquamaniac.de) - Mature open-source C library and CLI tool supporting online banking protocols (HBCI, FinTS, EBICS, OFX Direct Connect) to fetch live bank statements and balances automatically. ([Source Code](https://github.com))

* [Woob (Web Outside Of Browsers)](https://woob.tech) - Open-source Python library and modular scraping framework supporting 100+ European and international banks to pull accounts, transactions, and statements via API/JSON. ([Source Code](https://gitlab.com))

* [plaid2text / plaid-sync](https://github.com) - Open-source CLI utilities for automating daily transaction downloads from Plaid-connected bank accounts into local databases and plain-text ledgers.

* [SimpleFIN Bridge Clients](https://simplefin.org) - Open protocol and community open-source connectors enabling read-only, privacy-preserving bank transaction syncing into self-hosted finance apps.



### Self-Hosted Personal & Business Finance Apps with Automated Bank Sync



* [Firefly III & Firefly III Data Importer](https://firefly-iii.org) - Self-hosted open-source personal and small-business finance manager featuring automated bank feed imports via GoCardless (Nordigen), Spectre/Salt Edge, CSV/CAMT.053, and rule-based transaction categorization. ([Source Code](https://github.com))

* [Actual Budget](https://actualbudget.org) - Local-first, open-source personal and small-business budgeting and cash-flow tool supporting automated bank syncing via GoCardless (EU/UK) and SimpleFIN (US/Canada). ([Source Code](https://github.com))

* [Maybe Finance](https://maybefinance.com) - Modern open-source personal finance and wealth management platform supporting multi-account aggregation, automated transaction syncing, and net-worth tracking. ([Source Code](https://github.com))

* [KMyMoney](https://kmymoney.org) - Cross-platform open-source double-entry finance manager with built-in AqBanking and OFX/HBCI online banking support for automated statement retrieval. ([Source Code](https://kde.org))



### Open-Source Accounting & ERP Suites with Bank Reconciliation (Xero / QuickBooks Alternatives)



* [Odoo Accounting & Bank Synchronization](https://odoo.com) - Modular open-source ERP and accounting suite backed by the Odoo Community Association (`account_statement_import_*`, `account_reconcile_oca`) supporting automated bank feeds, CAMT.053/MT940/OFX imports, and AI reconciliation matching. ([Source Code](https://github.com))

* [ERPNext Accounting](https://erpnext.com) - Comprehensive open-source ERP featuring Plaid bank feed integration, automated bank statement import, rule-based transaction matching, and multi-currency bank reconciliation. ([Source Code](https://github.com))

* [Akaunting](https://akaunting.com) - Free, open-source online accounting software supporting bank account connections, automated transaction imports, reconciliation rules, and cash-flow dashboards. ([Source Code](https://github.com))

* [BigCapital](https://bigcapital.ly) - Modern open-source core accounting and financial reporting application featuring bank feed imports, automated categorization rules, and instant bank reconciliation. ([Source Code](https://github.com))

* [GnuCash](https://gnucash.org) - Mature open-source double-entry accounting software featuring integrated AqBanking (HBCI/FinTS/OFX) support to download bank transactions directly into accounts. ([Source Code](https://github.com))



### Plain-Text Accounting Bank Importers & Automated Categorization Engines



* [Beancount & Fava (`beancount-reds-importers`)](https://github.io) - Open-source double-entry plain-text accounting ecosystem with modular bank statement importers (`OFX`, `CSV`, `QFX`) and automated matching pipelines. ([Source Code](https://github.com))

* [smart_importer](https://github.com) - Machine-learning plugin for Beancount and Fava that trains on historical ledger entries to automatically predict and assign expense/income accounts to imported bank feeds.

* [hledger](https://hledger.org) - Cross-platform plain-text accounting tool featuring powerful declarative CSV/OFX import rules for automating bank feed ingestion and reconciliation. ([Source Code](https://github.com))



### Bank Statement Parsers (MT940, CAMT.053, OFX, QIF, CSV & PDF)



* [ofxparse & ofxtools](https://github.com) - Pure Python open-source libraries for parsing and validating OFX (Open Financial Exchange) and QFX bank feed files.

* [mt940 (WoLpH)](https://github.com) - Fast, battle-tested open-source Python library for parsing SWIFT MT940 corporate bank statement files into structured objects.

* [Moov ISO 20022 (`camt.053` / `camt.054`)](https://github.com) - Open-source Go library for parsing and generating ISO 20022 XML bank-to-customer statement and notification feeds.

* [Tabula & Docling](https://tabula.technology) - Open-source PDF table and document extraction tools used to convert locked PDF bank statements into structured CSV/JSON feeds. ([Source Code](https://github.com))



### Workflow Automation & Financial Ledger Sync Engines



* [n8n](https://n8n.io) - Fair-code / open-source workflow automation platform with native PostgreSQL, Google Sheets, webhook, and AI Agent nodes for syncing bank feed webhooks into ERPs and Slack alerts. ([Source Code](https://github.com))

* [Formance Ledger & Blnk](https://formance.com) - Open-source programmable financial ledgers designed to ingest bank feed transactions and automate real-time reconciliation across fintech accounts. ([Source Code](https://github.com))



---



## Sector Overview & Market Dynamics

The global open banking and bank feed automation market is estimated at **$42 billion to $46.5 billion in 2026** (up from ~$35B–$37B in 2025), growing at a projected **15%–25% CAGR**. The sector is **fragmented** with low overall concentration: while major networks like Visa (Tink), Mastercard (Finicity), and Plaid lead specific regions and verticals, the top players capture a modest share alongside a large ecosystem of regional aggregators, compliance networks, and accounting platforms.

---

## SaaS / Hosted Platforms

| Platform | Description | Company Size (Revenue / Valuation) | Starting Price | Free Tier / Trial Limits |
| :--- | :--- | :--- | :--- | :--- |
| [Tink (Visa)](https://tink.com) | European Open Banking platform offering unified APIs for real-time bank account aggregation, transaction enrichment, income verification, and Pay by Bank. | ~$40.0B annual revenue (Visa FY25; Tink acquired for €1.8B) | Enterprise/volume-based contract (no public self-serve tier) | Free forever developer sandbox (`console.tink.com`) with simulated/mock bank providers only; no live consumer data |
| [Mastercard Open Banking (formerly Finicity)](https://mastercard.com) | Enterprise Open Banking platform providing real-time bank account verification, transaction data feeds, cash-flow underwriting, and payment initiation. | ~$32.8B annual revenue (Mastercard FY25; Finicity acquired for $825M) | Custom enterprise/API-volume contract (no public self-serve tier) | Free forever "Test Drive" sandbox with unlimited mock data & test institutions; no live production free trial |
| [QuickBooks Online (Intuit Bank Feeds)](https://intuit.com) | Small-business accounting platform offering automated daily bank and credit card feeds, Intuit Assist categorization, and instant reconciliation. | ~$18.8B annual revenue (Intuit FY25) | $20/mo (Solopreneur) / $38/mo (Simple Start) | 30-day free trial with full tier access (or QuickBooks Free at $0/mo with strict monthly invoice & receipt caps) |
| [Xero (Automated Bank Feeds)](https://xero.com) | Cloud accounting platform featuring direct bank feeds with over 21,000 global financial institutions, AI-assisted bank reconciliation, and automated cash-coding rules. | ~$1.58B annual revenue (FY26; NZ$2.75B) | $29/mo (Starter / Ignite plan) | 30-day free trial with full core feature access (no credit card required); Starter tier caps at ~20 invoices & ~10 bills/mo |
| [Envestnet Yodlee](https://yodlee.com) | Enterprise financial data aggregation and Open Banking analytics platform delivering normalized bank feeds, transaction enrichment, and credit insights globally. | ~$1.25B–$1.3B annual revenue (FY24; taken private by Bain Capital in 2025) | Activity-based + platform fee (Launch/Enterprise quote) | Free forever developer sandbox with preconfigured test users & mock data only; no live financial institution linking |
| [Plaid](https://plaid.com) | Leading financial data network and Open Finance API enabling applications to connect securely to 12,000+ banks for real-time transaction feeds, balances, identity, and ACH auth. | ~$8.0B valuation (2026); ~$500M+ ARR | Pay-as-you-go (~$0.25–$0.60/mo per Transactions item; ~$1.00–$1.25 per Auth connection) | Free forever Sandbox (unlimited mock data) + Production Trial capped at **10 live Production Items** for the team lifetime |
| [FreshBooks](https://freshbooks.com) | Cloud accounting and invoicing software featuring automated bank connections, daily expense imports, and receipt-to-transaction matching. | ~$1.0B valuation (~$55M–$78M est. annual revenue) | $23/mo (Lite plan; 1 user, up to 5 billable clients) | 30-day free trial with full feature access (no credit card required) |
| [TrueLayer](https://truelayer.com) | Global Open Banking network powering instant bank-to-bank payments, real-time account data feeds, and identity verification across the UK and Europe. | ~$700M valuation; £28.2M (~$36.6M) FY25 revenue | Scale tier est. from ~$261/mo + per-transaction fees | Free forever Sandbox (`api.truelayer-sandbox.com`) with mock providers & test payment caps; no live customer access |
