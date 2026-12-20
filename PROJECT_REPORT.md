# Project 03 — Delivery Notes

## Inventory and POS

- React/Vite UI and Express/Mongoose API implement catalog, stock thresholds, suppliers, purchase orders, checkout, invoice records, sales/profit reports, and role-aware login.
- Atlas database `inventory_pos` is connected and seeded with synthetic data: two users, three categories, two suppliers, eight products, and an example sale.
- Purchase receiving uses an atomic draft-to-received transition; checkout rejects insufficient stock and tests verify inventory remains correct.
- Verification results: five tests pass including Atlas workflows; standalone Atlas integration test passes; frontend build passes; server/client dependency audits report zero vulnerabilities.
- Public repository publication is pending.
- Limits: no payment gateway or deployment. Multi-line stock updates use compensation rather than a multi-document transaction. Browser visual and console review was unavailable.

## Next

Publish the GitHub repository, verify it contains no environment file, and save exact test results in the master tracker.
