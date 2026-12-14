
# COLLABRO Database Design

## Database
PostgreSQL

## Main Tables

### 1. users
Stores registered user accounts.

- id: UUID, Primary Key
- name: VARCHAR
- email: VARCHAR, Unique
- password_hash: VARCHAR
- created_at: TIMESTAMP

### 2. teams
Stores team information.

- id: UUID, Primary Key
- name: VARCHAR
- description: TEXT
- created_by: UUID, Foreign Key -> users.id
- created_at: TIMESTAMP

### 3. team_members
Connects users to teams.

- id: UUID, Primary Key
- team_id: UUID, Foreign Key -> teams.id
- user_id: UUID, Foreign Key -> users.id
- role: VARCHAR
- joined_at: TIMESTAMP

Unique constraint: (team_id, user_id)

### 4. projects
Stores project information.

- id: UUID, Primary Key
- team_id: UUID, Foreign Key -> teams.id
- name: VARCHAR
- description: TEXT
- status: VARCHAR
- created_by: UUID, Foreign Key -> users.id
- deadline: DATE
- created_at: TIMESTAMP

### 5. project_members
Connects users to projects.

- id: UUID, Primary Key
- project_id: UUID, Foreign Key -> projects.id
- user_id: UUID, Foreign Key -> users.id
- added_at: TIMESTAMP

Unique constraint: (project_id, user_id)

### 6. tasks
Stores project tasks.

- id: UUID, Primary Key
- project_id: UUID, Foreign Key -> projects.id
- title: VARCHAR
- description: TEXT
- assigned_to: UUID, Foreign Key -> users.id
- created_by: UUID, Foreign Key -> users.id
- status: VARCHAR
- priority: VARCHAR
- due_date: DATE
- created_at: TIMESTAMP

### 7. activity_logs
Records important application activities.

- id: UUID, Primary Key
- team_id: UUID, Foreign Key -> teams.id
- project_id: UUID, Foreign Key -> projects.id
- user_id: UUID, Foreign Key -> users.id
- action: VARCHAR
- entity_type: VARCHAR
- entity_id: UUID
- created_at: TIMESTAMP

## Relationships

- One user can join multiple teams.
- One team can contain multiple users.
- One team can have multiple projects.
- One project can contain multiple members.
- One project can contain multiple tasks.
- One user can be assigned multiple tasks.
- One user can generate multiple activity records.

## Constraints

- Email addresses must be unique.
- A user cannot join the same team twice.
- A user cannot join the same project twice.
- Assigned users must belong to the relevant project.
- Access must be validated by the backend.
