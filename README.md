# Northline Inventory & POS

A full-stack store operations app for catalog maintenance, suppliers, purchase orders, low-stock alerts, point-of-sale checkout, invoice records, and sales/profit summaries. Currency is PKR. Demo data is synthetic.

## Technology

React, Vite, Express, Mongoose, MongoDB Atlas, JWT, bcryptjs, Zod.

## Local setup

1. Use Node.js 20 or newer.
2. In `server`, copy `.env.example` to `.env` and privately configure the existing Atlas URI with database path `inventory_pos`, a random JWT secret, and a demo password.
3. Run `npm.cmd install`, `npm.cmd run seed`, then `npm.cmd start` from `server`.
4. In `client`, copy `.env.example` to `.env`, run `npm.cmd install`, then `npm.cmd run dev`.
5. Open `http://localhost:5175`; the API listens on 5002.

Accounts: `admin@stockroom.demo` and `cashier@stockroom.demo`; both receive the random password in ignored `server/.env`. The seed only creates accounts once and does not replace existing passwords. Keep the password local.

## Main workflows

Admins manage product/category/supplier records and receive purchase orders. Admins and cashiers can create draft purchase orders and complete sales. Receiving an order increases stock and updates the product's last received unit cost; receiving is guarded by an atomic draft-to-received transition. POS sales conditionally decrement stock per item and roll back prior deductions if a later line fails. The API rejects insufficient stock. Sale records include invoice number, line snapshots, payment method, total, and cost for reporting.

## Demo seed

Repeatable upserts create 2 staff, 3 categories, 2 synthetic suppliers, 8 products, and a synthetic example sale. Product records include deliberately low-stock items. Seed never drops collections.

## Security and payment handling

Passwords are bcrypt hashes. JWTs expire after 8 hours. API routes enforce admin/cashier roles, Zod validation, safe errors, Helmet, explicit CORS, a JSON body limit, and login rate limiting. Cash/card/bank-transfer values in sales are checkout records; no payment processor is integrated and settlement is not verified.

## Checks

Run `npm.cmd test`, `npm.cmd run test:db` in `server`, and `npm.cmd run build` in `client`. See [TESTING_RESULTS.md](TESTING_RESULTS.md). See [API_DOCUMENTATION.md](API_DOCUMENTATION.md) for endpoints.

## Known limits

The Mongoose flow uses conditional per-item stock changes and compensating rollback, not a multi-document transaction. A process interruption between lines could leave a partial sale; production deployment should use a supported Atlas transaction or durable stock-movement/outbox design. Reports use a daily aggregation and do not implement report export. No deployment has been performed.
