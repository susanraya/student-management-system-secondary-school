# Data Model

<!-- sdlc:auto:start entities -->
### staff_users

| Field | Type | PK | FK | Nullable |
|---|---|---|---|---|
| id | uuid | True | — | False |
| name | varchar | False | — | False |
| email | citext | False | — | False |
| role | varchar | False | — | False |
| password_hash | varchar | False | — | True |
| is_active | boolean | False | — | False |
| password_setup_token | varchar | False | — | True |
| created_at | timestamptz | False | — | False |

### sessions

| Field | Type | PK | FK | Nullable |
|---|---|---|---|---|
| id | uuid | True | — | False |
| user_id | uuid | False | staff_users.id | False |
| token_hash | varchar | False | — | False |
| created_at | timestamptz | False | — | False |
| expires_at | timestamptz | False | — | False |
| revoked_at | timestamptz | False | — | True |

### students

| Field | Type | PK | FK | Nullable |
|---|---|---|---|---|
| id | uuid | True | — | False |
| first_name | varchar | False | — | False |
| last_name | varchar | False | — | False |
| date_of_birth | date | False | — | False |
| year_group | varchar | False | — | False |
| contact_email | varchar | False | — | True |
| contact_phone | varchar | False | — | True |
| address | text | False | — | True |
| created_at | timestamptz | False | — | False |

### subjects

| Field | Type | PK | FK | Nullable |
|---|---|---|---|---|
| id | uuid | True | — | False |
| name | varchar | False | — | False |

### teachers

| Field | Type | PK | FK | Nullable |
|---|---|---|---|---|
| id | uuid | True | — | False |
| name | varchar | False | — | False |

### rooms

| Field | Type | PK | FK | Nullable |
|---|---|---|---|---|
| id | uuid | True | — | False |
| name | varchar | False | — | False |

### periods

| Field | Type | PK | FK | Nullable |
|---|---|---|---|---|
| id | uuid | True | — | False |
| day_of_week | int | False | — | False |
| label | varchar | False | — | False |
| start_time | time | False | — | False |
| end_time | time | False | — | False |

### classes

| Field | Type | PK | FK | Nullable |
|---|---|---|---|---|
| id | uuid | True | — | False |
| name | varchar | False | — | False |
| year_group | varchar | False | — | False |

### enrollments

| Field | Type | PK | FK | Nullable |
|---|---|---|---|---|
| id | uuid | True | — | False |
| student_id | uuid | False | students.id | False |
| class_id | uuid | False | classes.id | False |
| created_at | timestamptz | False | — | False |

### timetable_lessons

| Field | Type | PK | FK | Nullable |
|---|---|---|---|---|
| id | uuid | True | — | False |
| class_id | uuid | False | classes.id | False |
| period_id | uuid | False | periods.id | False |
| subject_id | uuid | False | subjects.id | False |
| teacher_id | uuid | False | teachers.id | False |
| room_id | uuid | False | rooms.id | False |

### attendance_sessions

| Field | Type | PK | FK | Nullable |
|---|---|---|---|---|
| id | uuid | True | — | False |
| lesson_id | uuid | False | timetable_lessons.id | False |
| session_date | date | False | — | False |
| created_at | timestamptz | False | — | False |

### attendance_records

| Field | Type | PK | FK | Nullable |
|---|---|---|---|---|
| id | uuid | True | — | False |
| attendance_session_id | uuid | False | attendance_sessions.id | False |
| student_id | uuid | False | students.id | False |
| status | varchar | False | — | False |

### terms

| Field | Type | PK | FK | Nullable |
|---|---|---|---|---|
| id | uuid | True | — | False |
| name | varchar | False | — | False |
| start_date | date | False | — | False |
| end_date | date | False | — | False |

### grading_schemes

| Field | Type | PK | FK | Nullable |
|---|---|---|---|---|
| id | uuid | True | — | False |
| name | varchar | False | — | False |
| allowed_values | jsonb | False | — | False |
| is_active | boolean | False | — | False |
| updated_at | timestamptz | False | — | False |

### grades

| Field | Type | PK | FK | Nullable |
|---|---|---|---|---|
| id | uuid | True | — | False |
| student_id | uuid | False | students.id | False |
| subject_id | uuid | False | subjects.id | False |
| term_id | uuid | False | terms.id | False |
| value | varchar | False | — | False |
| updated_at | timestamptz | False | — | False |
<!-- sdlc:auto:end entities -->

<!-- sdlc:auto:start relationships -->
| Source | Target | Type |
|---|---|---|
| staff_users | sessions | one-to-many |
| students | enrollments | one-to-many |
| classes | enrollments | one-to-many |
| classes | timetable_lessons | one-to-many |
| periods | timetable_lessons | one-to-many |
| subjects | timetable_lessons | one-to-many |
| teachers | timetable_lessons | one-to-many |
| rooms | timetable_lessons | one-to-many |
| timetable_lessons | attendance_sessions | one-to-many |
| attendance_sessions | attendance_records | one-to-many |
| students | attendance_records | one-to-many |
| students | grades | one-to-many |
| subjects | grades | one-to-many |
| terms | grades | one-to-many |
<!-- sdlc:auto:end relationships -->

<!-- sdlc:auto:start er-diagram -->
```mermaid
erDiagram
  staff_users {
    uuid id PK
    varchar name
    citext email
    varchar role
    varchar password_hash
    boolean is_active
    varchar password_setup_token
    timestamptz created_at
  }
  sessions {
    uuid id PK
    uuid user_id FK
    varchar token_hash
    timestamptz created_at
    timestamptz expires_at
    timestamptz revoked_at
  }
  students {
    uuid id PK
    varchar first_name
    varchar last_name
    date date_of_birth
    varchar year_group
    varchar contact_email
    varchar contact_phone
    text address
    timestamptz created_at
  }
  subjects {
    uuid id PK
    varchar name
  }
  teachers {
    uuid id PK
    varchar name
  }
  rooms {
    uuid id PK
    varchar name
  }
  periods {
    uuid id PK
    int day_of_week
    varchar label
    time start_time
    time end_time
  }
  classes {
    uuid id PK
    varchar name
    varchar year_group
  }
  enrollments {
    uuid id PK
    uuid student_id FK
    uuid class_id FK
    timestamptz created_at
  }
  timetable_lessons {
    uuid id PK
    uuid class_id FK
    uuid period_id FK
    uuid subject_id FK
    uuid teacher_id FK
    uuid room_id FK
  }
  attendance_sessions {
    uuid id PK
    uuid lesson_id FK
    date session_date
    timestamptz created_at
  }
  attendance_records {
    uuid id PK
    uuid attendance_session_id FK
    uuid student_id FK
    varchar status
  }
  terms {
    uuid id PK
    varchar name
    date start_date
    date end_date
  }
  grading_schemes {
    uuid id PK
    varchar name
    jsonb allowed_values
    boolean is_active
    timestamptz updated_at
  }
  grades {
    uuid id PK
    uuid student_id FK
    uuid subject_id FK
    uuid term_id FK
    varchar value
    timestamptz updated_at
  }
  staff_users ||--o{ sessions : "one-to-many"
  students ||--o{ enrollments : "one-to-many"
  classes ||--o{ enrollments : "one-to-many"
  classes ||--o{ timetable_lessons : "one-to-many"
  periods ||--o{ timetable_lessons : "one-to-many"
  subjects ||--o{ timetable_lessons : "one-to-many"
  teachers ||--o{ timetable_lessons : "one-to-many"
  rooms ||--o{ timetable_lessons : "one-to-many"
  timetable_lessons ||--o{ attendance_sessions : "one-to-many"
  attendance_sessions ||--o{ attendance_records : "one-to-many"
  students ||--o{ attendance_records : "one-to-many"
  students ||--o{ grades : "one-to-many"
  subjects ||--o{ grades : "one-to-many"
  terms ||--o{ grades : "one-to-many"
```
<!-- sdlc:auto:end er-diagram -->
