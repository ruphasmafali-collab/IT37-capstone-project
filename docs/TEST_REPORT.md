# Test Report — Student Org Portal

## Environment & Test Scope
- **Frontend:** `https://ruphasmafali-collab.github.io/IT37-capstone-project/frontend/index.html` (GitHub Pages)
- **Backend:** Google Apps Script Web App (`Code.gs`, Deployment **Version 20**)
- **Database:** `IT37_EventAttendance_DB` (`Users`, `Events`, `Attendance` sheets)

## Test Cases

| Test ID | Scenario | Steps Executed | Expected Result | Status |
| :--- | :--- | :--- | :--- | :--- |
| **TC-01** | User Registration & SHA-256 Password Hashing | Submit registration form with name, email, password, and role (`Member (Student)` or `Administrator`), then retry with the same email. | Creates a `USER_` row in `Users` with a SHA-256 `password_hash`; duplicate email is rejected with an error message. | Pass |
| **TC-02** | User Login (`loginUser`) | Sign in using a registered email and password (e.g., `alcor@gmail.com`). | Authenticates credentials and loads the role-appropriate Student or Admin dashboard view. | Pass |
| **TC-03** | Admin Create & Read Event (`createEvent` / `getEvents`) | Sign in as Administrator, enter event details (`Aquintance party`, `2026-11-15`, `lcc quadrangle`), and click **Create Event**. | Appends an `EVT_` row to `Events`, increments **ACTIVE EVENTS**, and renders the card under **Ongoing & Scheduled Events**. | Pass |
| **TC-04** | Admin Edit & Delete Event (`updateEvent` / `deleteEvent`) | Click **Edit** on an event card to update details, then click **Delete** to remove an unwanted event. | Updates or deletes the matching row in `Events` and reflects the change on the portal without blank rows. | Pass |
| **TC-05** | First Check-In & Duplicate Prevention (`logAttendance`) | Click **Mark Attendance** once on an active event as a student, then click **Mark Attendance** a second time for the same event. | First click records `Present` with an `ATT_` ID and ISO timestamp in `Attendance`; second click blocks duplicate check-in (`"You have already checked in to this event."`) and adds no extra row. | Pass |
| **TC-06** | Live Campus Weather & 15-Second Auto-Sync | Open the portal and observe **Campus Event Weather** (`getWeather`) and the **Auto-Sync: 15s** status (`getEvents` / `getAttendance`). | Displays current weather temperature, wind speed, and condition, and refreshes portal data every 15 seconds or on **Refresh**. | Pass |
