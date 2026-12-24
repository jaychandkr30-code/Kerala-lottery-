Kerala Lottery Independent Results Demo
A small Render-ready Node/Express starter for an independent informational demo.
Included
Green/white Kerala-inspired responsive interface (no government seal or claim of official status)
Search demo records by a registered 10-digit phone number
Admin login protected by environment variables
Create draws and add prize categories/amounts
Add ticket numbers in KL-123456 format, each associated with a demo phone number
Print a clearly marked demo result summary
Important limitations
This is not an official Government of Kerala website and is not affiliated with it.
Demo entries are not real winning results, official certificates, or proof of prize entitlement.
Phone-number lookup here does not verify ownership. Do not enter real personal phone numbers.
For production use, add OTP verification, a persistent database, CSRF protection, secure session storage, audit logs, and a security review. Render's local filesystem may be ephemeral; use a managed database for durable records.
Do not use this app to sell tickets, take payments, or represent unverified results as official.
Run locally
Install Node.js 18 or newer.
Run npm install.
Set environment variables:
ADMIN_PASSWORD to a strong unique password
SESSION_SECRET to a long random secret
Run npm start.
Open http://localhost:3000.
Deploy to Render
Create a new Web Service from this project repository.
Build command: npm install
Start command: npm start
Add environment variables ADMIN_PASSWORD and SESSION_SECRET in Render.
For persistent records, connect a managed database before relying on saved entries.
