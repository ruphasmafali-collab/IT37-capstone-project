# System Architecture — Student Org Portal

## Overview
The **Student Org Portal** follows a lightweight, cloud-hosted three-tier architecture designed for student organization event management and attendance tracking:

1. **Presentation Layer (Frontend):** Static HTML, CSS, and JavaScript (`frontend/index.html`) hosted on **GitHub Pages**, featuring role-based views (`Member (Student)` and `Administrator`), a **15-second auto-sync** loop (`Auto-Sync: 15s`), and a live campus weather card.
2. **Application / API Layer (Backend):** A **Google Apps Script** Web App (`Code.gs`, deployed as **Version 20**) exposing `doGet(e)` and `doPost(e)` JSON endpoints, SHA-256 password hashing (`hashPassword`), event CRUD handlers (`createEvent`, `updateEvent`, `deleteEvent`), and duplicate-check-in protection (`logAttendance`).
3. **Data & External API Layer:** A **Google Sheets** workbook (`IT37_EventAttendance_DB`) storing `Users`, `Events`, and `Attendance` records, paired with the **Open-Meteo Public API** (`fetchCampusWeather`) for real-time weather conditions.

---

## Architecture Diagram

```text
+-----------------------------------------------------------------------+
|                       Client / Presentation Layer                     |
|   GitHub Pages: frontend/index.html                                   |
|   - Student View (Active Events, Mark Attendance, History)            |
|   - Admin View (Create, Edit, Delete Events, Attendance Logs)         |
|   - Auto-Sync every 15s + Manual Refresh + Campus Weather Widget      |
+-----------------------------------+-----------------------------------+
                                    |
                     HTTPS (GET ?action=... / POST JSON)
                                    v
+-----------------------------------------------------------------------+
|                    Application / API Layer (Apps Script)              |
|   Code.gs (Web App Deployment Version 20, ..._e6jkQ/exec)             |
|   - doGet(): getWeather, getEvents, getAttendance                     |
|   - doPost(): registerUser, loginUser, createEvent, updateEvent,      |
|               deleteEvent, logAttendance (duplicate check)            |
|   - hashPassword(): SHA-256 via Utilities.computeDigest()             |
+-----------------+-----------------------------------+-----------------+
                  |                                   |
    SpreadsheetApp / Drive               UrlFetchApp.fetch()
                  v                                   v
+-----------------------------------+   +-------------------------------+
|  Google Sheets: IT37_EventAttendance_DB|   |  Open-Meteo Public API        |
|  - Users (USER_...)               |   |  - Current temperature, wind  |
|  - Events (EVT_...)               |   |  - Mapped weather condition   |
|  - Attendance (ATT_...)           |   +-------------------------------+
+-----------------------------------+
