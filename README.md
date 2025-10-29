# Credit Jambo Admin Application

A React frontend and Node.js backend for administrators to manage customer accounts and monitor activities.

## Features

- Admin authentication
- Verify customer device IDs
- View all customers, balances, and transactions
- Dashboard with analytics and statistics
- Manage user accounts

## Project Structure

```
admin-app/
├── frontend/          # React application
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── services/
│   │   ├── store/
│   │   └── utils/
│   ├── public/
│   └── package.json
├── backend/           # Express API
│   ├── src/
│   │   ├── controllers/
│   │   ├── services/
│   │   ├── models/
│   │   ├── dtos/
│   │   ├── middlewares/
│   │   └── utils/
│   ├── tests/
│   └── package.json
├── .env.example       # Environment variables template
└── README.md
```

## Setup Instructions

### Prerequisites

- Node.js (v16 or higher)
- MongoDB
- npm or yarn

### Backend Setup

1. Navigate to the backend directory:
   ```bash
   cd admin-app/backend
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Create a `.env` file based on `.env.example`:
   ```bash
   cp ../.env.example .env
   ```

4. Update the `.env` file with your configuration.

5. Start the development server:
   ```bash
   npm run dev
   ```

### Frontend Setup

1. Navigate to the frontend directory:
   ```bash
   cd admin-app/frontend
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Start the development server:
   ```bash
   npm start
   ```

## API Endpoints

- `POST /api/admin/login` - Admin login
- `GET /api/admin/customers` - Get all customers
- `PUT /api/admin/customers/:id/verify` - Verify customer device
- `GET /api/admin/transactions` - Get all transactions
- `GET /api/admin/stats` - Get dashboard statistics

## Technologies Used

- **Frontend:** React, Axios, React Router
- **Backend:** Node.js, Express, MongoDB, JWT, bcrypt
- **Security:** Helmet, Rate Limiting, Input Validation

## License

ISC