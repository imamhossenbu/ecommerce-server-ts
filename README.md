# E-commerce API (TypeScript)

TypeScript e-commerce API: auth, categories, orders, image uploads and SSLCommerz payments. Express and MongoDB.

**Live:** https://ecommerce-server-ts.vercel.app

## Features

- Authentication with JWT and bcrypt
- Products, categories, reviews, orders and users
- Image uploads to Cloudinary
- Online payment through SSLCommerz
- Modular structure: each feature has its own routes, controller, service and model

## Tech stack

TypeScript, Express, MongoDB (Mongoose), Cloudinary, SSLCommerz

## Run locally

```bash
git clone https://github.com/imamhossenbu/ecommerce-server-ts.git
cd ecommerce-server-ts
npm install
```

Create a `.env` file with your own values:

```env
PORT=
MONGO_URI=
JWT_SECRET=
FRONTEND_URL=
BACKEND_URL=
CLOUDINARY_CLOUD_NAME=
CLOUDINARY_API_KEY=
CLOUDINARY_API_SECRET=
EMAIL_USER=
EMAIL_PASS=
STORE_ID=
STORE_PASSWORD=
```

Then start it:

```bash
npm run dev
```

## API routes

Everything is under `/api/v1`: `auth`, `products`, `categories`, `orders`, `reviews`, `uploads`, `users` and `admin`.

## Related repositories

- [ecommerce-with-ts](https://github.com/imamhossenbu/ecommerce-with-ts): TypeScript edition of the Seoul Mirage skincare store, with a storefront and admin panel. Built with Next.js.
