# API Documentation — Student Org Portal

**Base URL:** `https://script.google.com/macros/s/AKfycbxCUIxhfJBrhb4SH7qNI9iJDi_hnrPvmCzr1AfMTUyUmf_JCvdijI4MnxtCzW2N_e6jkQ/exec`

## GET Endpoints (`doGet(e)`)

| Action Query | Parameters | Description & Response |
| :--- | :--- | :--- |
| `?action=getWeather` | `action=getWeather` | Queries the Open-Meteo public API via `fetchCampusWeather()`, maps weather codes to readable conditions, and returns current temperature, wind speed, and status. |
| `?action=getEvents` | `action=getEvents` | Reads all event rows from the `Events` sheet in `IT37_EventAttendance_DB` and returns them as JSON objects (`id`, `title`, `description`, `date`, `location`, `created_by`). |
| `?action=getAttendance` | `action=getAttendance` | Reads all attendance check-in rows from the `Attendance` sheet in `IT37_EventAttendance_DB` and returns them as JSON objects (`id`, `event_id`, `event_title`, `user_name`, `user_email`, `status`, `timestamp`). |

---

## POST Actions (`doPost(e)`)

Send JSON payloads in the request body specifying the `action` field:

| Action Name | Required / Expected Fields | Behavior & Response |
| :--- | :--- | :--- |
| `registerUser` | `action`, `name`, `email`, `password`, `role` | Validates inputs, checks `Users` (Column C) for duplicate emails, hashes the password with SHA-256 (`hashPassword`), and appends a new `USER_<timestamp>` row. |
| `loginUser` | `action`, `email`, `password` | Looks up the normalized email in `Users`, compares the SHA-256 hash of `password`, and returns user profile details (`name`, `email`, `role`) and session info on success. |
| `createEvent` | `action`, `title`, `description`, `date`, `location`, `created_by` | Validates required fields (`title`, `date`, `location`), generates an `EVT_<timestamp>` ID, and appends the event row to the `Events` sheet. |
| `updateEvent` | `action`, `id`, `title`, `description`, `date`, `location` | Matches `id` in `Events` and updates the event's `title`, `description`, `date`, and `location` columns. |
| `deleteEvent` | `action`, `id` | Matches `id` in `Events` and deletes the corresponding row so no blank rows remain. |
| `logAttendance` | `action`, `event_id`, `event_title`, `user_name`, `user_email`, `status` | Checks `Attendance` for an existing row matching both `event_id` and `user_email` (trimmed, lowercase). Blocks duplicates with `"You have already checked in to this event."`; otherwise generates `ATT_<timestamp>`, sets ISO `timestamp`, and appends the row. |
