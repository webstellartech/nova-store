# NOVA STORE – E-Commerce Application

## Project Overview
NOVA STORE is a full-stack e-commerce application built using React, TypeScript, Bootstrap 5, Node.js, Express.js, and MySQL.

## Technologies Used
- HTML5, CSS3, Bootstrap 5
- React and TypeScript
- Node.js and Express.js
- MySQL
- Axios
- JWT Authentication

## Project Structure
```text
Nova Store/
├── backend/
├── frontend/
│   └── web-tech/
├── database/
│   └── novastore.sql
└── README.md
```

## Features
- Product listing
- Product search and filtering
- Product sorting
- Shopping cart
- Customer registration and login
- JWT authentication
- Checkout and order placement
- Order history
- MySQL database integration
- Responsive user interface

## Database Setup
1. Open MySQL Workbench.
2. Import `database/novastore.sql`.
3. Execute the SQL script to create the database and tables.

## Backend Setup
Open a terminal:

```bash
cd backend
npm install
```

Create a `.env` file inside the backend folder:

```env
PORT=5000
FRONTEND_URL=http://localhost:5173

DB_HOST=localhost
DB_PORT=3306
DB_USER=root
DB_PASSWORD=YOUR_MYSQL_PASSWORD
DB_NAME=novastore

JWT_SECRET=YOUR_SECRET_KEY
```

Start the backend:

```bash
npm run dev
```

Build the backend:

```bash
npm run build
```

## Frontend Setup
Open another terminal:

```bash
cd frontend/web-tech
npm install
npm run dev
```

Open the local URL displayed by Vite in your browser.

## API Routes

### Products
- GET `/api/products`

### Authentication
- POST `/api/auth/register`
- POST `/api/auth/login`
- GET `/api/auth/me`

### Orders
- POST `/api/orders`
- GET `/api/orders/my-orders`

## Notes
- Configure your own MySQL password and JWT secret in the backend `.env` file.
- Do not upload `.env` or expose database credentials.
- The database backup is provided in the `database` folder.
