# Entity-Relationship Diagram (ERD) — Student Org Portal

## Database Overview
- **Database Name:** `IT37_EventAttendance_DB` (Google Sheets)
- **Sheets / Entities:** `Users`, `Events`, and `Attendance`

---

## Mermaid ERD

```mermaid
erDiagram
    USERS {
        string id PK "USER_<timestamp>"
        string name
        string email UK "Normalized lowercase"
        string password_hash "SHA-256 hex digest"
        string role "Member (Student) | Administrator"
    }

    EVENTS {
        string id PK "EVT_<timestamp>"
        string title
        string description
        string date
        string location
        string created_by
    }

    ATTENDANCE {
        string id PK "ATT_<timestamp>"
        string event_id FK "References EVENTS.id"
        string event_title
        string user_name
        string user_email "Normalized lowercase"
        string status "Present"
        string timestamp "ISO-8601 string"
    }

    EVENTS ||--o{ ATTENDANCE : "records check-ins for"
    USERS ||--o{ ATTENDANCE : "submits check-ins by email"
```

---

## Schema & Column Specifications

### 1. `Users` Sheet
| Column | Field Name | Type | Constraints / Notes |
| :--- | :--- | :--- | :--- |
| A | `id` | String | Primary identifier (`USER_<timestamp>`) generated on `registerUser`. |
| B | `name` | String | Required trimmed full name. |
| C | `email` | String | Required unique email (stored/checked lowercase & trimmed). |
| D | `password_hash` | String | SHA-256 hexadecimal hash of the user password. |
| E | `role` | String | Defaults to `Member (Student)` or `Administrator`. |

### 2. `Events` Sheet
| Column | Field Name | Type | Constraints / Notes |
| :--- | :--- | :--- | :--- |
| A | `id` | String | Primary identifier (`EVT_<timestamp>`) generated on `createEvent`. |
| B | `title` | String | Required event title. |
| C | `description` | String | Optional event details/description. |
| D | `date` | String | Required event date. |
| E | `location` | String | Required event venue/location. |
| F | `created_by` | String | Name or identifier of the creator (`created_by` / `createdBy`). |

### 3. `Attendance` Sheet
| Column | Field Name | Type | Constraints / Notes |
| :--- | :--- | :--- | :--- |
| A | `id` | String | Primary identifier (`ATT_<timestamp>`) generated on `logAttendance`. |
| B | `event_id` | String | Logical reference to `Events.id` (`EVT_<timestamp>`). |
| C | `event_title` | String | Snapshot of the event title at check-in time. |
| D | `user_name` | String | Name of the student checking in. |
| E | `user_email` | String | Student email (lowercase & trimmed); paired with `event_id` to block duplicate check-ins. |
| F | `status` | String | Attendance status (defaults to `Present`). |
| G | `timestamp` | String | ISO-8601 timestamp (`new Date().toISOString()`) recorded at check-in. |

---

## Integrity & Business Rules
- **Unique Email on Registration:** `registerUser` rejects duplicate emails already present in `Users` (Column C).
- **One Check-In Per Student Per Event:** `logAttendance` blocks any new row if an existing row in `Attendance` matches both `event_id` (Column B) and `user_email` (Column E).
- **Header Row Preservation:** Row 1 in each sheet (`Users`, `Events`, `Attendance`) holds column headers used to map JSON keys and must not be deleted.
