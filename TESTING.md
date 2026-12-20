# Testing

Run `npm.cmd test` in `server` for API health, authentication, and protected-route tests. Run `npm.cmd run test:db` with configured Atlas credentials for seeded admin/cashier login, report permissions, product/supplier/category creation, purchase receiving, successful checkout, stock decrement, oversell rejection, and cleanup of synthetic records. Run `npm.cmd run build` in `client`.

Keep the demo DB disposable. The integration test creates unique test records and deletes only those records; it does not drop collections. Record exact outputs in `TESTING_RESULTS.md`.
