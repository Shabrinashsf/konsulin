# Database schema

PostgreSQL, managed with Prisma. The source of truth is
[`apps/api/prisma/schema.prisma`](../apps/api/prisma/schema.prisma) plus the hand-written SQL in
[`apps/api/prisma/migrations`](../apps/api/prisma/migrations) for what Prisma cannot express (exclusion
constraint, CHECKs, trigger). 11 tables, 8 enums.

## ERD

```mermaid
erDiagram
    study_programs ||--o{ users : "studies in"
    users ||--o{ refresh_tokens : has
    users ||--o{ projects : "supervises (lecturer)"
    projects ||--o{ project_members : has
    users ||--o{ project_members : "joins (student)"
    projects ||--o{ project_invitations : sends
    users ||--o{ project_invitations : "receives (student)"
    users ||--o{ blackout_dates : "blocks (lecturer)"
    projects ||--o{ consultations : has
    users ||--o{ consultations : "lecturer / student"
    projects ||--o{ submission_folders : has
    users |o--o{ submission_folders : "owns track (individual)"
    submission_folders ||--o{ submission_versions : has
    users ||--o{ submission_versions : uploads
    submission_versions ||--o{ feedbacks : "is reviewed in"
    feedbacks ||--|{ revision_items : lists
    submission_versions |o--o{ revision_items : "fixes (addressed in)"

    study_programs {
        uuid id PK
        varchar name UK "starts with S1/S2/S3"
    }
    users {
        uuid id PK
        varchar email
        varchar password "argon2id hash"
        varchar name
        user_role role
        varchar nrp "students only"
        uuid study_program_id FK "students only"
        smallint cohort_year "students only"
        timestamptz deleted_at "soft delete"
    }
    refresh_tokens {
        uuid id PK
        uuid user_id FK
        varchar token_hash UK "SHA-256, never the raw token"
        timestamptz expires_at
        timestamptz revoked_at
    }
    projects {
        uuid id PK
        uuid lecturer_id FK
        varchar title
        text description
        project_type type
        date start_date
        date end_date
        timestamptz deleted_at "soft delete"
    }
    project_members {
        uuid project_id PK, FK
        uuid student_id PK, FK
        timestamptz joined_at
    }
    project_invitations {
        uuid id PK
        uuid project_id FK
        uuid student_id FK
        invitation_status status
        timestamptz expires_at "created + 7 days"
        timestamptz responded_at
    }
    blackout_dates {
        uuid id PK
        uuid lecturer_id FK
        date date "WIB day, unique per lecturer"
        varchar reason
    }
    consultations {
        uuid id PK
        uuid project_id FK
        uuid lecturer_id FK
        uuid student_id FK
        consultation_status status
        consultation_mode mode
        varchar topic
        text agenda
        text note
        date requested_date "WIB day the student asked for"
        consultation_party proposed_by "whose time proposal is open"
        timestamptz start_at
        timestamptz end_at
        timestamptz sort_at "set by trigger"
        varchar location
        text status_reason
        text summary "logbook entry once completed"
        int ics_sequence "calendar invite revision"
        timestamptz reminder_sent_at
    }
    submission_folders {
        uuid id PK
        uuid project_id FK
        uuid student_id FK "track owner; null on shared projects"
        uuid created_by FK
        varchar title
        timestamptz deadline_at
        timestamptz deleted_at "soft delete"
    }
    submission_versions {
        uuid id PK
        uuid folder_id FK
        uuid uploaded_by FK
        int version_number "1, 2, 3 per folder"
        varchar original_name
        storage_driver storage_driver "local or r2"
        varchar stored_key
        varchar mime_type
        bigint size_bytes
    }
    feedbacks {
        uuid id PK
        uuid version_id FK
        text content
    }
    revision_items {
        uuid id PK
        uuid feedback_id FK
        smallint position
        text description
        revision_item_status status
        uuid addressed_in_version_id FK
        text addressed_note
    }
```

Every table also has `created_at` (and `updated_at` where rows change); they are left out of the diagram.

## Tables

| Table                 | Holds                                                                                                       |
| --------------------- | ----------------------------------------------------------------------------------------------------------- |
| `study_programs`      | Master data (seeded). The degree (S1/S2/S3) is the prefix of the name.                                      |
| `users`               | Students and lecturers in one table, told apart by `role`. Student-only columns are null for lecturers.     |
| `refresh_tokens`      | One row per login session; rotated on every refresh.                                                        |
| `projects`            | A supervision project owned by one lecturer. `type` decides who may join and whether work is private.       |
| `project_members`     | Students in a project (composite primary key, so a student joins a project once).                           |
| `project_invitations` | Invitations and their answer; a student joins only by accepting one.                                        |
| `blackout_dates`      | Days a lecturer is away. Every other day up to 60 days ahead is bookable.                                    |
| `consultations`       | Meetings, from request through time negotiation to completion. Completed rows with a `summary` are the logbook. |
| `submission_folders`  | One folder per deliverable, with an optional deadline.                                                      |
| `submission_versions` | Each upload is a new, never-edited row; the file itself is in local disk or Cloudflare R2.                 |
| `feedbacks`           | The lecturer's comment on one version.                                                                      |
| `revision_items`      | The checklist inside a feedback; the student points each item at the version that fixes it.                 |

## Enums

| Enum                   | Values                                                                                     |
| ---------------------- | ------------------------------------------------------------------------------------------ |
| `user_role`            | `student`, `lecturer`                                                                      |
| `project_type`         | `s1_thesis_proposal`, `s1_thesis`, `s2_thesis_proposal`, `s2_thesis`, `s3_dissertation_proposal`, `s3_dissertation`, `research`, `publication`, `competition`, `external_project` |
| `invitation_status`    | `pending`, `accepted`, `declined`, `revoked` (expired = `pending` past `expires_at`)       |
| `consultation_status`  | `requested`, `approved`, `rejected`, `completed`, `cancelled`                              |
| `consultation_mode`    | `offline`, `online`                                                                        |
| `consultation_party`   | `lecturer`, `student`                                                                      |
| `storage_driver`       | `local`, `r2`                                                                              |
| `revision_item_status` | `open`, `addressed`, `verified`, `reopened`                                                |

## Rules the database enforces

| Rule                                                                 | How                                                                                      |
| -------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| Approved meetings of one lecturer never overlap                      | `consultations_no_overlap`: `EXCLUDE USING gist (lecturer_id WITH =, tstzrange(start_at, end_at) WITH &&) WHERE status = 'approved'` |
| A meeting has both start and end or neither, and ends after it starts | CHECK `consultations_time_pair`, `consultations_time_valid`                             |
| Approved and completed meetings have a time                          | CHECK `consultations_approved_time`                                                      |
| Version numbers are unique per folder                                | UNIQUE `(folder_id, version_number)`                                                     |
| A lecturer blocks a day once                                         | UNIQUE `(lecturer_id, date)`                                                             |
| Study program names and refresh-token hashes are unique              | UNIQUE `name`, UNIQUE `token_hash`                                                       |
| Calendar order is the agreed time, or the requested day until then   | Trigger `consultations_sort_at` keeps `sort_at = COALESCE(start_at, requested_date 00:00 WIB)` |
| Deleting a user removes their sessions; deleting a feedback removes its checklist | `ON DELETE CASCADE` on `refresh_tokens.user_id`, `revision_items.feedback_id` |

Everything else uses `ON DELETE RESTRICT`, because users, projects and folders are soft-deleted and versions are never
deleted. Rules that depend on several rows (one pending invitation per student and project,
one pending consultation per project, degree matching) are checked in the services inside a transaction.

## Design decisions

- **No logbook table.** The logbook is `consultations` with status `completed` and their `summary`, so the two can never
  disagree.
- **Versions are immutable.** A new upload is a new row with the next `version_number`; feedback and revision items
  point at exact versions, so history stays true.
- **`storage_driver` per version.** Switching `STORAGE_DRIVER` from `local` to `r2` only affects new uploads; old files
  are still read from where they were stored.
- **Soft delete only where history hangs off the row** (`users`, `projects`, `submission_folders`). Children are hidden
  because queries always join to a parent that is not deleted.
- **Overlap is a database constraint, not just a service check.** Two approvals for the same lecturer racing each other
  cannot both succeed; the service also takes a row lock on the lecturer (`lockLecturer`) to give a friendly error first.
- **Time.** Instants are `timestamptz` (UTC); whole days (blackouts, requested dates, project dates) are `date` in WIB,
  because "10 December" must not shift with the time zone.
- **`submission_folders.student_id` is nullable on purpose.** Individual projects (theses) give each student a private
  track; shared projects (research, competitions) leave it null and the whole team sees the folder.
- **Refresh tokens are stored hashed.** A leaked database does not leak usable sessions; reusing a rotated token revokes
  every session of that user.
