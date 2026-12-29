# FloraFusion — Backend API

Backend API for the FloraFusion online nursery: product (plant) catalogue with search, filtering and pagination, categories, orders, and Stripe payment intents. Built with Express, TypeScript, and MongoDB (Mongoose). The frontend lives in the [flora-fusion](https://github.com/aliashraftamim/flora-fusion) repository.

**Deployed API:** https://flora-fusion-backend.vercel.app

## Features

- Product catalogue: list with search term, price and category filters plus pagination; single-product lookup
- Product management: add a product, update a product, soft-delete a product, and restore deleted products
- Categories: list all categories and update a category
- Orders: create an order
- Stripe integration: create a payment intent for checkout
- Request validation with Zod schemas on product payloads
- Consistent JSON responses (`success`, `statusCode`, `message`, `data`) and a JSON 404 handler
- CORS configured for the local dev frontend and the deployed nursery site

## Tech Stack

- Node.js + Express 4 + TypeScript
- MongoDB with Mongoose 8
- Stripe (server SDK) for payment intents
- Zod for validation
- CORS, dotenv
- Deployed on Vercel (`vercel.json`)

## API Overview

Base path: `/api/v1`

| Method | Endpoint | Description |
| --- | --- | --- |
| GET | `/api/v1/products` | List products (search / price / category filters, pagination) |
| GET | `/api/v1/products/:treeId` | Single product |
| POST | `/api/v1/products/add-product` | Create a product |
| PATCH | `/api/v1/products/:treeId` | Update a product |
| DELETE | `/api/v1/products/:treeId` | Delete a product |
| PUT | `/api/v1/products` | Restore deleted products |
| GET | `/api/v1/categories` | List categories |
| PUT | `/api/v1/categories/:id` | Update a category |
| POST | `/api/v1/order` | Create an order |
| POST | `/api/v1/order/create-payment-intent` | Create a Stripe payment intent |

## Getting Started

```bash
git clone https://github.com/aliashraftamim/flora-fusion-backend.git
cd flora-fusion-backend
npm install
```

Create a `.env` file in the project root (see `.env.example`):

```bash
NODE_ENV=development
PORT=5000
DATABASE_URL=mongodb+srv://<username>:<password>@<cluster>/<database>
PAYMENT_SICRET_KEY=sk_test_your_stripe_secret_key
```

> Note: the Stripe secret variable is spelled `PAYMENT_SICRET_KEY` in `src/app/config/index.ts` — keep that exact spelling in your `.env`.

Run in development:

```bash
npm run dev
```

Production: `npm run build` then `npm run prod`.

## Project Structure

```text
src/
├── app.ts                  # Express app, CORS, Stripe client, 404 handler
├── server.ts               # DB connection + HTTP server bootstrap
└── app/
    ├── config/             # Environment configuration
    ├── routes/index.ts     # Mounts module routes under /api/v1
    └── modules/
        ├── Products/       # Product CRUD, search/filter/pagination
        ├── category/       # Category list/update
        └── orders/         # Order creation, Stripe payment intent
```

Each module follows the same pattern: `*.routes.ts`, `*.controller.ts`, `*.service.ts`, `*.model.ts`, and `*.interface.ts`.

## Related Repository

- Frontend: [flora-fusion](https://github.com/aliashraftamim/flora-fusion) — React + TypeScript + Redux Toolkit storefront.
