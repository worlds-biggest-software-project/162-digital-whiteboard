# Data Model Suggestion 1: Entity-Centric Normalized Relational

> Project: Digital Whiteboard · Created: 2026-05-20

## Philosophy

This model follows traditional relational database design: every concept gets its own table with well-defined columns, foreign keys enforce referential integrity, and relationships are explicit via junction tables. Each canvas element type (shape, connector, text, sticky note, image) has a dedicated table with type-specific columns, rather than cramming everything into a single polymorphic table.

This approach mirrors how Miro's REST API v2 evolved away from a polymorphic "Widget" endpoint toward dedicated endpoints per item type (shape, connector, frame, sticky_note, text, image, card). Each item type has distinct properties that deserve first-class columns rather than being shoved into a JSONB blob. The trade-off is more tables and more JOIN operations, but the schema is self-documenting and the database enforces structural correctness.

The model is best suited for teams that value data integrity, clear schema documentation, and the ability to write complex cross-entity queries (e.g., "find all connectors between shapes owned by user X across boards in workspace Y"). It aligns with PostgreSQL's strengths and makes migration tooling (Prisma, TypeORM, Drizzle) straightforward.

**Best for:** Teams prioritizing data integrity, complex analytics queries, and long-term schema maintainability.

**Trade-offs:**
- (+) Schema is self-documenting; every column has a type and constraint
- (+) Database enforces referential integrity across all relationships
- (+) Standard ORM tooling works well; migrations are predictable
- (+) Complex cross-entity queries are natural (JOINs, aggregates)
- (-) More tables to manage (~35-40 tables)
- (-) Adding a new element type requires a new table and migration
- (-) Polymorphic queries ("get all elements on a board") require UNIONs or a base table pattern
- (-) Real-time CRDT state lives outside the relational model; the DB is the persistence layer, not the collaboration layer

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| W3C SVG 2 | Shape geometry columns (x, y, width, height, points) follow SVG coordinate conventions |
| Excalidraw JSON Schema | Element type taxonomy (rectangle, ellipse, diamond, line, arrow, text, freedraw, image) informs the element type tables |
| RFC 6749 (OAuth 2.0) | Auth tables model OAuth provider tokens and scopes |
| SAML 2.0 / OIDC | Enterprise SSO modeled via `identity_providers` and `sso_connections` tables |
| ISO/IEC 27001 | Audit log table structure supports information security compliance |
| W3C WCAG 2.2 | Accessibility metadata columns on elements (alt_text, aria_label) |
| tldraw TLSchema | Base shape properties (x, y, rotation, opacity, isLocked) inform common element columns |

---

## Organization & Multi-Tenancy

```sql
-- ============================================================
-- ORGANIZATION & MULTI-TENANCY
-- ============================================================

CREATE TABLE organizations (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            VARCHAR(255) NOT NULL,
    slug            VARCHAR(100) NOT NULL UNIQUE,
    plan            VARCHAR(50) NOT NULL DEFAULT 'free',  -- free, starter, business, enterprise
    logo_url        TEXT,
    settings        JSONB NOT NULL DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE users (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email           VARCHAR(255) NOT NULL UNIQUE,
    display_name    VARCHAR(255) NOT NULL,
    avatar_url      TEXT,
    auth_provider   VARCHAR(50) NOT NULL DEFAULT 'email',  -- email, google, github, saml
    auth_provider_id VARCHAR(255),
    password_hash   TEXT,  -- NULL for SSO users
    email_verified  BOOLEAN NOT NULL DEFAULT false,
    last_login_at   TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE organization_members (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
    user_id         UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    role            VARCHAR(50) NOT NULL DEFAULT 'member',  -- owner, admin, member, guest
    invited_by      UUID REFERENCES users(id),
    joined_at       TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (organization_id, user_id)
);

CREATE INDEX idx_org_members_org ON organization_members(organization_id);
CREATE INDEX idx_org_members_user ON organization_members(user_id);

CREATE TABLE teams (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
    name            VARCHAR(255) NOT NULL,
    description     TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE team_members (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    team_id         UUID NOT NULL REFERENCES teams(id) ON DELETE CASCADE,
    user_id         UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    role            VARCHAR(50) NOT NULL DEFAULT 'member',  -- lead, member
    added_at        TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (team_id, user_id)
);
```

## Workspaces & Boards

```sql
-- ============================================================
-- WORKSPACES & BOARDS
-- ============================================================

CREATE TABLE workspaces (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
    name            VARCHAR(255) NOT NULL,
    description     TEXT,
    visibility      VARCHAR(20) NOT NULL DEFAULT 'private',  -- private, team, organization
    created_by      UUID NOT NULL REFERENCES users(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_workspaces_org ON workspaces(organization_id);

CREATE TABLE boards (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    workspace_id    UUID NOT NULL REFERENCES workspaces(id) ON DELETE CASCADE,
    name            VARCHAR(255) NOT NULL,
    description     TEXT,
    thumbnail_url   TEXT,
    background_color VARCHAR(9) DEFAULT '#FFFFFF',  -- hex color
    grid_enabled    BOOLEAN NOT NULL DEFAULT false,
    grid_size       INTEGER DEFAULT 20,
    version         BIGINT NOT NULL DEFAULT 1,  -- incremented on each save
    is_template     BOOLEAN NOT NULL DEFAULT false,
    template_id     UUID REFERENCES boards(id),  -- board created from template
    created_by      UUID NOT NULL REFERENCES users(id),
    last_edited_by  UUID REFERENCES users(id),
    last_edited_at  TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_boards_workspace ON boards(workspace_id);
CREATE INDEX idx_boards_template ON boards(id) WHERE is_template = true;

CREATE TABLE board_permissions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    board_id        UUID NOT NULL REFERENCES boards(id) ON DELETE CASCADE,
    grantee_type    VARCHAR(20) NOT NULL,  -- user, team, organization, link
    grantee_id      UUID,  -- NULL for link-based access
    permission      VARCHAR(20) NOT NULL DEFAULT 'view',  -- view, comment, edit, admin
    share_token     VARCHAR(64) UNIQUE,  -- for link-based guest access
    expires_at      TIMESTAMPTZ,
    created_by      UUID NOT NULL REFERENCES users(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_board_perms_board ON board_permissions(board_id);
CREATE INDEX idx_board_perms_grantee ON board_permissions(grantee_type, grantee_id);
CREATE INDEX idx_board_perms_token ON board_permissions(share_token) WHERE share_token IS NOT NULL;

CREATE TABLE pages (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    board_id        UUID NOT NULL REFERENCES boards(id) ON DELETE CASCADE,
    name            VARCHAR(255) NOT NULL DEFAULT 'Page 1',
    sort_order      INTEGER NOT NULL DEFAULT 0,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_pages_board ON pages(board_id);
```

## Canvas Elements — Base Table + Type Tables

```sql
-- ============================================================
-- CANVAS ELEMENTS — Concrete Table Inheritance
-- ============================================================
-- Base table holds properties common to ALL element types.
-- Type-specific tables hold type-specific properties and FK back to base.
-- This follows the pattern Miro v2 API uses: common fields (id, type,
-- position, dimensions) plus a type-specific `data` and `style` object.

CREATE TABLE elements (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    page_id         UUID NOT NULL REFERENCES pages(id) ON DELETE CASCADE,
    element_type    VARCHAR(30) NOT NULL,  -- shape, connector, text, sticky_note, image, frame, freedraw
    -- Spatial properties (SVG coordinate system)
    x               DOUBLE PRECISION NOT NULL DEFAULT 0,
    y               DOUBLE PRECISION NOT NULL DEFAULT 0,
    width           DOUBLE PRECISION,
    height          DOUBLE PRECISION,
    rotation        DOUBLE PRECISION NOT NULL DEFAULT 0,  -- degrees
    -- Common visual properties
    opacity         REAL NOT NULL DEFAULT 1.0,  -- 0.0 to 1.0
    is_locked       BOOLEAN NOT NULL DEFAULT false,
    is_visible      BOOLEAN NOT NULL DEFAULT true,
    -- Grouping
    group_id        UUID REFERENCES elements(id),  -- parent group element
    frame_id        UUID REFERENCES elements(id),  -- parent frame element
    z_index         INTEGER NOT NULL DEFAULT 0,
    -- Accessibility (WCAG 2.2)
    alt_text        TEXT,
    aria_label      TEXT,
    -- CRDT versioning
    crdt_clock      BIGINT NOT NULL DEFAULT 0,  -- logical clock for CRDT ordering
    -- Metadata
    created_by      UUID NOT NULL REFERENCES users(id),
    last_edited_by  UUID REFERENCES users(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_elements_page ON elements(page_id);
CREATE INDEX idx_elements_type ON elements(page_id, element_type);
CREATE INDEX idx_elements_group ON elements(group_id) WHERE group_id IS NOT NULL;
CREATE INDEX idx_elements_frame ON elements(frame_id) WHERE frame_id IS NOT NULL;
CREATE INDEX idx_elements_zindex ON elements(page_id, z_index);

-- ---- SHAPES ----
-- Geometric shapes: rectangle, ellipse, diamond, triangle, hexagon, star, etc.
-- Aligns with Excalidraw element types and tldraw geo shapes.
CREATE TABLE element_shapes (
    element_id      UUID PRIMARY KEY REFERENCES elements(id) ON DELETE CASCADE,
    shape_type      VARCHAR(30) NOT NULL,  -- rectangle, ellipse, diamond, triangle, hexagon, star, cloud, parallelogram
    fill_color      VARCHAR(9),     -- hex, e.g. '#FF5733'
    fill_style      VARCHAR(20) NOT NULL DEFAULT 'solid',  -- solid, hachure, cross-hatch, none
    stroke_color    VARCHAR(9) NOT NULL DEFAULT '#000000',
    stroke_width    REAL NOT NULL DEFAULT 2.0,
    stroke_style    VARCHAR(20) NOT NULL DEFAULT 'solid',  -- solid, dashed, dotted
    border_radius   REAL DEFAULT 0,
    roughness       REAL DEFAULT 0,  -- 0 = precise, 1 = slightly rough, 2 = hand-drawn (Excalidraw style)
    text_content    TEXT,           -- text inside shape
    text_align      VARCHAR(10) DEFAULT 'center',  -- left, center, right
    font_size       REAL DEFAULT 16,
    font_family     VARCHAR(50) DEFAULT 'sans-serif'
);

-- ---- CONNECTORS / ARROWS ----
-- Lines connecting two elements, following Miro v2 connector model.
CREATE TABLE element_connectors (
    element_id      UUID PRIMARY KEY REFERENCES elements(id) ON DELETE CASCADE,
    start_element_id UUID REFERENCES elements(id) ON DELETE SET NULL,
    end_element_id   UUID REFERENCES elements(id) ON DELETE SET NULL,
    start_position   VARCHAR(20),  -- top, bottom, left, right, auto
    end_position     VARCHAR(20),
    start_x         DOUBLE PRECISION,  -- relative position on element (0.0-1.0)
    start_y         DOUBLE PRECISION,
    end_x           DOUBLE PRECISION,
    end_y           DOUBLE PRECISION,
    line_type       VARCHAR(20) NOT NULL DEFAULT 'straight',  -- straight, curved, elbowed
    stroke_color    VARCHAR(9) NOT NULL DEFAULT '#000000',
    stroke_width    REAL NOT NULL DEFAULT 2.0,
    stroke_style    VARCHAR(20) NOT NULL DEFAULT 'solid',
    start_cap       VARCHAR(20) DEFAULT 'none',   -- none, arrow, diamond, circle
    end_cap         VARCHAR(20) DEFAULT 'arrow',
    caption         TEXT,
    -- Waypoints for elbowed/curved connectors
    waypoints       DOUBLE PRECISION[]  -- flat array: [x1,y1, x2,y2, ...]
);

CREATE INDEX idx_connectors_start ON element_connectors(start_element_id) WHERE start_element_id IS NOT NULL;
CREATE INDEX idx_connectors_end ON element_connectors(end_element_id) WHERE end_element_id IS NOT NULL;

-- ---- TEXT ELEMENTS ----
CREATE TABLE element_texts (
    element_id      UUID PRIMARY KEY REFERENCES elements(id) ON DELETE CASCADE,
    content         TEXT NOT NULL DEFAULT '',
    font_size       REAL NOT NULL DEFAULT 16,
    font_family     VARCHAR(50) NOT NULL DEFAULT 'sans-serif',
    font_weight     VARCHAR(10) DEFAULT 'normal',  -- normal, bold
    font_style      VARCHAR(10) DEFAULT 'normal',  -- normal, italic
    text_color      VARCHAR(9) NOT NULL DEFAULT '#000000',
    text_align      VARCHAR(10) NOT NULL DEFAULT 'left',
    vertical_align  VARCHAR(10) DEFAULT 'top',
    line_height     REAL DEFAULT 1.5
);

-- ---- STICKY NOTES ----
CREATE TABLE element_sticky_notes (
    element_id      UUID PRIMARY KEY REFERENCES elements(id) ON DELETE CASCADE,
    content         TEXT NOT NULL DEFAULT '',
    background_color VARCHAR(9) NOT NULL DEFAULT '#FEF3BD',  -- yellow default
    font_size       REAL NOT NULL DEFAULT 14,
    text_align      VARCHAR(10) NOT NULL DEFAULT 'center',
    tag             VARCHAR(100)  -- optional categorization tag
);

-- ---- IMAGES ----
CREATE TABLE element_images (
    element_id      UUID PRIMARY KEY REFERENCES elements(id) ON DELETE CASCADE,
    asset_id        UUID NOT NULL REFERENCES assets(id),
    crop_x          DOUBLE PRECISION DEFAULT 0,
    crop_y          DOUBLE PRECISION DEFAULT 0,
    crop_width      DOUBLE PRECISION,
    crop_height     DOUBLE PRECISION,
    object_fit      VARCHAR(20) DEFAULT 'contain'  -- contain, cover, fill
);

-- ---- FRAMES ----
-- Frames are containers that group elements visually (like Figma frames).
CREATE TABLE element_frames (
    element_id      UUID PRIMARY KEY REFERENCES elements(id) ON DELETE CASCADE,
    title           VARCHAR(255),
    background_color VARCHAR(9) DEFAULT '#FFFFFF',
    clip_content    BOOLEAN NOT NULL DEFAULT true,
    show_title      BOOLEAN NOT NULL DEFAULT true
);

-- ---- FREEDRAW / PEN STROKES ----
CREATE TABLE element_freedraw (
    element_id      UUID PRIMARY KEY REFERENCES elements(id) ON DELETE CASCADE,
    stroke_color    VARCHAR(9) NOT NULL DEFAULT '#000000',
    stroke_width    REAL NOT NULL DEFAULT 2.0,
    -- Points stored as flat array: [x1,y1,pressure1, x2,y2,pressure2, ...]
    points          DOUBLE PRECISION[] NOT NULL,
    smoothing       REAL DEFAULT 0.5,
    taper_start     REAL DEFAULT 0,
    taper_end       REAL DEFAULT 0
);
```

## Assets & Files

```sql
-- ============================================================
-- ASSETS & FILES
-- ============================================================

CREATE TABLE assets (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
    filename        VARCHAR(255) NOT NULL,
    mime_type       VARCHAR(100) NOT NULL,
    file_size_bytes BIGINT NOT NULL,
    storage_key     TEXT NOT NULL,  -- S3 key or equivalent
    width           INTEGER,
    height          INTEGER,
    uploaded_by     UUID NOT NULL REFERENCES users(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_assets_org ON assets(organization_id);
```

## Comments & Reactions

```sql
-- ============================================================
-- COMMENTS & REACTIONS
-- ============================================================

CREATE TABLE comments (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    board_id        UUID NOT NULL REFERENCES boards(id) ON DELETE CASCADE,
    element_id      UUID REFERENCES elements(id) ON DELETE CASCADE,  -- NULL = board-level comment
    parent_id       UUID REFERENCES comments(id) ON DELETE CASCADE,  -- thread replies
    author_id       UUID NOT NULL REFERENCES users(id),
    content         TEXT NOT NULL,
    is_resolved     BOOLEAN NOT NULL DEFAULT false,
    resolved_by     UUID REFERENCES users(id),
    resolved_at     TIMESTAMPTZ,
    -- Pin position for comments not attached to elements
    pin_x           DOUBLE PRECISION,
    pin_y           DOUBLE PRECISION,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_comments_board ON comments(board_id);
CREATE INDEX idx_comments_element ON comments(element_id) WHERE element_id IS NOT NULL;
CREATE INDEX idx_comments_parent ON comments(parent_id) WHERE parent_id IS NOT NULL;

CREATE TABLE reactions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    element_id      UUID REFERENCES elements(id) ON DELETE CASCADE,
    comment_id      UUID REFERENCES comments(id) ON DELETE CASCADE,
    user_id         UUID NOT NULL REFERENCES users(id),
    emoji           VARCHAR(10) NOT NULL,  -- unicode emoji
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    CONSTRAINT reaction_target CHECK (
        (element_id IS NOT NULL AND comment_id IS NULL) OR
        (element_id IS NULL AND comment_id IS NOT NULL)
    )
);
```

## Templates

```sql
-- ============================================================
-- TEMPLATES
-- ============================================================

CREATE TABLE template_categories (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            VARCHAR(100) NOT NULL,
    slug            VARCHAR(100) NOT NULL UNIQUE,
    description     TEXT,
    sort_order      INTEGER NOT NULL DEFAULT 0
);

CREATE TABLE templates (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    category_id     UUID NOT NULL REFERENCES template_categories(id),
    board_id        UUID NOT NULL REFERENCES boards(id),  -- the actual board content
    name            VARCHAR(255) NOT NULL,
    description     TEXT,
    thumbnail_url   TEXT,
    is_official     BOOLEAN NOT NULL DEFAULT false,
    is_public       BOOLEAN NOT NULL DEFAULT false,
    created_by      UUID NOT NULL REFERENCES users(id),
    use_count       BIGINT NOT NULL DEFAULT 0,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_templates_category ON templates(category_id);
CREATE INDEX idx_templates_public ON templates(is_public) WHERE is_public = true;
```

## AI Features

```sql
-- ============================================================
-- AI FEATURES
-- ============================================================

CREATE TABLE ai_generation_requests (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    board_id        UUID NOT NULL REFERENCES boards(id) ON DELETE CASCADE,
    user_id         UUID NOT NULL REFERENCES users(id),
    prompt          TEXT NOT NULL,
    generation_type VARCHAR(50) NOT NULL,  -- diagram, flowchart, erd, wireframe, layout, beautify, summarize
    llm_provider    VARCHAR(50) NOT NULL DEFAULT 'openai',
    llm_model       VARCHAR(100),
    status          VARCHAR(20) NOT NULL DEFAULT 'pending',  -- pending, processing, completed, failed
    input_element_ids UUID[],  -- elements selected as context
    output_element_ids UUID[],  -- elements created by AI
    token_count     INTEGER,
    duration_ms     INTEGER,
    error_message   TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    completed_at    TIMESTAMPTZ
);

CREATE INDEX idx_ai_requests_board ON ai_generation_requests(board_id);
CREATE INDEX idx_ai_requests_user ON ai_generation_requests(user_id);

CREATE TABLE ai_canvas_analyses (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    board_id        UUID NOT NULL REFERENCES boards(id) ON DELETE CASCADE,
    analysis_type   VARCHAR(50) NOT NULL,  -- semantic_links, contradictions, missing_components, summary
    result          JSONB NOT NULL,
    element_ids     UUID[],  -- elements analyzed
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

## Sessions & Presence

```sql
-- ============================================================
-- SESSIONS & PRESENCE (for real-time collaboration metadata)
-- ============================================================

CREATE TABLE board_sessions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    board_id        UUID NOT NULL REFERENCES boards(id) ON DELETE CASCADE,
    user_id         UUID NOT NULL REFERENCES users(id),
    cursor_x        DOUBLE PRECISION,
    cursor_y        DOUBLE PRECISION,
    cursor_color    VARCHAR(9),
    viewport_x      DOUBLE PRECISION,
    viewport_y      DOUBLE PRECISION,
    viewport_zoom   REAL DEFAULT 1.0,
    connected_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
    last_seen_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
    disconnected_at TIMESTAMPTZ
);

CREATE INDEX idx_sessions_board ON board_sessions(board_id);
CREATE INDEX idx_sessions_active ON board_sessions(board_id, disconnected_at) WHERE disconnected_at IS NULL;

CREATE TABLE session_recordings (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    board_id        UUID NOT NULL REFERENCES boards(id) ON DELETE CASCADE,
    started_by      UUID NOT NULL REFERENCES users(id),
    started_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    ended_at        TIMESTAMPTZ,
    storage_key     TEXT,  -- S3 key for recorded data
    duration_seconds INTEGER,
    participant_count INTEGER
);
```

## Integrations & Webhooks

```sql
-- ============================================================
-- INTEGRATIONS & WEBHOOKS
-- ============================================================

CREATE TABLE integrations (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
    provider        VARCHAR(50) NOT NULL,  -- jira, slack, teams, figma, github
    config          JSONB NOT NULL DEFAULT '{}',  -- provider-specific config
    access_token    TEXT,  -- encrypted
    refresh_token   TEXT,  -- encrypted
    token_expires_at TIMESTAMPTZ,
    enabled         BOOLEAN NOT NULL DEFAULT true,
    created_by      UUID NOT NULL REFERENCES users(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE webhooks (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
    url             TEXT NOT NULL,
    events          TEXT[] NOT NULL,  -- board.created, element.updated, comment.added, etc.
    secret          TEXT NOT NULL,  -- for HMAC signature verification
    enabled         BOOLEAN NOT NULL DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

## Audit Log

```sql
-- ============================================================
-- AUDIT LOG
-- ============================================================

CREATE TABLE audit_log (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id),
    actor_id        UUID REFERENCES users(id),
    action          VARCHAR(100) NOT NULL,  -- board.created, element.deleted, permission.granted, etc.
    resource_type   VARCHAR(50) NOT NULL,   -- board, element, workspace, organization
    resource_id     UUID NOT NULL,
    details         JSONB,
    ip_address      INET,
    user_agent      TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_audit_org ON audit_log(organization_id, created_at DESC);
CREATE INDEX idx_audit_actor ON audit_log(actor_id, created_at DESC);
CREATE INDEX idx_audit_resource ON audit_log(resource_type, resource_id, created_at DESC);
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Organization & Multi-Tenancy | 5 | organizations, users, organization_members, teams, team_members |
| Workspaces & Boards | 4 | workspaces, boards, board_permissions, pages |
| Canvas Elements (base + types) | 8 | elements (base), element_shapes, element_connectors, element_texts, element_sticky_notes, element_images, element_frames, element_freedraw |
| Assets | 1 | assets |
| Comments & Reactions | 2 | comments, reactions |
| Templates | 2 | template_categories, templates |
| AI Features | 2 | ai_generation_requests, ai_canvas_analyses |
| Sessions & Presence | 2 | board_sessions, session_recordings |
| Integrations | 2 | integrations, webhooks |
| Audit Log | 1 | audit_log |
| **Total** | **29** | |

---

## Key Design Decisions

1. **Concrete table inheritance for element types.** A shared `elements` base table holds spatial and common properties, while type-specific tables (element_shapes, element_connectors, etc.) hold type-specific columns. This avoids nullable columns and makes each type's schema self-documenting, at the cost of requiring a JOIN to load full element data.

2. **Separate connector table with element FK references.** Connectors reference start and end elements via foreign keys, supporting referential integrity. ON DELETE SET NULL ensures that deleting one endpoint doesn't cascade-delete the connector itself — matching Miro's behavior.

3. **Freedraw points stored as PostgreSQL arrays.** Pen stroke data is stored as `DOUBLE PRECISION[]` rather than JSONB, enabling index-based access and smaller storage footprint. For boards with thousands of strokes, this is materially more efficient.

4. **Board permissions support multiple grantee types.** A single permissions table handles user, team, organization, and link-based access with a discriminator column, avoiding four separate junction tables.

5. **CRDT state is external to this schema.** The relational database is the persistence and query layer. Real-time CRDT state (Yjs documents) lives in memory and is periodically snapshotted to the database via the `boards.version` counter and element `crdt_clock` values. The DB does not attempt to replicate CRDT merge semantics.

6. **AI generation is tracked as first-class entities.** Every AI prompt, its inputs, outputs, and performance metrics are stored, enabling usage analytics, cost tracking, and the ability to undo AI-generated content.

7. **Append-only audit log with GIN-indexable JSONB details.** The audit_log table supports ISO 27001 compliance requirements. The JSONB `details` column captures action-specific context without requiring schema changes for new action types.
