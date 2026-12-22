# Restaurant Billing System

A desktop **Restaurant Billing & Point-of-Sale (POS) System** built with **C#**, **.NET Framework 4.0**, **Windows Forms**, **Krypton UI Toolkit**, **Crystal Reports**, and **MS SQL Server**.

## System Overview

Designed for dine-in restaurant front-desk and cashier operations, providing menu management, table and waiter assignment, itemized billing with tax/discount calculation, invoice printing, end-of-day closing, sales reporting, and database backup support.

## Functional Specifications

- **Menu Management:** Add, edit, and organize menu categories and menu items with pricing.
- **Waiter & Table Management:** Maintain waiter roster and static restaurant table list for order assignment.
- **POS Billing & Invoicing:** Create orders, apply configurable **Service Charge**, **VAT**, and **Discounts**, and generate printable invoices via Crystal Reports.
- **Day Closing System:** End-of-day summary and closing workflow for daily sales reconciliation.
- **Database Backup:** Built-in SQL Server backup utility targeting a configurable backup directory.
- **Reporting (Crystal Reports):**
  - Item-wise Sales Report within a selected date range.
  - Sales Details Report within a selected date range.

## Technical Stack

| Layer | Technology |
|---|---|
| Language & Runtime | C#, .NET Framework 4.0 |
| Desktop UI | Windows Forms, ComponentFactory Krypton Toolkit |
| Reporting Engine | SAP Crystal Reports |
| Database | Microsoft SQL Server (2008+) |

## Repository Structure

```text
├── Database/                 # SQL Server database scripts / backup artifacts
├── Reports/                  # Crystal Reports (.rpt) templates
├── RestaurantManagement/     # Visual Studio solution, source code, and Library DLLs
│   ├── Library/              # Krypton & Crystal Reports assemblies
│   ├── RestaurantManagement/ # WinForms desktop application
│   └── RestaurantManagementService/ # Service & data access layer
└── README.md
```

## Setup & Configuration

1. **Restore / Initialize Database:** Configure the `Restaurant_DB` database in Microsoft SQL Server using the files under `./Database/`.
2. **Update Configuration:** Open `RestaurantManagement/RestaurantManagement/app.config` and adjust:
   - `ConnectionString`: point `Data Source` to your local SQL Server instance (or switch to SQL Authentication with your own credentials).
   - `BackupPath`: directory for database backups (default `C:\Backups`).
   - `ReportFolderPath`: path to the `Reports/` folder (default `.\Reports`).
3. **Build & Run:** Open the solution in Visual Studio (with .NET Framework 4.0 targeting pack and Crystal Reports runtime installed), build in `Debug` or `Release`, and run `RestaurantManagement`.

## License

Copyright (c) 2026 Arinde Maurice. All Rights Reserved. Maintained as an authorized personal copy with multi-license options (Proprietary / MIT / Apache-2.0) — see [LICENSE](./LICENSE) for details.
