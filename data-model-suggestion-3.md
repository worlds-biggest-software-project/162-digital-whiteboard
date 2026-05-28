# Data Model Suggestion 3: Hybrid Relational + JSONB

> Project: Digital Whiteboard · Created: 2026-05-20

## Philosophy

This model takes a pragmatic middle ground: core structural relationships (organizations, workspaces, boards, pages) are fully relational with typed columns and foreign keys, while canvas elements are stored in a single polymorphic table with a JSONB `properties` column that holds type-specific data. This directly mirrors how both Excalidraw and tldraw actually structure their data — a flat array/map of element objects, each with common fields (id, type, x, y, rotation) plus a type-specific `props` bag.

The key insight is that canvas elements are fundamentally document-like: they vary widely by type, they change shape as the product evolves (new element types, new properties), and they are almost always loaded and saved as a batch (all elements on a page) rather than queried individually. JSONB handles this naturally. Meanwhile, the surrounding infrastructure — users, teams, permissions, integrations — benefits from relational rigor.

This approach mirrors Figma's internal architecture, where each element is a collection of properties that can be added freely without schema migrations. It also aligns with tldraw's TLStore model, where shapes are JSON records with base properties plus a `props` object. The result is fewer tables, faster iteration on element types, and a natural mapping to the CRDT layer (Yjs documents are essentially JSON documents).

**Best for:** Rapid MVP development, teams that expect to add new element types frequently, and products where the CRDT document model should map cleanly to persistence.

**Trade-offs:**
- (+) Far fewer tables (~18 vs ~29); simpler schema to manage
- (+) Adding new element types requires zero schema migrations — just a new `element_type` value
- (+) JSONB maps naturally to Yjs documents and the Excalidraw/.excalidraw format
- (+) Bulk load/save of all elements on a page is a single query
- (+) GIN indexes on JSONB enable flexible querying without schema changes
- (-) No database-level enforcement of element property structure; validation shifts to application code
- (-) JSONB queries are slower than typed column queries for complex aggregations
- (-) Foreign keys within JSONB (e.g., connector start/end element IDs) are not enforced by the database
- (-) Tooling support for JSONB migrations is weaker than for column migrations

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| Excalidraw JSON Schema | The `properties` JSONB column directly mirrors the Excalidraw element format (type, fillStyle, strokeWidth, roughness, etc.) |
| tldraw TLSchema | Base element fields + `props` bag pattern is identical to tldraw's shape model |
| Figma property model | Element-as-property-bag matches Figma's architecture where adding features means adding properties |
| W3C SVG 2 | Spatial properties (x, y, width, height) use SVG coordinate conventions |
| Yjs CRDT | A page's elements map directly to a Yjs Y.Map of Y.Maps, enabling seamless CRDT sync |
| RFC 6749 (OAuth 2.0) | Auth infrastructure uses standard relational tables with OAuth token storage |
| ISO/IEC 27001 | Audit log with JSONB details supports compliance requirements |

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
    plan            VARCHAR(50) NOT NULL DEFAULT 'free',
    logo_url        TEXT,
    settings        JSONB NOT NULL DEFAULT '{}',
    -- settings example: {
    --   "default_board_visibility": "private",
    --   "allowed_auth_providers": ["google", "saml"],
    --   "max_boards_per_workspace": 100,
    --   "ai_enabled": true,
    --   "custom_fonts": ["Inter", "JetBrains Mono"]
    -- }
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE users (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email           VARCHAR(255) NOT NULL UNIQUE,
    display_name    VARCHAR(255) NOT NULL,
    avatar_url      TEXT,
    auth_provider   VARCHAR(50) NOT NULL DEFAULT 'email',
    auth_provider_id VARCHAR(255),
    password_hash   TEXT,
    preferences     JSONB NOT NULL DEFAULT '{}',
    -- preferences example: {
    --   "theme": "dark",
    --   "default_stroke_color": "#000000",
    --   "grid_snap": true,
    --   "cursor_color": "#FF6B6B"
    -- }
    last_login_at   TIMESTAMPTZ,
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

CREATE INDEX idx_org_members_org ON organization_members(organization_id);
CREATE INDEX idx_org_members_user ON organization_members(user_id);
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
    visibility      VARCHAR(20) NOT NULL DEFAULT 'private',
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
    -- Board settings as JSONB (avoids column explosion for rarely-used settings)
    settings        JSONB NOT NULL DEFAULT '{}',
    -- settings example: {
    --   "background_color": "#FFFFFF",
    --   "grid_enabled": false,
    --   "grid_size": 20,
    --   "snap_to_grid": true,
    --   "show_minimap": true,
    --   "export_scale": 2
    -- }
    version         BIGINT NOT NULL DEFAULT 1,
    is_template     BOOLEAN NOT NULL DEFAULT false,
    template_id     UUID REFERENCES boards(id),
    created_by      UUID NOT NULL REFERENCES users(id),
    last_edited_by  UUID REFERENCES users(id),
    last_edited_at  TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_boards_workspace ON boards(workspace_id);

CREATE TABLE board_permissions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    board_id        UUID NOT NULL REFERENCES boards(id) ON DELETE CASCADE,
    grantee_type    VARCHAR(20) NOT NULL,
    grantee_id      UUID,
    permission      VARCHAR(20) NOT NULL DEFAULT 'view',
    share_token     VARCHAR(64) UNIQUE,
    expires_at      TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_board_perms_board ON board_permissions(board_id);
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

## Canvas Elements — Single Polymorphic Table

```sql
-- ============================================================
-- CANVAS ELEMENTS — Single table with JSONB properties
-- ============================================================
-- ALL element types live in one table. Common spatial properties
-- are typed columns (for indexing and spatial queries). Type-specific
-- properties live in the JSONB `properties` column.
--
-- This mirrors:
--   - Excalidraw: flat elements[] array with type + common fields + type-specific fields
--   - tldraw: shapes stored in TLStore as { id, type, x, y, rotation, props: {...} }
--   - Figma: objects with id + properties bag

CREATE TABLE elements (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    page_id         UUID NOT NULL REFERENCES pages(id) ON DELETE CASCADE,
    element_type    VARCHAR(30) NOT NULL,
    -- Common spatial properties (typed for indexing)
    x               DOUBLE PRECISION NOT NULL DEFAULT 0,
    y               DOUBLE PRECISION NOT NULL DEFAULT 0,
    width           DOUBLE PRECISION,
    height          DOUBLE PRECISION,
    rotation        DOUBLE PRECISION NOT NULL DEFAULT 0,
    z_index         INTEGER NOT NULL DEFAULT 0,
    -- Common visual properties
    opacity         REAL NOT NULL DEFAULT 1.0,
    is_locked       BOOLEAN NOT NULL DEFAULT false,
    -- Grouping (self-referential)
    parent_id       UUID REFERENCES elements(id) ON DELETE SET NULL,
    -- Type-specific properties as JSONB
    properties      JSONB NOT NULL DEFAULT '{}',
    -- Style properties as JSONB (separating style from data, like Miro v2)
    style           JSONB NOT NULL DEFAULT '{}',
    -- CRDT versioning
    crdt_version    BIGINT NOT NULL DEFAULT 0,
    crdt_nonce      BIGINT NOT NULL DEFAULT 0,
    -- Metadata
    created_by      UUID NOT NULL REFERENCES users(id),
    last_edited_by  UUID REFERENCES users(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_elements_page ON elements(page_id);
CREATE INDEX idx_elements_page_zindex ON elements(page_id, z_index);
CREATE INDEX idx_elements_type ON elements(page_id, element_type);
CREATE INDEX idx_elements_parent ON elements(parent_id) WHERE parent_id IS NOT NULL;

-- GIN index on properties for flexible JSONB queries
CREATE INDEX idx_elements_properties ON elements USING GIN(properties);
-- GIN index on style for style-based queries
CREATE INDEX idx_elements_style ON elements USING GIN(style);

-- Full-text search on text content within properties
CREATE INDEX idx_elements_text_search ON elements
    USING GIN(to_tsvector('english', COALESCE(properties->>'content', '') || ' ' || COALESCE(properties->>'text_content', '')));

-- ============================================================
-- ELEMENT TYPE PROPERTY EXAMPLES
-- ============================================================
--
-- element_type: 'shape'
-- properties: {
--   "shape_type": "rectangle",
--   "text_content": "User Service",
--   "text_align": "center",
--   "font_size": 16,
--   "font_family": "sans-serif",
--   "border_radius": 8
-- }
-- style: {
--   "fill_color": "#4A90D9",
--   "fill_style": "solid",
--   "stroke_color": "#2C3E50",
--   "stroke_width": 2,
--   "stroke_style": "solid",
--   "roughness": 0
-- }
--
-- element_type: 'connector'
-- properties: {
--   "start_element_id": "uuid-1",
--   "end_element_id": "uuid-2",
--   "start_position": "right",
--   "end_position": "left",
--   "line_type": "elbowed",
--   "start_cap": "none",
--   "end_cap": "arrow",
--   "caption": "REST API",
--   "waypoints": [[350, 200], [400, 200], [400, 350]]
-- }
-- style: {
--   "stroke_color": "#7F8C8D",
--   "stroke_width": 2,
--   "stroke_style": "dashed"
-- }
--
-- element_type: 'sticky_note'
-- properties: {
--   "content": "TODO: Add error handling",
--   "tag": "action-item"
-- }
-- style: {
--   "background_color": "#FEF3BD",
--   "font_size": 14,
--   "text_align": "center"
-- }
--
-- element_type: 'text'
-- properties: {
--   "content": "System Architecture Overview",
--   "font_size": 24,
--   "font_family": "Inter",
--   "font_weight": "bold",
--   "line_height": 1.4
-- }
-- style: {
--   "text_color": "#2C3E50"
-- }
--
-- element_type: 'image'
-- properties: {
--   "asset_id": "uuid-asset",
--   "crop": {"x": 0, "y": 0, "width": 800, "height": 600},
--   "object_fit": "contain",
--   "alt_text": "Screenshot of dashboard"
-- }
-- style: {}
--
-- element_type: 'frame'
-- properties: {
--   "title": "Sprint Board",
--   "clip_content": true,
--   "show_title": true
-- }
-- style: {
--   "background_color": "#F8F9FA"
-- }
--
-- element_type: 'freedraw'
-- properties: {
--   "points": [[0,0,0.5], [5,3,0.7], [12,8,0.9], ...],
--   "smoothing": 0.5,
--   "taper_start": 0,
--   "taper_end": 0
-- }
-- style: {
--   "stroke_color": "#000000",
--   "stroke_width": 2
-- }
--
-- element_type: 'embed'  (future: embedded content)
-- properties: {
--   "url": "https://www.figma.com/file/abc123",
--   "embed_type": "figma",
--   "aspect_ratio": 1.778
-- }
-- style: {}
```

## Bindings (Element-to-Element Relationships)

```sql
-- ============================================================
-- BINDINGS — Relationships between elements
-- ============================================================
-- Connectors reference elements by ID in their JSONB properties,
-- but the database can't enforce those FKs. This table provides
-- an explicit, queryable relationship layer for element-to-element
-- connections (inspired by tldraw's binding system).

CREATE TABLE element_bindings (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    from_element_id UUID NOT NULL REFERENCES elements(id) ON DELETE CASCADE,
    to_element_id   UUID NOT NULL REFERENCES elements(id) ON DELETE CASCADE,
    binding_type    VARCHAR(30) NOT NULL,  -- connector_start, connector_end, label, group_member
    properties      JSONB NOT NULL DEFAULT '{}',
    -- properties example for connector_start:
    -- { "position": "right", "offset_x": 0.8, "offset_y": 0.5 }
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_bindings_from ON element_bindings(from_element_id);
CREATE INDEX idx_bindings_to ON element_bindings(to_element_id);
CREATE INDEX idx_bindings_type ON element_bindings(binding_type);
```

## Assets, Comments, Templates

```sql
-- ============================================================
-- ASSETS
-- ============================================================

CREATE TABLE assets (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
    filename        VARCHAR(255) NOT NULL,
    mime_type       VARCHAR(100) NOT NULL,
    file_size_bytes BIGINT NOT NULL,
    storage_key     TEXT NOT NULL,
    width           INTEGER,
    height          INTEGER,
    uploaded_by     UUID NOT NULL REFERENCES users(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- ============================================================
-- COMMENTS
-- ============================================================

CREATE TABLE comments (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    board_id        UUID NOT NULL REFERENCES boards(id) ON DELETE CASCADE,
    element_id      UUID REFERENCES elements(id) ON DELETE CASCADE,
    parent_id       UUID REFERENCES comments(id) ON DELETE CASCADE,
    author_id       UUID NOT NULL REFERENCES users(id),
    content         TEXT NOT NULL,
    is_resolved     BOOLEAN NOT NULL DEFAULT false,
    pin_x           DOUBLE PRECISION,
    pin_y           DOUBLE PRECISION,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_comments_board ON comments(board_id);
CREATE INDEX idx_comments_element ON comments(element_id) WHERE element_id IS NOT NULL;

-- ============================================================
-- TEMPLATES
-- ============================================================

CREATE TABLE templates (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    category        VARCHAR(100) NOT NULL,
    board_id        UUID NOT NULL REFERENCES boards(id),
    name            VARCHAR(255) NOT NULL,
    description     TEXT,
    thumbnail_url   TEXT,
    is_official     BOOLEAN NOT NULL DEFAULT false,
    is_public       BOOLEAN NOT NULL DEFAULT false,
    tags            TEXT[] NOT NULL DEFAULT '{}',
    use_count       BIGINT NOT NULL DEFAULT 0,
    created_by      UUID NOT NULL REFERENCES users(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_templates_category ON templates(category);
CREATE INDEX idx_templates_tags ON templates USING GIN(tags);
```

## AI Features & Version History

```sql
-- ============================================================
-- AI FEATURES
-- ============================================================

CREATE TABLE ai_requests (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    board_id        UUID NOT NULL REFERENCES boards(id) ON DELETE CASCADE,
    user_id         UUID NOT NULL REFERENCES users(id),
    request_type    VARCHAR(50) NOT NULL,
    prompt          TEXT NOT NULL,
    config          JSONB NOT NULL DEFAULT '{}',
    -- config example: {
    --   "llm_provider": "anthropic",
    --   "llm_model": "claude-sonnet-4-20250514",
    --   "temperature": 0.7,
    --   "context_element_ids": ["uuid-1", "uuid-2"]
    -- }
    status          VARCHAR(20) NOT NULL DEFAULT 'pending',
    result          JSONB,
    -- result example: {
    --   "elements_created": ["uuid-a", "uuid-b"],
    --   "token_count": 2400,
    --   "duration_ms": 3200
    -- }
    error_message   TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    completed_at    TIMESTAMPTZ
);

CREATE INDEX idx_ai_requests_board ON ai_requests(board_id);

-- ============================================================
-- VERSION HISTORY (lightweight snapshots)
-- ============================================================

CREATE TABLE board_versions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    board_id        UUID NOT NULL REFERENCES boards(id) ON DELETE CASCADE,
    version_number  BIGINT NOT NULL,
    name            VARCHAR(255),  -- optional named version ("Before AI cleanup")
    -- Full page+element state as JSONB
    snapshot        JSONB NOT NULL,
    created_by      UUID NOT NULL REFERENCES users(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_versions_board ON board_versions(board_id, version_number DESC);

-- ============================================================
-- AUDIT LOG
-- ============================================================

CREATE TABLE audit_log (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL,
    actor_id        UUID,
    action          VARCHAR(100) NOT NULL,
    resource_type   VARCHAR(50) NOT NULL,
    resource_id     UUID NOT NULL,
    details         JSONB,
    ip_address      INET,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_audit_org_time ON audit_log(organization_id, created_at DESC);
CREATE INDEX idx_audit_resource ON audit_log(resource_type, resource_id);
```

## Integrations

```sql
-- ============================================================
-- INTEGRATIONS
-- ============================================================

CREATE TABLE integrations (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
    provider        VARCHAR(50) NOT NULL,
    config          JSONB NOT NULL DEFAULT '{}',
    credentials     JSONB NOT NULL DEFAULT '{}',  -- encrypted at rest
    enabled         BOOLEAN NOT NULL DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE webhooks (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
    url             TEXT NOT NULL,
    events          TEXT[] NOT NULL,
    secret          TEXT NOT NULL,
    enabled         BOOLEAN NOT NULL DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

---

## Example Queries

### Load all elements for a page (primary rendering query)

```sql
-- Single query loads every element on a page, regardless of type
SELECT id, element_type, x, y, width, height, rotation, z_index,
       opacity, is_locked, parent_id, properties, style
FROM elements
WHERE page_id = $1
ORDER BY z_index;
```

### Find all connectors attached to an element

```sql
-- Uses GIN index on properties JSONB
SELECT e.*
FROM elements e
WHERE e.page_id = $1
  AND e.element_type = 'connector'
  AND (e.properties->>'start_element_id' = $2
       OR e.properties->>'end_element_id' = $2);
```

### Full-text search across all boards in a workspace

```sql
SELECT e.id, e.element_type, e.properties->>'content' AS content,
       b.id AS board_id, b.name AS board_name
FROM elements e
JOIN pages p ON p.id = e.page_id
JOIN boards b ON b.id = p.board_id
WHERE b.workspace_id = $1
  AND to_tsvector('english', COALESCE(e.properties->>'content', '') || ' ' || COALESCE(e.properties->>'text_content', ''))
      @@ plainto_tsquery('english', $2);
```

### Find all sticky notes with a specific tag

```sql
SELECT id, x, y, properties->>'content' AS content
FROM elements
WHERE page_id = $1
  AND element_type = 'sticky_note'
  AND properties->>'tag' = 'action-item';
```

### Export board to Excalidraw-compatible JSON

```sql
-- The JSONB properties map almost directly to Excalidraw element format
SELECT jsonb_build_object(
    'type', 'excalidraw',
    'version', 2,
    'elements', (
        SELECT jsonb_agg(
            jsonb_build_object(
                'id', e.id,
                'type', e.element_type,
                'x', e.x, 'y', e.y,
                'width', e.width, 'height', e.height,
                'angle', radians(e.rotation),
                'opacity', e.opacity,
                'isDeleted', false
            ) || e.properties || e.style
            ORDER BY e.z_index
        )
        FROM elements e WHERE e.page_id = $1
    )
);
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Organization & Auth | 3 | organizations, users, organization_members |
| Workspaces & Boards | 4 | workspaces, boards, board_permissions, pages |
| Canvas Elements | 2 | elements, element_bindings |
| Assets | 1 | assets |
| Comments | 1 | comments |
| Templates | 1 | templates |
| AI Features | 1 | ai_requests |
| Version History | 1 | board_versions |
| Audit Log | 1 | audit_log |
| Integrations | 2 | integrations, webhooks |
| **Total** | **17** | |

---

## Key Design Decisions

1. **Single elements table with JSONB properties.** All element types share one table. This means "load all elements for a page" is one query, not a 7-way UNION. The `properties` and `style` JSONB columns hold type-specific data, matching exactly how Excalidraw and tldraw structure their data.

2. **Separated `properties` and `style` columns.** Following Miro v2's API pattern of separating `data` from `style`, this allows style-only updates (changing colors) to not touch the structural `properties` column, reducing JSONB write amplification.

3. **Explicit bindings table for referential integrity.** Connector start/end references inside JSONB can't be FK-enforced. The `element_bindings` table provides an explicit, indexed, FK-enforced relationship layer — inspired by tldraw's binding system. This is optional: applications that trust their own validation can skip it.

4. **CRDT version fields on elements.** The `crdt_version` and `crdt_nonce` fields (borrowed from Excalidraw's versioning model) enable last-writer-wins conflict resolution when persisting CRDT state to the database.

5. **Board settings as JSONB.** Rather than adding columns for every board setting (grid_enabled, grid_size, snap_to_grid, show_minimap, export_scale...), these live in a settings JSONB column. New settings are added without migrations.

6. **Tags as TEXT[] with GIN index.** Templates use PostgreSQL arrays for tags rather than a junction table, keeping the schema lean while still supporting efficient containment queries (`tags @> ARRAY['retrospective']`).

7. **Lightweight version history.** Version snapshots store the full board state as JSONB, similar to the event-sourced model's snapshots but without the event replay machinery. This supports "named versions" and basic undo at the board level, without the complexity of full event sourcing.

8. **Natural Excalidraw/tldraw format mapping.** The element structure (type + spatial fields + properties JSONB) maps almost 1:1 to the `.excalidraw` JSON format and tldraw's shape records. Import/export is trivial — the database row IS the interchange format with minimal transformation.
