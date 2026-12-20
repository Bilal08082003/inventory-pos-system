# Installation and Deployment Preparation

See README for local setup. Client production command is `npm run build`, output `dist`; backend start command is `npm start` from `server`. Set production environment values privately: `NODE_ENV=production`, `PORT`, `MONGODB_URI` with `inventory_pos`, a strong random `JWT_SECRET`, and exact `CLIENT_ORIGIN`. Set client `VITE_API_URL` to the production API `/api` URL. API health check is `/api/health`.

No hosting service or deployment is configured. Verify provider pricing and current free tiers before choosing a host. Keep Atlas credentials outside source control and enable HTTPS.
