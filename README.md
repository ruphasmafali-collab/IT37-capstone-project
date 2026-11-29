# Student Org Portal — Event & Attendance System

A full-stack web application for student organizations to manage events, record student attendance with duplicate check-in prevention, monitor live campus weather, and sync updates in real time.

## Team Members
- **Elritch Balijon** — Lead Developer / Backend
- **Mary Kim Cule** — Frontend & Documentation
- **Paul Jhon Cataylo** — System Testing & QA
- **Rhian Denolan** — Version Control & GitHub

## Live Deployment & Architecture
- **Frontend (GitHub Pages):** `https://ruphasmafali-collab.github.io/IT37-capstone-project/frontend/index.html`
- **Backend API (Google Apps Script Web App):** Deployed as **Version 20** (`https://script.google.com/macros/s/AKfycbxCUIxhfJBrhb4SH7qNI9iJDi_hnrPvmCzr1AfMTUyUmf_JCvdijI4MnxtCzW2N_e6jkQ/exec`)
- **Database (Google Sheets):** `IT37_EventAttendance_DB` (`Users`, `Events`, `Attendance` tabs)
- **Third-Party API:** Open-Meteo Public Weather API (`getWeather`)

## Key Features
- **Authentication:** User registration (`registerUser`) with SHA-256 password hashing and sign-in (`loginUser`) for `Member (Student)` and `Administrator` roles.
- **Event Management (Admin CRUD):** Create (`createEvent`), view (`getEvents`), update (`updateEvent`), and delete (`deleteEvent`) organization events.
- **Attendance & Duplicate Prevention:** Log attendance (`logAttendance`) with server-side duplicate check-in blocking per `event_id` and `user_email`.
- **Real-Time Sync & Weather:** 15-second frontend auto-sync (`Auto-Sync: 15s`) and live campus weather widget.

## Documentation (`/docs`)
- [Project Proposal](Project_Proposal.md)
- [Architecture Diagram](docs/ARCHITECTURE.md)
- [Entity-Relationship Diagram (ERD)](docs/ERD.md)
- [API Documentation](docs/API_DOCS.md)
- [Test Report](docs/TEST_REPORT.md)
- [Postman Collection](docs/Student_Org_Portal.postman_collection.json)
- [User Guide](docs/USER_GUIDE.MD)
