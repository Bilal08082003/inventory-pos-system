# API Documentation

Base URL `http://localhost:5002/api`. JSON bodies. Except health/login, routes require `Authorization: Bearer <token>`. Roles: `admin`, `cashier`.

| Method | Endpoint | Access | Purpose |
|---|---|---|---|
| GET | `/health` | Public | API and database connection/name |
| POST | `/auth/login` | Public | Login and receive 8-hour JWT |
| GET | `/me` | Authenticated | Current account |
| GET/POST | `/categories` | Admin/cashier read; admin write | Category list/create |
| GET/POST | `/suppliers` | Admin/cashier read; admin write | Supplier list/create |
| GET/POST | `/products` | Admin/cashier read; admin write | Search/paginate or create |
| PATCH/DELETE | `/products/:id` | Admin | Edit or deactivate product |
| GET/POST | `/purchases` | Admin/cashier | List or create draft order |
| PATCH | `/purchases/:id/receive` | Admin/cashier | Receive a draft order once |
| GET/POST | `/sales` | Admin/cashier | Filter sales or complete checkout |
| GET | `/dashboard` | Admin/cashier | Inventory, low-stock and monthly sales counters |
| GET | `/reports/sales?from=ISO&to=ISO` | Admin | Daily revenue, gross profit and sale count |

Product body: `{sku,name,category?,supplier?,description?,costPrice,salePrice,stock,lowStockThreshold}`. Purchase body: `{supplier,items:[{product,quantity,unitCost}]}`. Sale body: `{items:[{product,quantity,unitCost}],discount?,paymentMethod}`. Sale line `unitCost` is accepted for common payload shape but actual price and cost are taken from the stored product. Duplicate product lines are rejected. Errors: 400 invalid input, 401 missing/invalid token, 403 role restriction, 404 missing resource, 409 duplicate SKU or insufficient stock.

The sale `paymentMethod` records the method selected at checkout. It is not a gateway authorization or settlement confirmation.
