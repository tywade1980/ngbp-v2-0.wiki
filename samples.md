┌─────────────────────────────────────┐
│        🎤 Listening...              │
├─────────────────────────────────────┤
│                                     │
│         ◉ ◉ ◉ ◉ ◉                   │
│                                     │
│ "Schedule concrete pour for         │
│ Tuesday morning at Oak Street"      │
│                                     │
│ ✓ Understood: Create task           │
│   - Task: Concrete pour             │
│   - Date: Tuesday 9 AM              │
│   - Project: Oak Street Kitchen     │
│                                     │
│ [Confirm] [Edit] [Cancel]           │
└─────────────────────────────────────┘CREATE TABLE projects (
    id TEXT PRIMARY KEY,
    name TEXT NOT NULL,
    client_id TEXT,
    address TEXT,
    project_type TEXT,
    status TEXT,
    start_date INTEGER,
    end_date INTEGER,
    budget REAL,
    actual_cost REAL,
    completion_percentage REAL,
    created_at INTEGER,
    updated_at INTEGER
);CREATE TABLE projects (
    id TEXT PRIMARY KEY,
    name TEXT NOT NULL,
    client_id TEXT,
    address TEXT,
    project_type TEXT,
    status TEXT,
    start_date INTEGER,
    end_date INTEGER,
    budget REAL,
    actual_cost REAL,
    completion_percentage REAL,
    created_at INTEGER,
    updated_at INTEGER
);