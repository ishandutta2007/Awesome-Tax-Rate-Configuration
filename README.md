# Awesome-Tax-Rate-Configuration

# Top Tax Rate Configuration Tools Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Sales Tax, VAT & GST Calculation Engines, Jurisdiction Rules, Tax Code Mapping, E-Invoicing & Multi-Currency Billing*  
**Last updated: December 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Tax Rate Configuration**. These tools configure regional sales tax, VAT, and GST rates, map product tax codes, resolve jurisdiction boundaries (zip/postal/geolocation), validate VAT/GST numbers, and automate tax calculation across checkout, invoicing, and ERP workflows.

**Examples** include Xero Tax Rates, Avalara, TaxJar, Vertex, Sovos, Anrok, Quaderno, Sphere, Numeral, and QuickBooks Online (the category leaders).

**Open-source emphasis**: Dedicated open-source tax engines with live jurisdictional rate feeds are rare due to continuous statutory updates, so this section is heavily expanded with every major active open-source project for configurable ERP tax rule engines, e-commerce tax plugins, VAT/GST validation libraries, global tax rate datasets, and e-invoicing frameworks — ideal for fintech engineers, e-commerce developers, and ERP architects building transparent tax calculation workflows.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Xero (Tax Rates & Reporting)](https://xero.com)**  
  Cloud accounting software featuring configurable regional tax rates, compound tax rules, automated sales tax/VAT/GST calculations, and compliance reports.

- **[Avalara (AvaTax)](https://avalara.com)**  
  Enterprise tax compliance platform delivering real-time sales tax, VAT, and customs duty calculation across 19,000+ jurisdictions with automated filing.

- **[TaxJar (by Stripe)](https://taxjar.com)**  
  Cloud sales tax automation API and platform offering rooftop-accurate rate calculations, economic nexus tracking, and multi-state filing.

- **[Vertex](https://vertexinc.com)**  
  Enterprise indirect tax engine providing global sales tax, use tax, and VAT rate determination integrated with major ERPs and e-commerce platforms.

- **[Sovos](https://sovos.com)**  
  Global tax compliance and regulatory reporting software covering continuous transaction controls (CTC), e-invoicing, VAT determination, and tax determination APIs.

- **[Anrok](https://anrok.com)**  
  Global sales tax and VAT compliance platform built specifically for SaaS and digital businesses to monitor nexus, configure tax codes, and automate filings.

- **[Quaderno](https://quaderno.io)**  
  Automated tax management and invoicing tool for global digital sales handling US sales tax, EU/UK VAT, GST, and compliant tax receipts.

- **[Sphere](https://getsphere.com)**  
  AI-native global tax engine automating cross-border VAT/GST registration, real-time tax rate determination, and international tax compliance.

- **[Numeral](https://numeralhq.com)**  
  End-to-end sales tax and VAT compliance platform offering white-glove nexus monitoring, real-time checkout tax APIs, and automated remittance.

- **[QuickBooks Online (Automated Sales Tax)](https://intuit.com)**  
  Small business cloud accounting platform with location- and product-based automated sales tax rate configuration and filing support.


## Open-Source GitHub Projects

- **[Odoo (Fiscal Positions & Tax Engine)](https://github.com)**  
  Modular open-source ERP featuring configurable tax rules, fiscal position mapping (domestic/B2B/export), compound taxes, and localized VAT/GST charts of accounts.

- **[ERPNext (Frappe Tax Rules & Templates)](https://github.com)**  
  Comprehensive open-source ERP supporting granular item tax templates, multi-tier tax rules, GST/VAT compliance, and automated regional tax determination.

- **[Akaunting](https://github.com)**  
  Free, open-source online accounting software built on Laravel supporting custom fixed/percentage tax rates, compound taxes, and inclusive/exclusive pricing.

- **[Bigcapital](https://github.com)**  
  Modern open-source double-entry accounting platform with configurable multi-jurisdiction tax rates, line-item tax rules, and tax liability reporting.

- **[Kill Bill](https://github.com)**  
  Open-source subscription billing and payments platform offering a plugin architecture for custom tax engines, Avalara/TaxJar connectors, and invoice tax items.

- **[Lago](https://github.com)**  
  Open-source metering and usage-based billing API supporting organization- and customer-level tax rate configuration, tax codes, and itemized invoices.

- **[Invoice Ninja](https://github.com)**  
  Open-source invoicing and client billing platform supporting multi-tier invoice and line-item tax rates, inclusive/exclusive taxes, and regional tax reports.

- **[Saleor](https://github.com)**  
  Composable open-source headless commerce platform featuring flexible tax classes, country/channel tax rate overrides, and pluggable tax app webhooks.

- **[Medusa](https://github.com)**  
  Open-source modular commerce engine providing region-based tax providers, product tax-rate overrides, and extensible tax calculation strategies.

- **[WooCommerce (Core Tax Engine)](https://github.com)**  
  Leading open-source e-commerce platform with built-in standard, reduced, and zero tax classes, CSV tax rate table imports, and compound/shipping tax rules.

- **[Magento / Adobe Commerce Open Source](https://github.com)**  
  Enterprise open-source commerce platform featuring rule-based tax matrices combining customer tax classes, product tax classes, and geographic zones.

- **[PrestaShop](https://github.com)**  
  Open-source e-commerce solution offering country/state tax rules, eco-tax support, B2B VAT number handling, and localized tax packs.

- **[Sylius](https://github.com)**  
  Modern open-source PHP/Symfony e-commerce framework with a clean, extensible tax category, tax zone, and tax rate calculation engine.

- **[Spree Commerce](https://github.com)**  
  Open-source headless e-commerce platform featuring zone-based tax categories, included-in-price VAT support, and extensible tax calculators.

- **[Simple Sales Tax (WooCommerce)](https://github.com)**  
  Open-source WordPress/WooCommerce plugin providing automated US sales tax calculation and reporting via TaxCloud integration.

- **[EU VAT Validation Libraries (`pyvat` / `vat-validation` / `jsvat`)](https://github.com)**  
  Open-source utility libraries for offline checksum validation and VIES API verification of European Union and UK VAT identification numbers.

- **[Sales Tax Rates Datasets (`sales-tax` / `vat-rates`)](https://github.com)**  
  Open-source Node.js library and curated JSON dataset providing global sales tax, VAT, and GST rates with B2B reverse-charge validation.

- **[JSON VAT Rates (`jsonvat`)](https://github.com)**  
  Community-maintained open-source repository and JSON feed tracking historical and current standard/reduced VAT rates across EU member states.

- **[InvoicePlane](https://github.com)**  
  Self-hosted open-source invoicing application enabling customizable tax rate tables, item-level taxes, and tax summary reporting for SMBs.

- **[Dolibarr ERP & CRM](https://github.com)**  
  All-in-one open-source ERP featuring pre-configured multi-country VAT/sales tax dictionaries, reverse-charge rules, and automated tax journals.

### Additional Strong Open-Source Options

- **[GnuCash](https://github.com)** for desktop double-entry accounting with configurable sales tax/VAT tables mapped directly to liability accounts.
- **[LedgerSMB](https://github.com)** for PostgreSQL-backed open-source ERP supporting time-bound tax rate histories and multi-jurisdiction sales/purchase taxes.
- **[Crater](https://github.com)** for a clean, self-hosted invoicing app supporting simple and compound tax rate configurations per item or invoice.
- **[Invopop (GOBL - Go Business Language)](https://github.com)** for an open-source structured document and tax schema standardizing global e-invoicing and VAT/GST rules.
- **[OpenPEPPOL / e-Invoicing Tools (`phive` / `mustangproject`)](https://github.com)** for open-source electronic invoice XML/PDF-A3 validation required by European and global tax authorities.

**Frameworks for building custom systems**: Combine **Odoo** or **ERPNext** (fiscal position & multi-tier tax engine), **Invopop GOBL** (standardized tax & e-invoicing schema), **node-sales-tax + jsvat** (global rate lookups & VAT ID validation), and **Lago** or **Kill Bill** (tax-aware subscription & usage invoicing) for a complete open-source Tax Rate Configuration stack.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
