# Aleb Automation - Attendance & Site Work Reporting (PWA)

Node.js 22.13+ app: Express API, SQLite database, mobile-first PWA frontend, PDF/Excel reports, automatic monthly email.

## Run locally
    npm install
    npm start          # http://localhost:3000

First start creates data.db with sample data:
- Admin: admin / admin123 (set ADMIN_PASSWORD before first start to change)
- Employees: arun, karthik, suresh / emp12345

## Environment variables
JWT_SECRET (required in production), PORT, DB_FILE, ADMIN_PASSWORD,
SMTP_HOST, SMTP_PORT, SMTP_USER, SMTP_PASS, SMTP_FROM (needed for email, e.g. Gmail app password or Zoho/Office365 SMTP).
Then log in as admin > Settings and enter the official company email (and optional CC).

## Deploy (Render / Railway / any VPS with Node 22)
1. Push this folder to GitHub, create a Web Service: build `npm install`, start `npm start`.
2. Set the environment variables and attach a persistent disk; set DB_FILE to a path on it (e.g. /data/data.db).
3. Open the HTTPS URL on a phone > browser menu > "Add to Home screen" (Android and iOS).
4. Change the seeded passwords and delete the sample employees and sites.

## Behaviour
- At 23:00 on the last day of each month, reports are emailed automatically. Admin can preview, approve/send or retry in Admin > Reports.
- A daily backup copies data.db into ./backups at 02:00 (keeps 14).
- The audit log records admin changes, attendance corrections and email sends.

## Email setup (Gmail)
Set SMTP_HOST=smtp.gmail.com, SMTP_PORT=587, SMTP_USER and SMTP_FROM (your Gmail address) and SMTP_PASS (a Google App Password, 2-Step Verification required).
Then in Admin > Settings save the official company email and press "Send test email".
Every evening work update is emailed to that address when the employee submits it. Employees can also resend an update and send their monthly report from the History tab.

## Time zone
The app uses India time (Asia/Kolkata) by default. Set TZ to change it.
