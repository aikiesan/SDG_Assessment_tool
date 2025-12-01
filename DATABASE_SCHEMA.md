# Database Schema Documentation

**SDG Assessment Tool - Database Structure**

Version: 1.0.0
Last Updated: December 1, 2025
Database Type: SQLite (Development) / PostgreSQL or MySQL (Production)

---

## Table of Contents

- [Overview](#overview)
- [Entity Relationship Diagram](#entity-relationship-diagram)
- [Table Definitions](#table-definitions)
- [Relationships](#relationships)
- [Indexes](#indexes)
- [Sample Queries](#sample-queries)

---

## Overview

The SDG Assessment Tool database consists of 6 main tables designed to support:
- User authentication and management
- Architecture project tracking
- Multi-step SDG assessments
- Scoring and evaluation
- Action planning and recommendations

**Database Design Principles:**
- Normalized to 3NF (Third Normal Form)
- Foreign key constraints for referential integrity
- Indexed columns for query performance
- Timestamp tracking for audit trails
- Cascading deletes where appropriate

---

## Entity Relationship Diagram

```
┌─────────────────────┐
│      users          │
│─────────────────────│
│ PK: id              │
│     email           │
│     password_hash   │
│     name            │
│     organization    │
│     is_admin        │
│     created_at      │
└──────────┬──────────┘
           │
           │ 1:N
           │
┌──────────▼──────────┐
│     projects        │
│─────────────────────│
│ PK: id              │
│ FK: user_id         │
│     name            │
│     description     │
│     project_type    │
│     location        │
│     size_sqm        │
│     status          │
│     created_at      │
│     updated_at      │
└──────────┬──────────┘
           │
           │ 1:N
           │
┌──────────▼──────────┐         ┌─────────────────────┐
│   assessments       │         │    sdg_goals        │
│─────────────────────│         │─────────────────────│
│ PK: id              │         │ PK: id              │
│ FK: project_id      │         │     number (1-17)   │
│     version         │         │     name            │
│     status          │         │     description     │
│     completed_at    │         │     color_code      │
│     overall_score   │         └──────────┬──────────┘
│     created_at      │                    │
│     updated_at      │                    │
│     step1-5_completed│                   │
└──────────┬──────────┘                    │
           │                                │
           │ 1:N                            │
           │                                │
           ├────────────────┬───────────────┤
           │                │               │
┌──────────▼──────────┐  ┌──▼───────────────▼──┐
│    sdg_scores       │  │   sdg_actions       │
│─────────────────────│  │─────────────────────│
│ PK: id              │  │ PK: id              │
│ FK: assessment_id   │  │ FK: assessment_id   │
│ FK: sdg_id          │  │ FK: sdg_id          │
│     score (0-5)     │  │     description     │
│     notes           │  │     status          │
│     created_at      │  │     target_date     │
│     updated_at      │  │     completion_date │
└─────────────────────┘  │     created_at      │
                         │     updated_at      │
                         └─────────────────────┘
```

---

## Table Definitions

### 1. `users`

Stores user account information and authentication credentials.

| Column         | Type      | Constraints                    | Description                           |
|----------------|-----------|--------------------------------|---------------------------------------|
| id             | INTEGER   | PRIMARY KEY, AUTOINCREMENT     | Unique user identifier                |
| email          | TEXT      | UNIQUE, NOT NULL               | User email (login username)           |
| password_hash  | TEXT      | NOT NULL                       | Hashed password (PBKDF2)              |
| name           | TEXT      | NOT NULL                       | User full name                        |
| organization   | TEXT      | NULL                           | User organization/company             |
| is_admin       | INTEGER   | DEFAULT 0                      | Admin flag (0=user, 1=admin)          |
| created_at     | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP      | Account creation timestamp            |

**Indexes:**
- `UNIQUE INDEX` on `email`

**Sample Data:**
```sql
INSERT INTO users (email, password_hash, name, is_admin)
VALUES ('admin@example.com', 'hashed_password', 'Administrator', 1);
```

---

### 2. `sdg_goals`

Reference table containing the 17 UN Sustainable Development Goals.

| Column      | Type    | Constraints                    | Description                           |
|-------------|---------|--------------------------------|---------------------------------------|
| id          | INTEGER | PRIMARY KEY, AUTOINCREMENT     | Unique SDG identifier                 |
| number      | INTEGER | UNIQUE, NOT NULL               | SDG number (1-17)                     |
| name        | TEXT    | NOT NULL                       | SDG short name                        |
| description | TEXT    | NULL                           | Full SDG description                  |
| color_code  | TEXT    | NULL                           | Official UN color (hex)               |

**Indexes:**
- `UNIQUE INDEX` on `number`

**Sample Data:**
```sql
INSERT INTO sdg_goals (number, name, description, color_code) VALUES
(1, 'No Poverty', 'End poverty in all its forms everywhere', '#E5243B'),
(2, 'Zero Hunger', 'End hunger, achieve food security...', '#DDA63A'),
(13, 'Climate Action', 'Take urgent action to combat climate change', '#3F7E44');
```

**Complete Dataset:** 17 goals loaded via `init_db.py`

---

### 3. `projects`

Stores architecture project information.

| Column       | Type      | Constraints                    | Description                           |
|--------------|-----------|--------------------------------|---------------------------------------|
| id           | INTEGER   | PRIMARY KEY, AUTOINCREMENT     | Unique project identifier             |
| name         | TEXT      | NOT NULL                       | Project name/title                    |
| description  | TEXT      | NULL                           | Project description                   |
| project_type | TEXT      | NULL                           | Type (residential, commercial, etc.)  |
| location     | TEXT      | NULL                           | Project location                      |
| size_sqm     | REAL      | NULL                           | Project size in square meters         |
| status       | TEXT      | DEFAULT 'draft'                | Status (draft, active, completed)     |
| user_id      | INTEGER   | NOT NULL, FOREIGN KEY          | Owner user ID                         |
| created_at   | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP      | Creation timestamp                    |
| updated_at   | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP      | Last update timestamp                 |

**Foreign Keys:**
- `user_id` → `users(id)`

**Indexes:**
- `INDEX idx_projects_user_id` on `user_id`
- `INDEX idx_projects_status` on `status`

**Sample Data:**
```sql
INSERT INTO projects (name, description, project_type, location, size_sqm, user_id)
VALUES ('Green Office Complex', 'Sustainable office building', 'commercial', 'Berlin, Germany', 5000.0, 1);
```

---

### 4. `assessments`

Tracks SDG assessments for projects.

| Column            | Type      | Constraints                    | Description                           |
|-------------------|-----------|--------------------------------|---------------------------------------|
| id                | INTEGER   | PRIMARY KEY, AUTOINCREMENT     | Unique assessment identifier          |
| project_id        | INTEGER   | NOT NULL, FOREIGN KEY          | Associated project ID                 |
| version           | INTEGER   | DEFAULT 1                      | Assessment version number             |
| status            | TEXT      | DEFAULT 'draft'                | Status (draft, in_progress, completed)|
| completed_at      | TIMESTAMP | NULL                           | Completion timestamp                  |
| overall_score     | REAL      | NULL                           | Calculated overall score (0-5)        |
| step1_completed   | INTEGER   | DEFAULT 0                      | Step 1 completion flag                |
| step2_completed   | INTEGER   | DEFAULT 0                      | Step 2 completion flag                |
| step3_completed   | INTEGER   | DEFAULT 0                      | Step 3 completion flag                |
| step4_completed   | INTEGER   | DEFAULT 0                      | Step 4 completion flag                |
| step5_completed   | INTEGER   | DEFAULT 0                      | Step 5 completion flag                |
| created_at        | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP      | Creation timestamp                    |
| updated_at        | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP      | Last update timestamp                 |

**Foreign Keys:**
- `project_id` → `projects(id)` ON DELETE CASCADE

**Indexes:**
- `INDEX idx_assessments_project_id` on `project_id`
- `INDEX idx_assessments_status` on `status`

**Notes:**
- Multiple assessments can exist per project (versioning)
- `overall_score` calculated as average of all `sdg_scores`
- Step completion flags track user progress through workflow

---

### 5. `sdg_scores`

Stores individual SDG scores for each assessment.

| Column        | Type      | Constraints                    | Description                           |
|---------------|-----------|--------------------------------|---------------------------------------|
| id            | INTEGER   | PRIMARY KEY, AUTOINCREMENT     | Unique score identifier               |
| assessment_id | INTEGER   | NOT NULL, FOREIGN KEY          | Associated assessment ID              |
| sdg_id        | INTEGER   | NOT NULL, FOREIGN KEY          | SDG goal ID (1-17)                    |
| score         | INTEGER   | NULL                           | Score value (0-5 scale)               |
| notes         | TEXT      | NULL                           | Assessor notes/justification          |
| created_at    | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP      | Creation timestamp                    |
| updated_at    | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP      | Last update timestamp                 |

**Foreign Keys:**
- `assessment_id` → `assessments(id)` ON DELETE CASCADE
- `sdg_id` → `sdg_goals(id)`

**Indexes:**
- `INDEX idx_sdg_scores_assessment_id` on `assessment_id`
- `INDEX idx_sdg_scores_sdg_id` on `sdg_id`

**Constraints:**
- `score` should be between 0 and 5 (application-level validation)
- One score record per SDG per assessment (enforced at application level)

**Scoring Scale:**
- 0: Not Addressed
- 1: Minimally Addressed
- 2: Partially Addressed
- 3: Adequately Addressed
- 4: Strongly Addressed
- 5: Exemplary Performance

---

### 6. `sdg_actions`

Stores action items and recommendations for SDG implementation.

| Column          | Type      | Constraints                    | Description                           |
|-----------------|-----------|--------------------------------|---------------------------------------|
| id              | INTEGER   | PRIMARY KEY, AUTOINCREMENT     | Unique action identifier              |
| assessment_id   | INTEGER   | NOT NULL, FOREIGN KEY          | Associated assessment ID              |
| sdg_id          | INTEGER   | NOT NULL, FOREIGN KEY          | Related SDG goal ID                   |
| description     | TEXT      | NOT NULL                       | Action description                    |
| status          | TEXT      | DEFAULT 'planned'              | Status (planned, in_progress, completed) |
| target_date     | DATE      | NULL                           | Target completion date                |
| completion_date | DATE      | NULL                           | Actual completion date                |
| created_at      | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP      | Creation timestamp                    |
| updated_at      | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP      | Last update timestamp                 |

**Foreign Keys:**
- `assessment_id` → `assessments(id)` ON DELETE CASCADE
- `sdg_id` → `sdg_goals(id)`

**Indexes:**
- `INDEX idx_sdg_actions_assessment_id` on `assessment_id`
- `INDEX idx_sdg_actions_sdg_id` on `sdg_id`
- `INDEX idx_sdg_actions_status` on `status`

---

### 7. `sdg_criteria` (Optional - Future Enhancement)

Pre-defined evaluation criteria for each SDG.

| Column      | Type    | Constraints                    | Description                           |
|-------------|---------|--------------------------------|---------------------------------------|
| id          | INTEGER | PRIMARY KEY, AUTOINCREMENT     | Unique criterion identifier           |
| sdg_id      | INTEGER | NOT NULL, FOREIGN KEY          | Related SDG goal ID                   |
| name        | TEXT    | NOT NULL                       | Criterion name                        |
| description | TEXT    | NULL                           | Detailed description                  |
| weight      | REAL    | DEFAULT 1.0                    | Weighting factor for scoring          |

**Foreign Keys:**
- `sdg_id` → `sdg_goals(id)`

---

## Relationships

### User → Projects (One-to-Many)
- One user can create multiple projects
- Each project belongs to one user
- Cascade: When user is deleted, projects can be transferred or deleted (application logic)

### Project → Assessments (One-to-Many)
- One project can have multiple assessments (versions)
- Each assessment belongs to one project
- Cascade: When project is deleted, assessments are deleted

### Assessment → SDG Scores (One-to-Many)
- One assessment has scores for up to 17 SDGs
- Each score belongs to one assessment
- Cascade: When assessment is deleted, scores are deleted

### Assessment → SDG Actions (One-to-Many)
- One assessment can have multiple action items
- Each action belongs to one assessment
- Cascade: When assessment is deleted, actions are deleted

### SDG Goals → Scores (One-to-Many)
- One SDG can be scored in multiple assessments
- Each score references one SDG
- No cascade: SDG goals are reference data

### SDG Goals → Actions (One-to-Many)
- One SDG can have multiple actions across assessments
- Each action relates to one SDG
- No cascade: SDG goals are reference data

---

## Indexes

### Performance Optimization Indexes

```sql
-- User lookups
CREATE INDEX idx_users_email ON users(email);

-- Project queries
CREATE INDEX idx_projects_user_id ON projects(user_id);
CREATE INDEX idx_projects_status ON projects(status);

-- Assessment queries
CREATE INDEX idx_assessments_project_id ON assessments(project_id);
CREATE INDEX idx_assessments_status ON assessments(status);

-- Score lookups
CREATE INDEX idx_sdg_scores_assessment_id ON sdg_scores(assessment_id);
CREATE INDEX idx_sdg_scores_sdg_id ON sdg_scores(sdg_id);

-- Action tracking
CREATE INDEX idx_sdg_actions_assessment_id ON sdg_actions(assessment_id);
CREATE INDEX idx_sdg_actions_sdg_id ON sdg_actions(sdg_id);
CREATE INDEX idx_sdg_actions_status ON sdg_actions(status);
```

---

## Sample Queries

### Get all projects for a user with assessment counts

```sql
SELECT
    p.*,
    COUNT(a.id) as assessment_count,
    MAX(a.updated_at) as last_assessment_date
FROM projects p
LEFT JOIN assessments a ON p.id = a.project_id
WHERE p.user_id = ?
GROUP BY p.id
ORDER BY p.updated_at DESC;
```

### Get assessment with all SDG scores

```sql
SELECT
    a.*,
    sg.number as sdg_number,
    sg.name as sdg_name,
    ss.score,
    ss.notes
FROM assessments a
LEFT JOIN sdg_scores ss ON a.id = ss.assessment_id
LEFT JOIN sdg_goals sg ON ss.sdg_id = sg.id
WHERE a.id = ?
ORDER BY sg.number;
```

### Calculate overall assessment score

```sql
SELECT
    AVG(score) as overall_score
FROM sdg_scores
WHERE assessment_id = ?
AND score IS NOT NULL;
```

### Get projects with high sustainability scores

```sql
SELECT
    p.name,
    p.location,
    a.overall_score
FROM projects p
JOIN assessments a ON p.id = a.project_id
WHERE a.status = 'completed'
AND a.overall_score >= 4.0
ORDER BY a.overall_score DESC;
```

### Get action items by status

```sql
SELECT
    sa.*,
    sg.name as sdg_name,
    p.name as project_name
FROM sdg_actions sa
JOIN sdg_goals sg ON sa.sdg_id = sg.id
JOIN assessments a ON sa.assessment_id = a.id
JOIN projects p ON a.project_id = p.id
WHERE sa.status = 'planned'
AND sa.target_date < DATE('now', '+30 days')
ORDER BY sa.target_date;
```

### Get SDG performance summary across all projects

```sql
SELECT
    sg.number,
    sg.name,
    COUNT(ss.id) as times_assessed,
    AVG(ss.score) as average_score,
    MIN(ss.score) as min_score,
    MAX(ss.score) as max_score
FROM sdg_goals sg
LEFT JOIN sdg_scores ss ON sg.id = ss.sdg_id
GROUP BY sg.id
ORDER BY sg.number;
```

---

## Database Migration Notes

### From SQLite to PostgreSQL

```sql
-- PostgreSQL-specific changes:

-- 1. Change AUTOINCREMENT to SERIAL
ALTER TABLE users
    ALTER COLUMN id SET DATA TYPE SERIAL;

-- 2. Add explicit CASCADE rules
ALTER TABLE projects
    DROP CONSTRAINT projects_user_id_fkey,
    ADD CONSTRAINT projects_user_id_fkey
        FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE;

-- 3. Use proper TIMESTAMP WITH TIME ZONE
ALTER TABLE users
    ALTER COLUMN created_at TYPE TIMESTAMP WITH TIME ZONE;
```

### From SQLite to MySQL

```sql
-- MySQL-specific changes:

-- 1. Change INTEGER AUTOINCREMENT to INT AUTO_INCREMENT
ALTER TABLE users
    MODIFY id INT AUTO_INCREMENT;

-- 2. Define storage engine
ALTER TABLE users ENGINE=InnoDB;

-- 3. Use DATETIME instead of TIMESTAMP
ALTER TABLE users
    MODIFY created_at DATETIME DEFAULT CURRENT_TIMESTAMP;
```

---

## Data Integrity Rules

### Application-Level Validation

1. **Email Uniqueness**: Enforce unique emails at application level
2. **Score Range**: Validate scores are between 0-5
3. **Required Fields**: Enforce NOT NULL constraints
4. **Circular References**: Prevent circular project-assessment relationships
5. **Status Transitions**: Validate state machine for project/assessment status
6. **Date Logic**: Ensure completion_date >= target_date

### Database-Level Constraints

1. **Foreign Keys**: Enforced at database level
2. **NOT NULL**: Enforced at database level
3. **UNIQUE**: Enforced at database level
4. **Cascading Deletes**: Handled by foreign key constraints

---

## Backup and Maintenance

### Regular Maintenance Tasks

```sql
-- Vacuum database (SQLite)
VACUUM;

-- Analyze for query optimization (PostgreSQL)
ANALYZE;

-- Check for orphaned records
SELECT COUNT(*) FROM sdg_scores
WHERE assessment_id NOT IN (SELECT id FROM assessments);
```

### Backup Recommendations

- **Development**: SQLite file backup daily
- **Production**: PostgreSQL pg_dump nightly
- **Retention**: Keep 30 days of backups
- **Testing**: Test restore monthly

---

**Document Version:** 1.0.0
**Last Updated:** December 1, 2025
**Maintained by:** SDG Assessment Tool Team
