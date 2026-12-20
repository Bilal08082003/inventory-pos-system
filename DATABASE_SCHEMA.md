# Database Schema

Database: `inventory_pos`. All models use timestamps.

- `posusers`: name, unique lowercase email, hidden bcrypt hash, role (`admin|cashier`), active.
- `categories`: unique name, description, active.
- `suppliers`: name, email, phone, address, active.
- `products`: unique SKU, name, optional category/supplier references, description, cost/sale prices, on-hand stock, low-stock threshold, active. Text search index on SKU/name and stock/threshold index.
- `purchaseorders`: unique order number, supplier reference, immutable line snapshots (product/SKU/name/qty/unit cost/line total), subtotal, state, received time, creator.
- `sales`: unique invoice number, line snapshots, subtotal, discount, total, cost total, payment-method value, state, cashier.

Stock decrement uses a conditional update requiring `stock >= quantity`. Purchase receipt atomically claims the draft order before stock changes. A compensation path reverses updates if a later line fails; see documented transaction limitation.
