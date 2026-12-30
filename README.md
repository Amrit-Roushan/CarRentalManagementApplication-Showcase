# 🚗 Car Rental Management System — Desktop Application

<div align="center">

**A Windows desktop demonstration of car-rental operations, fleet management, customer records, rentals, billing, and administration.**

[![Employee Edition](https://img.shields.io/badge/Release-Employee%20Edition-2563eb?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/Amrit-Roushan/CarRentalManagementApplication-Showcase/releases/tag/desktop-v1.0.0)
[![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![GUI](https://img.shields.io/badge/Interface-Tkinter-0f766e?style=for-the-badge)](https://docs.python.org/3/library/tkinter.html)
[![Backend API](https://img.shields.io/badge/Backend-Flask%20REST%20API-000000?style=for-the-badge&logo=flask&logoColor=white)](https://flask.palletsprojects.com/)\n[![Live Web Application](https://img.shields.io/badge/Live%20Web%20Application-Open%20CRMS-16a34a?style=for-the-badge&logo=render&logoColor=white)](https://carrentalmanagementwebpage.onrender.com/)

</div>

---

## Overview

The **Car Rental Management System (CRMS) Desktop Application** is a Windows-based software project created to demonstrate common car-rental workflows in a desktop interface.

It brings together vehicle and customer management, rentals, return requests, billing, records, reporting, and administrative operations. The Employee Edition connects to the CRMS Shared Production API over HTTPS.

> **Demo and portfolio project:** This application is provided for demonstration, learning, and project evaluation. It is not presented as a commercial rental service or a guarantee of production availability. Access to shared features requires an authorized account and an available backend.

---

## Public demo

<div align="center">

### CRMS Desktop — Employee Edition v1.0.0

**[Download the Windows Employee Edition](https://github.com/Amrit-Roushan/CarRentalManagementApplication-Showcase/releases/download/desktop-v1.0.0/Car.Rental.Management.Employee.exe)**

[View release notes and file verification details](https://github.com/Amrit-Roushan/CarRentalManagementApplication-Showcase/releases/tag/desktop-v1.0.0)

</div>

The public download contains the **Employee Edition only**. The separate Owner Edition is not publicly distributed.

---

## Features

### Day-to-day operations

- Dashboard with operational fleet and rental information
- Browse and manage vehicle records
- Customer profiles and rental history
- Create and manage rental records
- Process vehicle return requests
- Billing, invoices, and payment records
- Historical records and operational reports

### Administration

- Employee records and assignments
- Attendance tracking and attendance reports
- Monthly payroll calculations
- Customer inquiries
- Application settings and workspace selection

Feature availability depends on the signed-in account's permissions and the connected backend.

---

## Screenshots

Screenshots are not yet included in this public showcase. The following views are planned for a future update, using non-sensitive demonstration data:

- Login and workspace selection
- Main operational dashboard
- Vehicle fleet view
- Rental and return-request workflow
- Billing and invoice view

---

## Editions

CRMS Desktop has two separately built editions:

| Edition | Description | Distribution |
|---|---|---|
| Employee Edition | Desktop operational interface connected to the Shared Production API | Public demo release |
| Owner Edition | Includes additional owner-only private database and backup/restore capabilities | Private; not distributed here |

The public Employee build excludes the Owner-only private database and backup modules. No Owner Edition executable is included in this repository or its releases.

---

## Technology stack

| Layer | Technologies |
|---|---|
| Desktop interface | Python, Tkinter |
| Backend | Flask REST API |
| Shared production database | Supabase PostgreSQL |
| Communication | HTTPS, JSON REST API |
| Authentication | Bearer JWT and refresh-token workflow |
| Desktop packaging | PyInstaller |
| Local Owner workspace | MySQL (Owner Edition only) |

---

## Application architecture

The public Employee Edition communicates with the shared backend through the HTTPS API. It does not connect directly to the production PostgreSQL database.

```text
Windows Desktop — Employee Edition
              |
              | HTTPS / REST API
              v
       Flask API (/api/v1)
              |
              v
   Supabase PostgreSQL
     Shared Production Data
```

The Owner Edition has a separate private local MySQL workspace. That functionality is not part of the public Employee Edition download.

---

## Installation and usage

1. Open the [Employee Edition v1.0.0 release](https://github.com/Amrit-Roushan/CarRentalManagementApplication-Showcase/releases/tag/desktop-v1.0.0).
2. Download `Car.Rental.Management.Employee.exe`.
3. Verify the downloaded file's SHA-256 checksum against the release notes.
4. Run the executable on a Windows 64-bit environment.
5. Sign in using an authorized account for the Shared Production workspace.

**Requirements and notes**

- Active internet connectivity is required for Shared Production features.
- An authorized account with appropriate permissions is required; account availability is managed separately.
- Windows may display a Microsoft Defender SmartScreen warning for an unfamiliar executable. Verify the checksum and assess the file's source before deciding whether to run it.
- Compatibility testing is limited to the tested environment.

### Release file verification

| Property | Value |
|---|---|
| Release | `desktop-v1.0.0` |
| File | `Car.Rental.Management.Employee.exe` |
| Size | 131,817,288 bytes (125.71 MB) |
| SHA-256 | `A03268F96E7E93851E5A4496DEB8BD50D03507FB7E1F565A8C5FA8A11D594F1F` |

---

## Related project

The CRMS web application is maintained as a separate project with its own showcase and deployment.

- **Live web application:** [Open CRMS Website](https://carrentalmanagementwebpage.onrender.com/)\n- **Web application showcase:** [CarRentalManagementWebpage-Showcase](https://github.com/Amrit-Roushan/CarRentalManagementWebpage-Showcase)

---

## Developer

**Amrit Roushan**

A software project built to explore desktop application development, API integration, database-backed workflows, and role-based application design.

---

<div align="center">

**Explore the demo · Review the release · See the project in action**

[![More Projects](https://img.shields.io/badge/More%20Projects-Amrit--Roushan-181717?style=for-the-badge&logo=github)](https://github.com/Amrit-Roushan)

</div>
