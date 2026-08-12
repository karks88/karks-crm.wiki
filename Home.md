# Karks CRM

Karks CRM is an internal customer relationship and invoicing tool for managing multiple companies from a single WordPress install. It tracks customers (including "Jobs" nested under a parent customer), billable services, invoices with line items and payments, and generates PDF invoices — from wp-admin, or from a dedicated front-end interface at `/crm/` for users who don't need full wp-admin access.

## Pages in this wiki
- **Website:** [karks-crm.com](https://karks-crm.com)
- **[Getting Started](Getting-Started)** — installation and the first-time setup walkthrough (company ? services ? customers ? invoices).
- **[User Guide](User-Guide)** — full reference for every feature: Companies, Customers & Jobs, Services, Invoices, Payments, CSV Import, Reports, Company Export/Import, Appearance, and the front-end interface/roles.
- **[CSS Reference](CSS-Reference)** — every CSS class the plugin defines, front-end and wp-admin, with what each one does.
- **[Hooks and Filters](Hooks-and-Filters)** — extensibility points (currently none — see that page for why, and what to do if you need one).

## Quick facts

- **Data model:** Company ? Customers (optionally with nested "Jobs") and Services, both feeding Invoices ? Line Items and Payments. Everything is scoped to a company; nothing is shared across companies.
- **Capability:** `kcrm_manage`, granted to Administrators automatically and to a dedicated `kcrm_manager` role (see [User Guide § Front-End Interface & Roles](User-Guide#front-end-interface--roles)).
- **PDF generation:** via [Dompdf](https://github.com/dompdf/dompdf), bundled in `vendor/` — no separate install step required.
- **Front-end URL:** `/crm/`, created automatically on activation (a normal published Page containing the `[karks_crm]` shortcode).

## Video Tour

[![Watch the video](https://img.youtube.com/vi/xm-FFd7DIQc/maxresdefault.jpg)](https://www.youtube.com/watch?v=xm-FFd7DIQc)

## Screen Images

Here's a quick tour of the front and back ends.

<img width="900" height="600" alt="Karks CRM Welcome Screen and Front-End Dashboard" src="https://github.com/user-attachments/assets/e9e12b5e-3941-4e46-a0a4-26eb77c93e62" />

<img width="900" height="600" alt="A front-end company profile." src="https://github.com/user-attachments/assets/66c3f1e9-3ae2-430c-8d40-c4a53c7f4f03"  />

<img width="900" height="600" alt="Editing a service on the front-end." src="https://github.com/user-attachments/assets/8ed9640c-1505-4b8c-b30b-050ceee287a9" />

<img width="900" height="600" alt="Editing an invoice on the front-end." src="https://github.com/user-attachments/assets/d6dadfcd-7689-453e-a6ef-4bdaa4c1c0d9" />

<img width="900" height="600" alt="Invoice actions, including payment recording, downloading a PDF invoice, and email." src="https://github.com/user-attachments/assets/b3d6bb50-e26f-49c6-aec2-6dd2b651095d" />

<img width="900" height="600" alt="A front-end revenue report." src="https://github.com/user-attachments/assets/5d195f6b-9f24-4b13-9ce0-578542110260" />

<img width="900" height="600" alt="A company profile in the WordPress admin." src="https://github.com/user-attachments/assets/e5ddf264-5810-4de9-92d5-04ff9c52bbb2" />

<img width="900" height="600" alt="A list of invoices and data in the WordPress admin." src="https://github.com/user-attachments/assets/5c31325a-4a57-440f-bf8e-2ec823f4bda7" />
