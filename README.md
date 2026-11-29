# MyJewelry - Fullstack E-Commerce Application

A full-stack web application for managing and ordering products, built with React, Node.js, Express, and MySQL.

---

## 🛠️ Tech Stack

- **Frontend:** React (Vite), JavaScript (ES6+), HTML5, CSS3
- **Backend:** Node.js, Express.js, RESTful API architecture
- **Database:** MySQL
- **Tools & Version Control:** Git, GitHub

---

## ✨ Key Features & Architecture

- **Full-Stack Integration:** Complete end-to-end functionality connecting a dynamic client UI to a custom REST API and relational database.
- **Backend Architecture:** Modular project structure with dedicated controllers, routes, database modules, and input validation.
- **Database Schema:** Structured MySQL relational database handling users, product categories, inventory, orders, and order items.
- **Order Processing & Inventory:** End-to-end flow for browsing products, managing orders, and inventory validation.

---

## 📁 Repository Structure

```text
├── Jewelry - node/           # Backend (Node.js & Express)
│   ├── controller/           # Request handlers and business logic
│   ├── db/                   # Database connection configuration
│   ├── router/               # API endpoints setup
│   ├── utils/                # Helper utilities and validators
│   ├── app.js                # Server entry point
│   └── ValidationHelper.js   # Input validation rules
│
├── Jewelry - react/          # Frontend (React + Vite)
│   ├── src/                  # React components, pages, and assets
│   └── vite.config.js        # Vite bundler configuration
│
└── mysql/                    # Database SQL scripts & schemas
    ├── jewelry_category.sql
    ├── jewelry_orders.sql
    ├── jewelry_prodfororder.sql
    ├── jewelry_products.sql
    └── jewelry_users.sql
```

---

## 🚀 How to Run Locally

### Prerequisites
- [Node.js](https://nodejs.org) (LTS)
- [MySQL](https://dev.mysql.com/downloads/installer/) + MySQL Workbench

### 1. Database
1. Open MySQL Workbench and create the database:
   ```sql
   CREATE DATABASE IF NOT EXISTS jewelry;
   ```
2. Select the `jewelry` schema (double-click it) and run the SQL files from the `mysql/` folder in this order:
   `jewelry_users.sql` → `jewelry_category.sql` → `jewelry_products.sql` → `jewelry_orders.sql` → `jewelry_prodfororder.sql`

### 2. Backend
```bash
cd "Jewelry - node"
npm install
```
Create a `.env` file inside `Jewelry - node/`:
```
PORT=5000
SECRET_KEY=any_long_random_string
DB_PASSWORD=your_mysql_root_password
```
Then start the server:
```bash
node app.js
```
The server should print `app is running on port 5000`.

### 3. Frontend
In a second terminal:
```bash
cd "Jewelry - react"
npm install
npm run dev
```
Open the local URL printed by Vite (usually `http://localhost:5173`).

> **Note:** The frontend expects the server at `http://localhost:5000`, so keep `PORT=5000`.