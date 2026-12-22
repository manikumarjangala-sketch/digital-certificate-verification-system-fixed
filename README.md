# Digital Certificate Verification System

A full-stack web application for educational institutions to generate, issue, manage, and verify academic and institutional certificates digitally using unique QR codes and downloadable PDFs.

## Tech Stack

- **Frontend**: React 19, TypeScript, Tailwind CSS v4, Lucide Icons
- **Backend**: Node.js, Express.js
- **Database**: MongoDB (via Mongoose) with automatic persistent local store fallback when `MONGO_URI` is omitted
- **QR & PDF**: `qrcode`, `jsqr`, `pdfkit`
- **Authentication**: `crypto.scrypt` password hashing with HMAC-SHA256 Bearer session tokens

## Environment Configuration

Copy `.env.example` to `.env` and configure values as needed:

```env
PORT=3000
APP_URL=http://localhost:3000
MONGO_URI=mongodb://127.0.0.1:27017/digital_certificate_system
ADMIN_INITIAL_PASSWORD=
```

- **MongoDB**: Provide a valid `MONGO_URI` (local MongoDB or MongoDB Atlas). If `MONGO_URI` is left blank, the server uses `.data/certverify-db.json` so the app remains fully functional out of the box.
- **Admin Setup**: Leave `ADMIN_INITIAL_PASSWORD` blank to claim the first administrator account interactively on `/login`, or set `ADMIN_INITIAL_PASSWORD` to enforce a server-configured passcode.

## Installation & Execution

```bash
# 1. Install dependencies
npm install

# 2. Run unit tests
npx --yes tsx --test backend/utils/certificateLogic.test.ts

# 3. Start development server (Express + Vite on port 3000)
npm run dev

# 4. Build and run production server
npm run build
npm start
```

## Sample Certificate IDs for Verification Testing

- **Verified Certificate**: `CERT-2026-849201` (Aarav Sharma — B.Tech in Computer Science & Engineering)
- **Verified Certificate**: `CERT-2026-731504` (Meera Krishnan — B.Tech in Electronics & Communication)
- **Revoked Certificate**: `CERT-2026-310445` (Vikram Joshi — Revoked due to transcript correction)
