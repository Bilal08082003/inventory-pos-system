# Project 03 Architecture — Inventory and POS

## Scope

Standalone full-stack inventory/POS application for catalog, suppliers, purchase orders, stock movements, checkout, receipts, alerts, and sales/profit reports. Currency is PKR. All seed data is synthetic.

## Components

- React/Vite operator console with dashboard, product register, categories, suppliers, purchase receiving, POS checkout, sales/receipts, and reports.
- Express API with JWT and bcrypt authentication, admin/cashier roles, Zod validation, structured error responses, and API health endpoint.
- Mongoose collections: users, categories, suppliers, products, purchase orders, sales. Product stock updates are guarded atomically against negative inventory.
- Separate Atlas database `inventory_pos` on the existing cluster.

## Work packages

1. Architecture and schema
2. Auth and role permissions
3. Product/category/supplier management
4. Purchase orders and receive-to-stock workflow
5. POS checkout and invoice receipts
6. Stock validation, low-stock alerts, search and filters
7. Dashboard and sales/profit reports
8. Responsive interface, loading/empty/error feedback
9. Synthetic repeatable seed data
10. Atlas persistence and workflow tests
11. Build/audits and documentation
12. GitHub-ready repository and deployment preparation
