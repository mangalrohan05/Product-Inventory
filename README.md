# Product Inventory Management App 📦

> Full-stack inventory management system — MERN stack with Sequelize ORM, JWT auth, and role-based access. Built during Full Stack Web Development Internship at Xebia.

[![React](https://img.shields.io/badge/React-Frontend-blue?logo=react)](https://react.dev)
[![Node.js](https://img.shields.io/badge/Node.js-Backend-green?logo=node.js)](https://nodejs.org)
[![MongoDB](https://img.shields.io/badge/MongoDB-Database-green?logo=mongodb)](https://mongodb.com)

## Features

- **CRUD Operations** — create, read, update, delete products, orders, and users
- **JWT Authentication** — secure login with token-based auth and protected routes
- **Role-based Access** — admin and standard user roles with different permissions
- **Order Management** — track order status, quantities, and history
- **Sequelize ORM** — structured data models with relations (Users <-> Products <-> Orders)

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React, React Router, Tailwind CSS |
| Backend | Node.js, Express.js |
| ORM | Sequelize |
| Database | MongoDB |
| Auth | JWT (jsonwebtoken, bcrypt) |

## Setup

```bash
git clone https://github.com/mangalrohan05/Product-Inventory
cd Product-Inventory

# Backend
cd beckend && npm install
# Create .env with DB_URI and JWT_SECRET
npm start

# Frontend (new terminal)
cd ../frontend && npm install && npm run dev
```