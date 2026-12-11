Team name: FullStackDeveloper

Team members: Neelesh Maharjan

# Introduction

Mid-size dealerships often run sales, purchasing, banking and receivables through separate spreadsheets and paper files, leading to unreliable vehicle costing, missed collections, and inaccurate customer balances.

This project proposes a centralized dealership accounting system to solve these problems by bringing master data, inventory, sales, banking and accounts receivable into one integrated platform with a single source of truth.

Key capabilities include: creating and managing sales invoices with automatic total calculations; recording partial, full, or credit sales; recording customer receipts and tracking customer balances; logging vehicle and parts inventory; automatically marking units as Sold once invoiced; and providing a receivables aging view.

By unifying these workflows, the system will reduce duplicate inventory sales, eliminate manual balance calculations, improve collections, and give staff consistent financial records.

# Anticipated Technologies

Front end: The user interface will be built with React and Vite. React lets me reuse components like invoice forms and vehicle detail views, and Vite keeps development fast. Fluent UI will provide accessible, ready-made controls. React Router will handle navigation. Redux will manage shared global application state, and Redux Saga will handle asynchronous tasks and side effects such as API requests. Axios will handle communication with the server.

Back end: The server will be a .NET 8 REST API that provides master data, vehicle and parts inventory, sales invoices, banking, and accounts receivable. It will implement a layered (Onion) architecture that separates domain models and service contracts from infrastructure concerns (persistence and presentation). Its primary responsibilities will be storing and querying accounting records in PostgreSQL, offering application services for business use cases (invoicing, receipts, transfers, and receivables), and exposing those services through a presentation layer (API).

Database: Data will be stored in PostgreSQL. For database access, I will use Dapper, which works best for hand-tuned SQL.

# Method/Approach

AutoPlex Motors Accounting System will be delivered incrementally through the first five phases, with each story built, tested, and merged independently. Every later story will depend only on earlier stories and posted accounting records will be reversed or cancelled rather than deleted.

1. Build master data: Add customer, employee, and vendor management. Capture the required names and contact details, validation rules, active/inactive status, and read-only customer and vendor totals that will be updated in later phases.

2. Build inventory: Add vehicle and parts inventory management. Vehicles will record their vendor, VIN, purchase cost, additional costs, intended selling price, calculated total cost, warehouse, and Available/Sold status. Parts will track pricing, quantity, reorder level, inventory value, and low-stock status.

3. Build the banking foundation: Create banks and bank accounts, an atomic internal transaction ledger, and simulated statement lines. All transactions will reference an active account and update book balances through one posting service. The implementation will also support transfers between accounts and maintain separate incoming and outgoing statement lines.

4. Build sales invoicing: Create and browse draft sales invoices, validate them, and post them atomically. Posting will mark the vehicle Sold, prevent duplicate sale of the same vehicle, and keep invoice amounts, paid amounts, and balances consistent. Cancelled invoices will remain visible and restore an eligible vehicle to Available.

5. Build accounts receivable: Record payment conditions for posted sales invoices and create a Bank Receipt for full or partial payments. Create an AR Invoice only when a balance remains. Support later customer payments, receipts that are not linked to AR, the AR aging view, and customer balance and purchase totals.

Each phase will use atomic posting, decimal arithmetic, validation before saving, creation date and user references, and auditable status information. A posted receipt or payment will update its bank account and create exactly one Transaction and one statement line. Full, partial, credit, and unlinked receipts will be tested to ensure invoice, AR, customer, bank, and statement balances remain synchronized.

# Estimated Timeline

The project scope through Phase 5 has three major milestones. First, I will build master data and inventory (Stories 1–6), which should take about two to three weeks (by 10/21/2026). Second, I will build banking and sales invoicing (Stories 7–13), which should take two to three weeks (by 11/11/2026). Third, I will build accounts receivable and validate the completed workflow (Stories 14–18), which should take another two weeks (by 11/25/2026).

# Anticipated Problems

1. Keeping receivables and bank balances synchronized: A full, partial, or credit sale must update the invoice, AR record, customer, bank receipt, transaction, statement line, and account balance together. A failure could create inconsistent balances or duplicate money movements.
