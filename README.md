# Food Explorer — Backend

Educational restaurant-menu API associated with the Rocketseat Explorer program. This repository preserves an existing project snapshot; the original package metadata credits Madalena Machado Rocha. Individual contributions have not been independently established.

## Stack and API

Node.js, Express, SQLite, Knex, JWT, bcryptjs, Multer and PM2.

The route registry mounts `/users`, `/sessions`, `/dishes`, `/orders`, `/favorites` and `/carts`.

## Local setup

```sh
cd food-explorer-backend-main/food-explorer-backend-main
npm ci
npm run migrate
npm run dev
```

Review the environment and database configuration before running. Production startup uses `npm start` and PM2.

## Related resources

- [Original project documentation](food-explorer-backend-main/food-explorer-backend-main/README.md)
- [Frontend repository](https://github.com/marikeiske/explorer-frontend)

## Status

Historical educational snapshot. Deployment availability, authorization coverage and dependency security have not been verified. Preserve original credits and licensing terms; do not use real customer data for testing.
