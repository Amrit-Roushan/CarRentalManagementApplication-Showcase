# Car Rental Management System (CRMS) — Desktop Application

A Windows desktop application built with Python and Tkinter for managing day-to-day car rental operations, vehicle fleets, customer accounts, rentals, billing, records, and reporting. Designed for rental staff and administrators, the desktop client connects securely over HTTPS to the CRMS Flask REST API.

---

## Editions

CRMS Desktop is built in two separate editions:

### Employee Edition *(Public Release)*
- **Operational Interface:** Staff and administrator workflows connected to the **Shared Production** workspace via the HTTPS Flask REST API (`/api/v1`).
- **Build-Time Isolation:** Local MySQL database administration and private backup/restore modules (`private_db`, `private_backup`, `backup_module`, `mysql.connector`) are excluded at PyInstaller build time (`IS_EMPLOYEE_BUILD = True`).
- **No Bundled Secrets:** Contains no embedded database credentials, API tokens, or private keys.

### Owner Edition *(Private — Not Publicly Distributed)*
- Includes everything in the Employee Edition plus an **Owner-Only Private Database** workspace (local MySQL) and encrypted backup/restore tooling.
- **Not included** in this public repository or any public GitHub Release.

---

## Verified Features

- **Dashboard:** Role-aware operational overview with live fleet, rental, and revenue metrics.
- **Car Management:** Browse, add, update, and manage vehicle availability, pricing, and fleet status.
- **Customer Management:** Manage customer profiles and rental history (with role-scoped access).
- **Rental Management:** Create rentals, track active bookings, and manage vehicle handovers.
- **Return Requests:** Review and process vehicle return requests and final charges (Admin).
- **Billing & Invoices:** Generate bills, record payments, and view invoice details.
- **Records & Reports:** Track historical rental/payment records and export operational reports.
- **Employee, Attendance & Payroll:** Manage staff records, attendance tracking, and monthly payroll calculations (Admin).
- **Inquiries:** Review customer inquiries submitted through the web portal (Admin).
- **Settings & Workspace Selection:** Configure the Shared Production API URL (`https://carrentalmanagementwebpage.onrender.com/api/v1`) and switch between role-appropriate views.
- **Shared Production Integration:** Bearer JWT access tokens with rotating refresh tokens stored securely in Windows Credential Manager (with Windows DPAPI fallback).

---

## High-Level Architecture

```text
Employee Edition EXE (Windows / Tkinter)
   │
   └── HTTPS (Bearer JWT + Rotating Refresh Token)
          │
          ▼
   Flask REST API (/api/v1) ──> Supabase PostgreSQL (Shared Production Data)
```

- **Desktop Client:** Python Tkinter UI communicating exclusively over HTTPS with the `/api/v1` REST API.
- **Backend & Storage:** Flask REST API backed by Supabase PostgreSQL for shared production operations.
- **Owner-Only Private Workspace:** Available only in the separate private Owner Edition for isolated local MySQL management.

---

## Installation & Usage (Windows)

**Platform:** Windows 64-bit. Compatibility testing is limited to the tested environment.

1. **Download:** Go to [Releases](https://github.com/Amrit-Roushan/CarRentalManagementApplication-Showcase/releases) and download **`Car Rental Management Employee.exe`**.
2. **Run the Executable:** Double-click `Car Rental Management Employee.exe`.
   - *Microsoft Defender SmartScreen:* Windows may display a Microsoft Defender SmartScreen warning when running an unfamiliar executable. Verify the downloaded file's SHA-256 checksum against the release information before deciding whether to run it.
3. **Select Workspace & Sign In:**
   - The Employee Edition connects to the **Shared Production** workspace via the HTTPS API (it does not include the Owner-Only **Private Database** MySQL workspace).
   - An authorized account with access to the desktop application's Shared Production workspace is required. Account availability and permissions are managed separately. Active internet connectivity is also required.

---

## Screenshots

*No application screenshots are currently included in this repository.*  
Recommended screenshots for future additions (using non-sensitive sample data only):
- Login & Workspace Selection screen
- Main Operational Dashboard
- Fleet / Cars Grid view
- Rentals & Return Requests workflow
- Billing & Invoice view

---

## Project Links

- **Public Desktop Showcase:** https://github.com/Amrit-Roushan/CarRentalManagementApplication-Showcase
- **Public Website Showcase:** https://github.com/Amrit-Roushan/CarRentalManagementWebpage-Showcase
