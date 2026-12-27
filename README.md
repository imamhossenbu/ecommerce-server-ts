<div align="center">

<img src="docs/images/cover.webp" width="100%" alt="E-commerce API (TypeScript) cover with a sample of its code">

# E-commerce API (TypeScript)

**Auth, categories, orders, image uploads and payments for an online store**

<img src="https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white" alt="Express">
<img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript">
<img src="https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white" alt="MongoDB">
<img src="https://img.shields.io/badge/Cloudinary-3448C5?style=flat-square&logo=cloudinary&logoColor=white" alt="Cloudinary">

<a href="https://ecommerce-server-ts.vercel.app"><b>Live API</b></a> &nbsp;·&nbsp; <a href="https://github.com/imamhossenbu/ecommerce-with-ts"><b>ecommerce-with-ts</b></a>

</div>

---

## The app it powers

Screens from the Seoul Mirage (TypeScript) store, which uses this API.

<table>
<tr>
<td width="50%"><img src="docs/images/screen-1.webp" alt="Home page"><br><sub>Home page</sub></td>
<td width="50%"><img src="docs/images/screen-2.webp" alt="Bestsellers and categories"><br><sub>Bestsellers and categories</sub></td>
</tr>
</table>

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
