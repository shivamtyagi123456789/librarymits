# MITS Library — Library Management System

A complete library management **website** built as **one single self-contained HTML file** — no server, no build step. It works fully offline; all data persists in the browser's localStorage.

**Live:** https://mitslibrary.vercel.app

## What it does

**Librarian Desk** (password-protected) — Dashboard, Books, Shelf Mode, Members, Circulation, Overdue, Analytics, Activity, About & Data, plus a Student Inbox, Gate Register and Scan & Issue.

**Student Section** — 11 tools: Browse & Search, My Loans, My Shelf, Book a Seat (24 seats, 3 zones), My Waitlist, Requests & Reports, Announcements, E-Notes & Question Papers, Book Exchange, Fines & Receipts, and My Card (QR) & My Visits.

## Rules the system enforces

- 14-day loan period
- ₹1/day fine, calculated automatically
- Maximum 3 books per member
- No duplicate issue
- A returned copy is held 48 hours for the first student in the waitlist queue (first come, first served)

## Tech

HTML · CSS · JavaScript — a single file (`index.html`), hosted on Vercel. The project began as a C program with the same rules and was rebuilt for the web.

## Team

- **Shivam Tyagi** — BTCS26O1127
- **Sanjana Ahirwar** — BTCS26O1118

B.Tech CSE, I Semester — Madhav Institute of Technology & Science (MITS-DU), Gwalior
