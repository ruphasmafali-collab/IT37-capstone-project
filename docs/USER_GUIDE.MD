# User Guide — Student Org Portal

## Overview
The **Student Org Portal** enables student members and organization administrators to view active campus events, record attendance with duplicate check-in protection, check live campus weather, and manage event records with automatic 15-second synchronization.

- **Portal URL:** `https://ruphasmafali-collab.github.io/IT37-capstone-project/frontend/index.html`
- **Database:** `IT37_EventAttendance_DB` (`Users`, `Events`, `Attendance` sheets)

---

## Getting Started (Registration & Sign-In)

1. Open the **Student Org Portal** in your browser.
2. **New Users (Register):**
   - Enter your **Full Name**, **Email Address**, and **Password**.
   - Select your role (**Member (Student)** or **Administrator**).
   - Submit the registration form to create your account in the `Users` sheet (passwords are hashed using SHA-256).
3. **Existing Users (Sign In):**
   - Enter your registered **Email Address** and **Password**.
   - Click **Sign In** to open your role-specific dashboard.
4. **Signing Out & Refreshing:**
   - Use **Refresh** to manually pull the latest data immediately, or rely on the **Auto-Sync: 15s** indicator in the top bar for automatic updates.
   - Click **Sign Out** when finished.

---

## Member (Student) Guide

### 1. View Campus Weather & Active Events
- After signing in as a **Member (Student)**, review the **Campus Event Weather** card for real-time temperature, wind speed, and weather conditions.
- Browse **Ongoing & Scheduled Events** to see each event's **Title**, **Date**, **Location**, and status.

### 2. Mark Attendance
1. Locate the active event in **Ongoing & Scheduled Events**.
2. Click **Mark Attendance** on that event card.
3. Confirm that your check-in appears under **My Attendance History** with status **Present** and that **ATTENDANCE LOGS** updates.

### 3. Duplicate Check-In Behavior
- Each student can check in **only once** per event.
- If you click **Mark Attendance** again for an event you already checked into, the portal displays an error alert (`You have already checked in to this event.`) and does **not** create a duplicate entry in the `Attendance` sheet.

---

## Administrator Guide

### 1. Create an Event
1. Sign in with an **Administrator** account to open the **Admin Dashboard**.
2. In **Create Event (Admin)**, enter:
   - **Event Title** (required)
   - **Description**
   - **Date** (required)
   - **Location** (required)
   - **Created By** (your name)
3. Click **Create Event**.
4. Verify that a confirmation message appears, **ACTIVE EVENTS** increments, and the new event card appears in **Ongoing & Scheduled Events**.

### 2. Edit an Existing Event
1. Find the target event card under **Ongoing & Scheduled Events**.
2. Click **Edit** on the card.
3. Update the **Title**, **Description**, **Date**, or **Location**, then save your changes.
4. Confirm the updated details appear on the portal and in the `Events` sheet.

### 3. Delete an Event
1. Locate the event card you want to remove under **Ongoing & Scheduled Events**.
2. Click **Delete** on that card.
3. Confirm the event card is removed from **Ongoing & Scheduled Events** and its row is deleted from the `Events` sheet.

### 4. Monitor Recent Attendance Logs
- Review **Recent Attendance Logs** to verify student check-ins (`Student`, `Event`, `Status`) and confirm total log counts match the `Attendance` sheet.
