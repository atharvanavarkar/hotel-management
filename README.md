# Luxe Escape — Hotel Management & Booking System

A full‑stack hotel management and booking web app built with Next.js (App Router), React, MongoDB (Mongoose), NextAuth (Google OAuth + Credentials), Tailwind CSS, and Razorpay for payments.

## Features
- **Authentication**: Email/password and Google OAuth via NextAuth
- **Role-based access**: Standard users and admin users
- **Rooms catalog**: Filter by availability and type; client displays 24 sample rooms
- **Booking flow**: Date-range selection, price calculation, and Razorpay checkout
- **Payment verification**: Secure HMAC verification on the server, then persist booking + transaction
- **User dashboard**: View upcoming bookings and payment history
- **Admin dashboard**: View users, inspect bookings, edit or delete bookings, delete users
- **MongoDB models**: `User`, `Room` (optional, see notes)

## Tech Stack
- **Frontend**: Next.js 15 (App Router), React 19, Tailwind CSS 4
- **Auth**: NextAuth (Google + credentials)
- **Database**: MongoDB with Mongoose
- **Payments**: Razorpay (order creation + signature validation)
- **Tooling**: ESLint (via `next lint`)

## Project Structure
```
├─ lib/
│  └─ mongodb.js                # MongoDB connection helper
├─ models/
│  ├─ Room.js                   # Room model (optional)
│  └─ User.js                   # User model (bookings, transactions, roles)
├─ src/
│  ├─ app/
│  │  ├─ api/                   # App Router API routes
│  │  │  ├─ auth/
│  │  │  │  ├─ signup/route.js
│  │  │  │  └─ [...nextauth]/route.js
│  │  │  ├─ create-order/route.js
│  │  │  ├─ payment-verify/route.js
│  │  │  ├─ book-room/route.js
│  │  │  ├─ book-transaction/route.js
│  │  │  ├─ user-transactions/route.js
│  │  │  └─ admin/
│  │  │     ├─ route.js               # list users
│  │  │     ├─ edit-booking/route.js
│  │  │     ├─ delete-booking/route.js
│  │  │     └─ delete-user/route.js
│  │  ├─ (pages)
│  │  │  ├─ page.js                   # Home
│  │  │  ├─ rooms/page.js             # Rooms grid + availability
│  │  │  ├─ transaction/page.js       # Booking + Razorpay checkout
│  │  │  ├─ dashboard/page.js         # User bookings + transactions
│  │  │  ├─ admin/page.js             # Admin dashboard
│  │  │  ├─ login/page.js             # Credentials login
│  │  │  └─ signup/page.js            # Email signup
│  │  ├─ layout.js
│  │  └─ globals.css
│  └─ components/
│     ├─ Navbar.js
│     ├─ Footer.js
│     ├─ ProtectedPage.js
│     └─ ClientSessionProvider.js
├─ package.json
└─ next.config.mjs
```

## Requirements
- Node.js 18.18+ (recommended Node 20+)
- MongoDB database (Atlas or local)
- Razorpay keys
- Google OAuth client (for Google login)

## Environment Variables
Create a `.env.local` in the project root with:
```bash
# Database
MONGODB_URI=mongodb+srv://<user>:<pass>@<cluster>/<db>?retryWrites=true&w=majority

# NextAuth
NEXTAUTH_SECRET=your-long-random-secret
# Recommended in production deployments
# NEXTAUTH_URL=https://your-domain.com

# Google OAuth (NextAuth Google provider)
GOOGLE_CLIENT_ID=...
GOOGLE_CLIENT_SECRET=...

# Razorpay
NEXT_PUBLIC_RAZORPAY_KEY_ID=rzp_test_xxxxxxxxxxxx
RAZORPAY_KEY_SECRET=xxxxxxxxxxxxxxxxxxxx
```

## Install & Run
```bash
# Install deps
npm install

# Start dev server
npm run dev
# open http://localhost:3000

# Lint
npm run lint

# Build & run production
npm run build
npm start
```

## Usage Flow
1. Sign up or log in (email/password or Google)
2. Visit the **Rooms** page, pick a room -> you’ll be taken to the **Transaction** page
3. Choose date range; the app computes the price
4. Proceed to pay via Razorpay; after success, the server verifies HMAC and stores:
   - A booking in `user.bookedRooms`
   - A transaction record in `user.transactions`
5. View your bookings and payment history in **Dashboard**
6. If you are an admin, open **Admin** to manage users and bookings

## Authentication
- Implemented via **NextAuth** with **Google** and **Credentials** providers
- Credentials flow compares hashed password with bcrypt
- Sessions include `user.isAdmin` (boolean)

## Payments (Razorpay)
- Client fetches an order from `/api/create-order`
- After checkout, client posts payment details to `/api/payment-verify`
- Server validates `razorpay_signature` and then persists booking + transaction

## API Reference (App Router)
- `POST /api/auth/signup`
  - Body: `{ name, email, password }`
  - Creates user (password hashed with bcrypt)

- `POST /api/create-order`
  - Body: `{ amount }` (in INR)
  - Returns Razorpay order

- `POST /api/payment-verify`
  - Body: `{ razorpay_order_id, razorpay_payment_id, razorpay_signature, roomNumber, fromDate, toDate, amount }`
  - Verifies HMAC, then saves booking + transaction to the authenticated user

- `GET /api/book-room`
  - Returns all currently booked rooms (future-dated) across users; used to mark rooms unavailable on the Rooms page

- `GET /api/book-transaction`
  - Returns the authenticated user’s `bookedRooms`
- `POST /api/book-transaction`
  - Body: `{ roomNumber, fromDate, toDate, amount }`
  - Validates overlap across all users; creates a simulated transaction and stores booking + transaction

- `GET /api/user-transactions`
  - Returns the authenticated user’s `transactions`

- `GET /api/admin` (admin only)
  - Returns a list of users with limited fields
- `POST /api/admin/delete-user` (admin only)
  - Body: `{ email }`
  - Deletes the user and attempts to free associated rooms in `Room` collection (if present)
- `POST /api/admin/delete-booking` (admin only)
  - Body: `{ email, roomNumber, fromDate, toDate }`
  - Removes a booking from a user
- `POST /api/admin/edit-booking` (admin only)
  - Body: `{ email, roomNumber, fromDate, toDate, newFromDate, newToDate }`
  - Updates an existing booking’s dates

> All endpoints that read/modify user data require an authenticated session; admin endpoints also check `session.user.isAdmin`.

## Data Models (simplified)
- `User`
  - `name`, `email` (unique), `password` (optional for OAuth users)
  - `bookedRooms`: `{ roomNumber, fromDate, toDate, bookedBy }[]`
  - `transactions`: `{ roomNumber, fromDate, toDate, amount, transactionId, date, razorpay* }[]`
  - `isAdmin`: boolean
- `Room` (optional)
  - `roomNumber` (unique), `isAvailable`, `currentBooking`
  - Note: The UI currently seeds a static list of rooms client‑side; the `Room` model is only used by some admin operations. You can seed this collection if you want server‑driven room inventory.

## Making a User Admin
Set `isAdmin: true` on a user document in MongoDB, e.g. via MongoDB Shell/Atlas UI:
```js
// In the users collection
db.users.updateOne({ email: "your@email" }, { $set: { isAdmin: true } })
```

## Paths & Aliases
- Import alias `@/*` maps to `./src/*` (see `jsconfig.json`)

## Deployment
- Works well on **Vercel**
- Make sure to set all env vars (including `NEXTAUTH_URL` in production)
- Configure Google OAuth callback and Razorpay webhook/domain as needed

## Troubleshooting
- Google login fails: verify OAuth credentials and callback URL, and `NEXTAUTH_URL`
- Payments fail to verify: ensure `NEXT_PUBLIC_RAZORPAY_KEY_ID` and `RAZORPAY_KEY_SECRET` are correct and match the Razorpay account mode (test/live)
- MongoDB connection issues: check `MONGODB_URI` and IP allowlist (Atlas)

## Scripts
```json
{
  "dev": "next dev",
  "build": "next build",
  "start": "next start",
  "lint": "next lint"
}
```

## License
No license specified. Add one if you plan to distribute this code.
