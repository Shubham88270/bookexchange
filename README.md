# BookSwap

A full-stack platform for students to buy and sell second-hand books.

## Tech Stack

- Frontend: React.js + Tailwind CSS
- Backend: Node.js + Express.js
- Database: MongoDB
- Auth: JWT

## Features

- User registration & login (JWT)
- List, edit, delete book listings with image upload
- Browse & search books (filter by category, condition, price, location)
- Pagination on browse page
- Contact seller (phone or message)
- Order management (buyer & seller views)
- Reviews & ratings
- Wishlist
- User profile management
- Admin panel (manage users & listings)
- Security: helmet, rate limiting, bcrypt password hashing

## Setup

### Prerequisites

- Node.js >= 16
- MongoDB (local or Atlas)

### 1. Clone & install

```bash
# Install server dependencies
cd server
npm install

# Install client dependencies
cd ../client
npm install
```

### 2. Configure environment

Copy `server/.env.example` to `server/.env` and fill in:

```env
PORT=5000
MONGO_URI=mongodb://localhost:27017/bookswap
JWT_SECRET=your_super_secret_jwt_key_here
```

### 3. Run

Open two terminals:

```bash
# Terminal 1 — Backend
cd server
npm run dev

# Terminal 2 — Frontend
cd client
npm start
```

App runs at `http://localhost:3000`, API at `http://localhost:5000`.

### 4. Create admin user

Register normally, then update the user role in MongoDB:

```js
db.users.updateOne({ email: "your@email.com" }, { $set: { role: "admin" } })
```

## Project Structure

```
bookswap/
├── client/                  # React frontend
│   └── src/
│       ├── components/      # Navbar, BookCard, Footer, etc.
│       ├── context/         # AuthContext (JWT state)
│       ├── pages/           # Home, Browse, BookDetails, Dashboard, etc.
│       └── utils/api.js     # Axios API calls
└── server/                  # Express backend
    ├── middleware/          # auth.js (JWT), upload.js (multer)
    ├── models/              # User, Book, Order schemas
    ├── routes/              # auth, books, orders, users
    └── uploads/             # Uploaded book images
```
"# bookexchange" 
