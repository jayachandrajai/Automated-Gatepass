# How to Run the Automated Gate Pass System

## Prerequisites
- Node.js 18+ installed
- XAMPP running with MySQL started

## Step 1 — Set up the Database
1. Open XAMPP and start **MySQL** (green light in XAMPP Control Panel)
2. Open a terminal and run:
```
cd server
node setup-db.js
```
This automatically creates the database, tables, and demo users.

> If you get "Access denied", open `server/setup-db.js` and set `DB_PASSWORD` to your MySQL root password.

## Step 2 — Start the Backend
Open a terminal and run:
```
cd server
npm install
npm run dev
```
Backend runs at: http://localhost:5000

## Step 3 — Start the Frontend
Open a second terminal and run:
```
cd client
npm install
npm run dev
```
Frontend runs at: **http://localhost:5173**

## Demo Login Credentials
All accounts use password: **password**

| Role     | Email                  |
|----------|------------------------|
| Student  | student@hostel.com     |
| Warden   | warden@hostel.com      |
| Scanner  | scanner@hostel.com     |
| Admin    | admin@hostel.com       |

## Flow
1. Go to http://localhost:5173
2. Click **Get Started** → Select Your Role
3. Login as **Student** → Submit a gate pass request
4. Login as **Warden** → Approve the request (QR code is generated)
5. Login as **Student** → View the QR code
6. Login as **Scanner** → Scan the QR (exit scan, then entry scan)
7. Login as **Admin** → View full history and audit trail

## Email Notifications
Edit `server/.env` and set your Gmail credentials:
- `SMTP_USER` = your Gmail address
- `SMTP_PASS` = your Gmail App Password (not your regular password)
  - Enable 2FA on Gmail → Google Account → Security → App Passwords
