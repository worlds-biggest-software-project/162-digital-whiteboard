# Data Model Suggestion 2: Event-Sourced / CRDT-First

> Project: Digital Whiteboard · Created: 2026-05-20

## Philosophy

This model treats the immutable event log as the single source of truth. Every user action — creating a shape, moving a sticky note, drawing a stroke, changing a color — is captured as an event record with a full payload. The current board state is materialized from these events, either on demand or via continuously-updated materialized views. This is fundamentally how collaborative whiteboard synchronization actually works: Yjs CRDTs produce a stream of operations that are applied in causal order, and the "current state" is simply the result of replaying all operations.

Rather than fighting the impedance mismatch between CRDT operations and relational tables, this model embraces it. The event store IS the database. Materialized read models are projections optimized for specific query patterns (rendering a board, searching across boards, analytics). This aligns with how Figma actually works internally: clients send operations over WebSockets, the server applies them in order, and persistence is a journal of those operations plus periodic checkpoints.

The event-sourced approach excels at audit trails (every change is recorded with who/when/what), time-travel (reconstruct any board at any point in time), undo/redo (reverse events in user-scoped order), branching ("what-if" scenarios by forking the event stream), and AI analytics (train models on the full history of how teams collaborate).

**Best for:** Products where full audit trails, time-travel, undo/redo, and AI-powered collaboration analytics are core differentiators.

**Trade-offs:**
- (+) Complete, immutable audit trail by design — not bolted on
- (+) Time-travel: reconstruct any board state at any timestamp
- (+) Natural undo/redo: reverse events per user or globally
- (+) Branching and "what-if" scenarios via event stream forks
- (+) Rich data for AI analytics (collaboration patterns, heatmaps, productivity insights)
- (+) CRDT operations map directly to events; no impedance mismatch
- (-) Read queries require materialization; more complex query patterns
- (-) Event store grows indefinitely; requires compaction/snapshotting strategy
- (-) Eventual consistency for read models; stale reads possible during high-write bursts
- (-) More infrastructure complexity (event store + materialized views + snapshot management)
- (-) Harder to reason about "current state" when debugging

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| CRDT (Yjs/Automerge) | Events are CRDT operations; the event store is the CRDT persistence layer |
| Figma multiplayer model | Property-level last-writer-wins with server-authoritative ordering informs the conflict resolution strategy |
| Excalidraw versioning | Element `version` and `versionNonce` fields map to event sequence numbers |
| RFC 6455 (WebSocket) | Events are transmitted over WebSocket connections in real-time |
| ISO/IEC 27001 | Immutable event log inherently satisfies audit trail requirements |
| tldraw TLStore | Reactive store with diff-based updates aligns with the event projection model |
| OCSF (Open Cybersecurity Schema Framework) | Structured event schema with actor, action, target, outcome pattern |

---

## Event Store

```sql
-- ============================================================
-- EVENT STORE — Single source of truth
-- ============================================================
-- Every mutation to every board is captured as an event.
-- Events are immutable and append-only.
-- The current state of any board is computed by replaying its events
-- from the last snapshot forward.

CREATE TABLE board_events (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    board_id        UUID NOT NULL,
    page_id         UUID,  -- NULL for board-level events
    sequence_num    BIGINT NOT NULL,  -- monotonically increasing per board
    -- Event classification
    event_type      VARCHAR(50) NOT NULL,
    -- Actor
    actor_id        UUID NOT NULL,  -- user who caused this event
    actor_type      VARCHAR(20) NOT NULL DEFAULT 'user',  -- user, system, ai
    -- Target element
    element_id      UUID,  -- NULL for board/page-level events
    -- Event payload — the complete operation data
    payload         JSONB NOT NULL,
    -- CRDT metadata
    crdt_client_id  VARCHAR(100),  -- Yjs client ID
    crdt_clock      BIGINT,  -- logical clock value
    -- Causality
    parent_event_id UUID,  -- for undo: references the event being undone
    -- Timestamp
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),

    UNIQUE (board_id, sequence_num)
);

-- Primary query path: replay events for a board from a sequence number
CREATE INDEX idx_events_board_seq ON board_events(board_id, sequence_num);
-- Find events for a specific element (for element history)
CREATE INDEX idx_events_element ON board_events(element_id, created_at) WHERE element_id IS NOT NULL;
-- Find events by actor (for undo, activity feeds)
CREATE INDEX idx_events_actor ON board_events(actor_id, created_at);
-- Find events by type (for analytics)
CREATE INDEX idx_events_type ON board_events(board_id, event_type, created_at);
-- Time-based partitioning support
CREATE INDEX idx_events_time ON board_events(created_at);

-- ============================================================
-- EVENT TYPES AND PAYLOAD EXAMPLES
-- ============================================================
--
-- event_type: 'element.created'
-- payload: {
--   "type": "shape",
--   "shape_type": "rectangle",
--   "x": 100, "y": 200, "width": 300, "height": 150,
--   "fill_color": "#4A90D9", "stroke_color": "#2C3E50",
--   "stroke_width": 2, "text_content": "User Service"
-- }
--
-- event_type: 'element.moved'
-- payload: {
--   "from": {"x": 100, "y": 200},
--   "to": {"x": 250, "y": 350}
-- }
--
-- event_type: 'element.property_changed'
-- payload: {
--   "property": "fill_color",
--   "from": "#4A90D9",
--   "to": "#E74C3C"
-- }
--
-- event_type: 'element.deleted'
-- payload: {
--   "snapshot": { ... full element state at time of deletion ... }
-- }
--
-- event_type: 'connector.created'
-- payload: {
--   "start_element_id": "uuid-1",
--   "end_element_id": "uuid-2",
--   "line_type": "curved",
--   "end_cap": "arrow",
--   "caption": "REST API"
-- }
--
-- event_type: 'element.batch_moved'
-- payload: {
--   "element_ids": ["uuid-1", "uuid-2", "uuid-3"],
--   "delta_x": 50, "delta_y": -30
-- }
--
-- event_type: 'ai.generation_completed'
-- payload: {
--   "prompt": "Create an ERD for a user management system",
--   "llm_provider": "anthropic",
--   "llm_model": "claude-sonnet-4-20250514",
--   "elements_created": ["uuid-a", "uuid-b", "uuid-c"],
--   "token_count": 2400, "duration_ms": 3200
-- }
--
-- event_type: 'comment.added'
-- payload: {
--   "comment_id": "uuid-comment",
--   "content": "Should this be async?",
--   "pin_x": 450, "pin_y": 300
-- }
--
-- event_type: 'board.settings_changed'
-- payload: {
--   "property": "background_color",
--   "from": "#FFFFFF", "to": "#1A1A2E"
-- }
```

## Snapshots (Compaction)

```sql
-- ============================================================
-- SNAPSHOTS — Periodic compaction of event streams
-- ============================================================
-- Snapshots capture the full materialized state of a board at a point
-- in time so that event replay doesn't have to start from event #1.
-- Snapshots are created periodically (every N events or every M minutes)
-- and when a board is explicitly saved/exported.

CREATE TABLE board_snapshots (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    board_id        UUID NOT NULL,
    sequence_num    BIGINT NOT NULL,  -- the event sequence_num this snapshot includes up to
    -- Full board state as JSONB
    board_state     JSONB NOT NULL,
    -- Example board_state structure:
    -- {
    --   "name": "Architecture Diagram",
    --   "background_color": "#FFFFFF",
    --   "pages": [{
    --     "id": "uuid-page", "name": "Page 1",
    --     "elements": [{
    --       "id": "uuid-1", "type": "shape", "shape_type": "rectangle",
    --       "x": 250, "y": 350, "width": 300, "height": 150,
    --       "fill_color": "#E74C3C", "stroke_color": "#2C3E50",
    --       "text_content": "User Service", "z_index": 1
    --     }, ...]
    --   }]
    -- }
    compressed      BOOLEAN NOT NULL DEFAULT false,  -- whether board_state is gzip-compressed
    size_bytes      INTEGER,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Find the latest snapshot for a board
CREATE INDEX idx_snapshots_board ON board_snapshots(board_id, sequence_num DESC);
```

## Materialized Read Models

```sql
-- ============================================================
-- MATERIALIZED READ MODELS
-- ============================================================
-- These tables are projections of the event store, optimized for
-- specific query patterns. They are rebuilt from events and can
-- be dropped and recreated at any time.

-- Current board state (denormalized for fast rendering)
CREATE TABLE mv_boards (
    board_id        UUID PRIMARY KEY,
    workspace_id    UUID NOT NULL,
    name            VARCHAR(255) NOT NULL,
    description     TEXT,
    thumbnail_url   TEXT,
    background_color VARCHAR(9) DEFAULT '#FFFFFF',
    element_count   INTEGER NOT NULL DEFAULT 0,
    last_event_seq  BIGINT NOT NULL DEFAULT 0,
    created_by      UUID NOT NULL,
    last_edited_by  UUID,
    last_edited_at  TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL,
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Current element state (denormalized; rebuilt from events)
CREATE TABLE mv_elements (
    element_id      UUID PRIMARY KEY,
    board_id        UUID NOT NULL,
    page_id         UUID NOT NULL,
    element_type    VARCHAR(30) NOT NULL,
    -- All properties stored as JSONB for flexibility
    properties      JSONB NOT NULL,
    -- Spatial (denormalized for spatial queries)
    x               DOUBLE PRECISION NOT NULL,
    y               DOUBLE PRECISION NOT NULL,
    width           DOUBLE PRECISION,
    height          DOUBLE PRECISION,
    z_index         INTEGER NOT NULL DEFAULT 0,
    -- Metadata
    created_by      UUID NOT NULL,
    last_edited_by  UUID,
    created_at      TIMESTAMPTZ NOT NULL,
    updated_at      TIMESTAMPTZ NOT NULL
);

CREATE INDEX idx_mv_elements_board ON mv_elements(board_id, page_id);
CREATE INDEX idx_mv_elements_type ON mv_elements(board_id, element_type);
-- Spatial index for viewport queries ("which elements are visible?")
CREATE INDEX idx_mv_elements_spatial ON mv_elements(board_id, page_id)
    INCLUDE (x, y, width, height);

-- Connector index (for graph queries)
CREATE TABLE mv_connections (
    connector_id    UUID PRIMARY KEY,
    board_id        UUID NOT NULL,
    start_element_id UUID,
    end_element_id  UUID,
    caption         TEXT,
    created_at      TIMESTAMPTZ NOT NULL
);

CREATE INDEX idx_mv_connections_start ON mv_connections(start_element_id);
CREATE INDEX idx_mv_connections_end ON mv_connections(end_element_id);

-- Search index (for full-text search across boards)
CREATE TABLE mv_search_index (
    element_id      UUID PRIMARY KEY,
    board_id        UUID NOT NULL,
    workspace_id    UUID NOT NULL,
    content         TEXT NOT NULL,
    search_vector   TSVECTOR GENERATED ALWAYS AS (to_tsvector('english', content)) STORED,
    element_type    VARCHAR(30) NOT NULL,
    updated_at      TIMESTAMPTZ NOT NULL
);

CREATE INDEX idx_mv_search_fts ON mv_search_index USING GIN(search_vector);
CREATE INDEX idx_mv_search_board ON mv_search_index(board_id);
CREATE INDEX idx_mv_search_workspace ON mv_search_index(workspace_id);
```

## Organization & Access Control

```sql
-- ============================================================
-- ORGANIZATION & ACCESS CONTROL
-- ============================================================
-- These are NOT event-sourced; they are standard relational tables
-- for user management, permissions, and organization structure.
-- Auth changes are still logged as events in the audit stream.

CREATE TABLE organizations (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            VARCHAR(255) NOT NULL,
    slug            VARCHAR(100) NOT NULL UNIQUE,
    plan            VARCHAR(50) NOT NULL DEFAULT 'free',
    settings        JSONB NOT NULL DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE users (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email           VARCHAR(255) NOT NULL UNIQUE,
    display_name    VARCHAR(255) NOT NULL,
    avatar_url      TEXT,
    auth_provider   VARCHAR(50) NOT NULL DEFAULT 'email',
    password_hash   TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE organization_members (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
    user_id         UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    role            VARCHAR(50) NOT NULL DEFAULT 'member',
    joined_at       TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (organization_id, user_id)
);

CREATE TABLE workspaces (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
    name            VARCHAR(255) NOT NULL,
    visibility      VARCHAR(20) NOT NULL DEFAULT 'private',
    created_by      UUID NOT NULL REFERENCES users(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE board_access (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    board_id        UUID NOT NULL,  -- references mv_boards or the board concept
    grantee_type    VARCHAR(20) NOT NULL,
    grantee_id      UUID,
    permission      VARCHAR(20) NOT NULL DEFAULT 'view',
    share_token     VARCHAR(64) UNIQUE,
    expires_at      TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_board_access_board ON board_access(board_id);
CREATE INDEX idx_board_access_token ON board_access(share_token) WHERE share_token IS NOT NULL;
```

## Event Stream Branches (Time-Travel & What-If)

```sql
-- ============================================================
-- BRANCHES — Time-travel and "what-if" scenarios
-- ============================================================
-- A branch is a fork of a board's event stream at a specific point.
-- The branch has its own event sequence continuing from the fork point.

CREATE TABLE board_branches (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    board_id        UUID NOT NULL,
    parent_branch_id UUID REFERENCES board_branches(id),  -- NULL = main branch
    name            VARCHAR(255) NOT NULL,
    fork_sequence_num BIGINT NOT NULL,  -- event number where this branch diverged
    status          VARCHAR(20) NOT NULL DEFAULT 'active',  -- active, merged, abandoned
    created_by      UUID NOT NULL REFERENCES users(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Branch events use the same board_events table with an additional branch column
-- ALTER TABLE board_events ADD COLUMN branch_id UUID REFERENCES board_branches(id);
-- For simplicity, branch events can be stored in a separate table:
CREATE TABLE branch_events (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    branch_id       UUID NOT NULL REFERENCES board_branches(id) ON DELETE CASCADE,
    board_id        UUID NOT NULL,
    sequence_num    BIGINT NOT NULL,
    event_type      VARCHAR(50) NOT NULL,
    actor_id        UUID NOT NULL,
    element_id      UUID,
    payload         JSONB NOT NULL,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (branch_id, sequence_num)
);

CREATE INDEX idx_branch_events_branch ON branch_events(branch_id, sequence_num);
```

## Undo/Redo Stack

```sql
-- ============================================================
-- UNDO/REDO — Per-user operation stack
-- ============================================================
-- Each user maintains their own undo stack within a board session.
-- Undo creates a compensating event; redo replays the original.

CREATE TABLE undo_stack (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    board_id        UUID NOT NULL,
    user_id         UUID NOT NULL REFERENCES users(id),
    event_id        UUID NOT NULL,  -- references board_events.id
    compensating_event JSONB NOT NULL,  -- the inverse operation
    position        INTEGER NOT NULL,  -- stack position (0 = most recent)
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_undo_board_user ON undo_stack(board_id, user_id, position);
```

---

## Example Queries

### Reconstruct board state at a specific time

```sql
-- Get the latest snapshot before the target time, then replay events after it
WITH latest_snapshot AS (
    SELECT board_state, sequence_num
    FROM board_snapshots
    WHERE board_id = $1
      AND created_at <= $2  -- target timestamp
    ORDER BY sequence_num DESC
    LIMIT 1
),
subsequent_events AS (
    SELECT payload, event_type, element_id, sequence_num
    FROM board_events
    WHERE board_id = $1
      AND sequence_num > (SELECT sequence_num FROM latest_snapshot)
      AND created_at <= $2
    ORDER BY sequence_num
)
SELECT * FROM latest_snapshot, subsequent_events;
-- Application code replays subsequent_events on top of the snapshot
```

### Get element change history

```sql
SELECT
    e.event_type,
    e.payload,
    u.display_name AS actor,
    e.created_at
FROM board_events e
JOIN users u ON u.id = e.actor_id
WHERE e.element_id = $1
ORDER BY e.sequence_num;
```

### Collaboration analytics: who contributed what

```sql
SELECT
    u.display_name,
    e.event_type,
    COUNT(*) AS event_count,
    MIN(e.created_at) AS first_action,
    MAX(e.created_at) AS last_action
FROM board_events e
JOIN users u ON u.id = e.actor_id
WHERE e.board_id = $1
GROUP BY u.display_name, e.event_type
ORDER BY event_count DESC;
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Event Store | 2 | board_events, board_snapshots |
| Materialized Views | 4 | mv_boards, mv_elements, mv_connections, mv_search_index |
| Organization & Auth | 5 | organizations, users, organization_members, workspaces, board_access |
| Branching | 2 | board_branches, branch_events |
| Undo/Redo | 1 | undo_stack |
| **Total** | **14** | Plus comments/templates/integrations from the relational layer as needed |

---

## Key Design Decisions

1. **Events are the source of truth, not tables.** The `board_events` table is append-only and immutable. Current state is always a projection. This eliminates the need for a separate audit log — the event store IS the audit log.

2. **Snapshots for performance.** Without snapshots, loading a board with 50,000 events would be prohibitively slow. Snapshots are taken every ~500 events or every 5 minutes of activity, allowing event replay to start from the nearest snapshot.

3. **Materialized views are disposable.** The `mv_*` tables can be dropped and rebuilt from the event store at any time. This means schema changes to read models don't require data migrations — just rebuild the projection.

4. **Organization/auth tables are NOT event-sourced.** User management and permissions don't benefit from event sourcing. They use standard relational tables with foreign keys. Only board content is event-sourced.

5. **Branch events in a separate table.** Branching is modeled by forking the event stream. Branch events share the same schema as main events but are stored separately to avoid contaminating the main event index.

6. **Per-user undo stacks.** In collaborative editing, undo is per-user (you undo YOUR actions, not everyone's). The undo_stack table stores compensating events keyed by user and board, following CRDT undo research.

7. **CRDT metadata on events.** Each event carries the Yjs client ID and logical clock value, allowing events to be replayed in causal order even if they arrived out of wall-clock order. This bridges the gap between the CRDT layer (in-memory Yjs) and the persistence layer.

8. **JSONB payload for event data.** Event payloads are JSONB rather than typed columns because event types are highly varied (move, resize, recolor, connect, batch operations). The schema of the event store is stable; the schema of individual events evolves freely.
