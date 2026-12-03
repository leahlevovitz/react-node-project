# 🛍️ Online Store: React + Node.js (MERN)

> A full-stack e-commerce web app: product catalog, shopping cart, checkout and an admin area, built with **React 19, Redux Toolkit, Node.js / Express 5 and MongoDB**.

## ✨ Features
- 🏠 Home page and product catalog with images
- 🛒 Shopping cart: add, remove and update quantities, then checkout
- 🔐 Register and login with **JWT** authentication and **bcrypt**-hashed passwords
- 🛡️ **Role-based access**: admin-only routes for adding and managing products
- 🎨 Responsive UI with **PrimeReact** (DataView, Dialogs, Toasts)

## 🏗️ Architecture
```
client/  (React 19)                         server/  (Node.js + Express 5)
├── app/store.js        Redux store          ├── server.js          app entry, CORS, static images
├── app/apislice.js     RTK Query base       ├── routes/            auth · home (products) · basket
├── features/auth       login, register      ├── conroler/          controllers (business logic)
├── features/products   catalog, add product ├── middleware/        verifyJWT · admin (roles)
└── features/products/Bascet  cart, payment  ├── models/            User · Product · Basket (Mongoose)
                                             └── config/            DB connection, CORS options
```

**REST API**
| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/authRout/register` | Create a user |
| POST | `/api/authRout/login` | Login and receive a JWT |
| GET | `/api/home` | List products |
| POST | `/api/bascet/addToBascet` | Add to cart 🔒 |
| PUT | `/api/bascet/updateQuentity` | Update quantity 🔒 |
| DELETE | `/api/bascet/:id` | Remove from cart 🔒 |

## 🚀 Run locally
```bash
# server
cd server
npm install
# create .env with: PORT, DATABASE_URI, TOKEN_SECRET
npm start

# client
cd ../client
npm install
npm start
```

## 💡 What I learned
- How authentication works end to end: bcrypt hashing on register, a JWT issued on login, a `verifyJWT` middleware for logged-in routes and a separate `admin` middleware for roles.
- RTK Query handles caching and refetching that I would otherwise write by hand in every component.

---
👩‍💻 Built by **Leah Levovitz** · [GitHub](https://github.com/leahlevovitz)
