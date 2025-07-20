# Database Schema & Purpose

This document describes how we use the database in Availably, the core tables for v1, and considerations for future extensions.

---

## 1. Database Role & Purpose

Our database will:

- **Persist Sessions**  
  Store each “availability poll” created by a host.

- **Store Participants**  
  Track invitees via unguessable link tokens (no signup required).

- **Record Availabilities**  
  Keep one row per participant per date, marking free or busy.

- **Aggregate Free Dates**  
  Query the data to find dates when *all* participants are free.

> _Future v2+_:  
> - Manage real user accounts & authentication  
> - Capture recurring availability patterns (e.g. “every Monday”)  
> - Integrate with external calendars (Google/Outlook)  

---

## 2. Core Tables

### 2.1 sessions
Columns  
- `id` (UUID, PK) – Unique session identifier  
- `name` (TEXT) – Human-readable label (e.g. “Weekend Hike”)  
- `created_at` (TIMESTAMPTZ) – When the session was created  
- _Optional_: `expires_at` (TIMESTAMPTZ) – Auto-archive old sessions  

**Purpose**  
Represents one availability coordination event. Hosts create a session row and share its `id`.

---

### 2.2 participants
Columns  
- `id` (UUID, PK) – Unique participant record  
- `session_id` (UUID, FK→sessions.id) – Which session they belong to  
- `link_token` (TEXT, UNIQUE) – Unguessable string for join-by-link access  
- _Optional_: `display_name` (TEXT) – E.g. “Alice”  

**Purpose**  
Each invitee (or the host) is a “participant”. They use `link_token` to register and later toggle availability.

---

### 2.3 availabilities
Columns  
- `participant_id` (UUID, PK part 1, FK→participants.id)  
- `date` (DATE, PK part 2) – The calendar day  
- `is_free` (BOOLEAN) – `true` if free, `false` if busy  

**Purpose**  
Records one availability choice per participant per date. Composite primary key prevents duplicate entries.  

---

## 3. Example Data Flow

1. **Create Session** → insert a row into `sessions`.  
2. **Generate Links** → insert rows into `participants` with `link_token`.  
3. **Register Participant** → lookup by `link_token`.  
4. **Toggle Availability** → upsert row in `availabilities`.  
5. **Get Mutual Free Dates** → query `availabilities` grouped by date where all participants are free.

---

## 4. Future Extension Tables

### users
- Store real user accounts (`id`, `email`, `password_hash`, etc.)  
- Link `participants` to `users` when adding authentication.

### recurrence_rules
- Capture patterns like “every Monday” or “weekends” without listing every date.

### calendar_integrations
- Store OAuth tokens or credentials for Google/Outlook sync per user.

---

_By keeping our v1 model focused on these three tables, we cover the core availability use cases with room to evolve._