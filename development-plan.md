# Digital Whiteboard — Phased Development Plan

> Project: 162-digital-whiteboard · Created: 2026-05-25
> Purpose: Provide sufficient detail for Claude Code (Opus) to implement each phase end-to-end.

---

## Technology Decisions

| Concern | Choice | Rationale |
|---------|--------|-----------|
| Primary language | TypeScript (full-stack) | Canvas rendering, CRDT libraries (Yjs), and the frontend ecosystem are JavaScript/TypeScript-native; a single language across client and server reduces context-switching and enables shared types |
| Frontend framework | React 19 + Vite | React is the standard for canvas-heavy applications (Excalidraw, tldraw are both React); Vite provides fast dev server and production builds |
| Canvas rendering | HTML5 Canvas API + custom React renderer | Canvas API provides the performance needed for large boards (SVG struggles above ~5,000 elements); export to SVG/PNG handled separately |
| Real-time sync | Yjs CRDT + y-websocket | Yjs is the leading CRDT library for collaborative editing (MIT licensed); y-websocket provides the server-side WebSocket transport; avoids OT coordination complexity |
| API framework | Hono (Node.js) | Lightweight, TypeScript-first, OpenAPI generation via @hono/zod-openapi; runs on Node, Deno, Bun, and edge runtimes |
| Database | PostgreSQL 16 | Robust JSONB support for flexible element properties; GIN indexes for full-text search; array types for tags; proven at scale for SaaS platforms |
| ORM / query builder | Drizzle ORM | TypeScript-first, zero-abstraction SQL generation, excellent PostgreSQL JSONB support, migration tooling built-in |
| Data model | Hybrid Relational + JSONB (Suggestion 3) | Best fit for rapid MVP; single polymorphic elements table with JSONB properties maps naturally to Yjs documents and the Excalidraw format; fewer tables (~18) means faster iteration |
| Object storage | S3-compatible (MinIO for self-hosted) | Image uploads, board thumbnails, export files; MinIO provides S3 API compatibility for self-hosted deployments |
| Task queue | BullMQ (Redis-backed) | AI generation requests, export jobs, thumbnail generation are async workloads; BullMQ provides reliable job processing with retries, rate limiting, and monitoring |
| Cache / pub-sub | Redis 7 | Session presence, cursor positions, and pub-sub for multi-server WebSocket coordination; also backs BullMQ |
| Authentication | Lucia Auth + Arctic (OAuth) | Lucia provides session-based auth with TypeScript types; Arctic adds OAuth provider support (Google, GitHub); avoids heavyweight auth services for MVP |
| AI / LLM | Anthropic SDK + OpenAI SDK | Multi-LLM support is a differentiator; abstract behind a provider interface; start with Claude and GPT-4 |
| Testing | Vitest (unit/integration) + Playwright (E2E) | Vitest is Vite-native and fast; Playwright covers browser-based E2E testing of the canvas |
| Code quality | Biome (lint + format) + TypeScript strict mode | Biome replaces ESLint + Prettier with a single fast tool; TypeScript strict mode catches type errors early |
| Containerisation | Docker + Docker Compose | Self-hosted deployment is a first-class requirement; Compose for local dev with PostgreSQL + Redis + MinIO |
| Package manager | pnpm | Fast, disk-efficient, excellent monorepo support with workspaces |
| Monorepo structure | pnpm workspaces | Shared types between client and server; separate packages for CRDT logic, canvas renderer, and API |

### Project Structure

```
digital-whiteboard/
├── pnpm-workspace.yaml
├── package.json
├── tsconfig.base.json
├── biome.json
├── Dockerfile
├── docker-compose.yml
├── .env.example
├── packages/
│   ├── shared/                         # Shared types, constants, validation schemas
│   │   ├── package.json
│   │   ├── tsconfig.json
│   │   └── src/
│   │       ├── types/
│   │       │   ├── elements.ts         # Element type definitions, property schemas
│   │       │   ├── boards.ts           # Board, workspace, page types
│   │       │   ├── users.ts            # User, organization, permission types
│   │       │   ├── ai.ts               # AI request/response types
│   │       │   ├── events.ts           # WebSocket event payloads
│   │       │   └── index.ts
│   │       ├── validation/
│   │       │   ├── element-schemas.ts  # Zod schemas for element properties
│   │       │   └── api-schemas.ts      # Zod schemas for API request/response
│   │       └── constants.ts            # Element types, colors, defaults
│   ├── canvas/                         # Canvas rendering engine
│   │   ├── package.json
│   │   ├── tsconfig.json
│   │   └── src/
│   │       ├── renderer/
│   │       │   ├── CanvasRenderer.ts   # Main rendering loop
│   │       │   ├── ShapeRenderer.ts    # Shape drawing primitives
│   │       │   ├── ConnectorRenderer.ts
│   │       │   ├── TextRenderer.ts
│   │       │   ├── StickyNoteRenderer.ts
│   │       │   ├── FreedrawRenderer.ts
│   │       │   ├── ImageRenderer.ts
│   │       │   └── FrameRenderer.ts
│   │       ├── interaction/
│   │       │   ├── SelectionManager.ts # Multi-select, rubber band
│   │       │   ├── DragManager.ts      # Element dragging
│   │       │   ├── ResizeManager.ts    # Resize handles
│   │       │   ├── ConnectorTool.ts    # Drawing connectors
│   │       │   ├── PenTool.ts          # Freedraw tool
│   │       │   └── PanZoomManager.ts   # Viewport pan/zoom
│   │       ├── spatial/
│   │       │   ├── QuadTree.ts         # Spatial index for hit testing
│   │       │   ├── ViewportCulling.ts  # Only render visible elements
│   │       │   └── SnapGrid.ts         # Grid snapping and alignment
│   │       └── export/
│   │           ├── SVGExporter.ts      # Export to W3C SVG 2
│   │           └── PNGExporter.ts      # Export to PNG via OffscreenCanvas
│   ├── crdt/                           # CRDT sync layer
│   │   ├── package.json
│   │   ├── tsconfig.json
│   │   └── src/
│   │       ├── YjsProvider.ts          # Yjs document setup and configuration
│   │       ├── BoardDocument.ts        # Board-level Yjs document structure
│   │       ├── ElementSync.ts          # Element CRUD mapped to Yjs operations
│   │       ├── AwarenessProtocol.ts    # Cursor positions, selections, presence
│   │       ├── UndoManager.ts          # Per-user undo/redo via Yjs UndoManager
│   │       └── PersistenceAdapter.ts   # Snapshot to/from PostgreSQL
│   └── server/                         # API server
│       ├── package.json
│       ├── tsconfig.json
│       └── src/
│           ├── index.ts                # Server entry point
│           ├── config.ts               # Environment variable config
│           ├── db/
│           │   ├── schema.ts           # Drizzle schema definition
│           │   ├── migrations/         # Drizzle migrations
│           │   └── seed.ts             # Seed data (templates, categories)
│           ├── routes/
│           │   ├── auth.ts             # Login, register, OAuth callbacks
│           │   ├── organizations.ts    # Organization CRUD
│           │   ├── workspaces.ts       # Workspace CRUD
│           │   ├── boards.ts           # Board CRUD, permissions, sharing
│           │   ├── elements.ts         # Element REST API (backup/query path)
│           │   ├── templates.ts        # Template browsing and instantiation
│           │   ├── assets.ts           # Image upload/download
│           │   ├── ai.ts               # AI generation endpoints
│           │   ├── comments.ts         # Comment threads
│           │   └── integrations.ts     # Jira, Slack, Teams webhooks
│           ├── ws/
│           │   ├── WebSocketServer.ts  # y-websocket server with auth
│           │   ├── RoomManager.ts      # Board room lifecycle
│           │   └── PresenceManager.ts  # Cursor/viewport broadcast via Redis pub-sub
│           ├── services/
│           │   ├── BoardService.ts     # Board business logic
│           │   ├── PermissionService.ts# RBAC checks
│           │   ├── AIService.ts        # LLM provider abstraction
│           │   ├── ExportService.ts    # PDF/SVG/PNG export
│           │   └── ThumbnailService.ts # Auto-generate board thumbnails
│           ├── ai/
│           │   ├── providers/
│           │   │   ├── AnthropicProvider.ts
│           │   │   ├── OpenAIProvider.ts
│           │   │   └── LLMProvider.ts  # Provider interface
│           │   ├── prompts/
│           │   │   ├── diagram-generation.ts
│           │   │   ├── canvas-analysis.ts
│           │   │   ├── layout-beautify.ts
│           │   │   └── document-export.ts
│           │   └── parsers/
│           │       ├── DiagramParser.ts # Parse LLM output into elements
│           │       └── LayoutEngine.ts  # Auto-layout generated elements
│           ├── jobs/
│           │   ├── queue.ts            # BullMQ queue setup
│           │   ├── ai-generation.ts    # AI job processor
│           │   ├── export.ts           # Export job processor
│           │   └── thumbnail.ts        # Thumbnail generation job
│           └── middleware/
│               ├── auth.ts             # Session validation
│               ├── rateLimit.ts        # API rate limiting
│               └── cors.ts             # CORS configuration
├── apps/
│   └── web/                            # React SPA
│       ├── package.json
│       ├── tsconfig.json
│       ├── vite.config.ts
│       ├── index.html
│       └── src/
│           ├── main.tsx
│           ├── App.tsx
│           ├── components/
│           │   ├── board/
│           │   │   ├── BoardCanvas.tsx      # Main canvas component
│           │   │   ├── Toolbar.tsx           # Shape/tool selection
│           │   │   ├── PropertyPanel.tsx     # Element property editor
│           │   │   ├── LayerPanel.tsx        # Z-order management
│           │   │   ├── Minimap.tsx           # Board overview minimap
│           │   │   └── PresenceCursors.tsx   # Other users' cursors
│           │   ├── workspace/
│           │   │   ├── BoardGrid.tsx         # Board listing
│           │   │   ├── WorkspaceSidebar.tsx
│           │   │   └── TemplateGallery.tsx
│           │   ├── ai/
│           │   │   ├── AIPromptDialog.tsx    # AI generation prompt input
│           │   │   └── AIResultOverlay.tsx   # Preview/accept AI output
│           │   ├── comments/
│           │   │   ├── CommentThread.tsx
│           │   │   └── CommentPin.tsx
│           │   └── shared/
│           │       ├── Avatar.tsx
│           │       ├── Modal.tsx
│           │       └── Button.tsx
│           ├── hooks/
│           │   ├── useBoard.ts              # Board state management
│           │   ├── useElements.ts           # Element CRUD operations
│           │   ├── useYjsSync.ts            # Yjs connection management
│           │   ├── usePresence.ts           # Awareness/cursors
│           │   ├── useCanvas.ts             # Canvas rendering lifecycle
│           │   └── useAI.ts                 # AI generation requests
│           ├── stores/
│           │   ├── boardStore.ts            # Zustand board state
│           │   ├── toolStore.ts             # Active tool state
│           │   └── uiStore.ts              # UI panels, dialogs
│           └── styles/
│               └── globals.css
└── tests/
    ├── unit/
    ├── integration/
    ├── e2e/
    │   └── playwright.config.ts
    └── fixtures/
        ├── sample-board.json
        └── excalidraw-import.excalidraw
```

---

## Phase 1: Project Scaffolding and Core Types

### Purpose
Establish the monorepo structure, configure all tooling (TypeScript, Biome, Vitest, Docker), define the shared type system that every other package depends on, and set up the database schema. After this phase, any developer can clone the repo, run `pnpm install`, and have a type-safe, linted, testable workspace with a running PostgreSQL database and fully-migrated schema.

### Tasks

#### 1.1 — Monorepo Scaffolding

**What**: Create the pnpm workspace with all packages, configure TypeScript, Biome, and Vitest.

**Design**:

Root `pnpm-workspace.yaml`:
```yaml
packages:
  - 'packages/*'
  - 'apps/*'
```

Root `tsconfig.base.json`:
```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "ESNext",
    "moduleResolution": "bundler",
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "forceConsistentCasingInFileNames": true,
    "resolveJsonModule": true,
    "declaration": true,
    "declarationMap": true,
    "sourceMap": true,
    "outDir": "dist",
    "rootDir": "src"
  }
}
```

Root `biome.json`:
```json
{
  "$schema": "https://biomejs.dev/schemas/2.0/schema.json",
  "formatter": {
    "indentStyle": "space",
    "indentWidth": 2
  },
  "linter": {
    "enabled": true,
    "rules": {
      "recommended": true,
      "correctness": { "noUnusedVariables": "error" }
    }
  }
}
```

Each package gets its own `package.json` with `@digital-whiteboard/<name>` naming:
```json
{
  "name": "@digital-whiteboard/shared",
  "version": "0.1.0",
  "type": "module",
  "main": "dist/index.js",
  "types": "dist/index.d.ts",
  "scripts": {
    "build": "tsc",
    "test": "vitest run",
    "lint": "biome check src/"
  }
}
```

**Testing**:
- `Unit: pnpm install succeeds with no errors`
- `Unit: pnpm -r build compiles all packages without TypeScript errors`
- `Unit: biome check returns 0 exit code on all packages`
- `Unit: vitest run finds and executes placeholder test files in each package`

---

#### 1.2 — Shared Type Definitions

**What**: Define all core TypeScript types, Zod validation schemas, and constants shared between client and server.

**Design**:

`packages/shared/src/types/elements.ts`:
```typescript
export const ELEMENT_TYPES = [
  'shape', 'connector', 'text', 'sticky_note',
  'image', 'frame', 'freedraw', 'embed'
] as const;

export type ElementType = typeof ELEMENT_TYPES[number];

export const SHAPE_TYPES = [
  'rectangle', 'ellipse', 'diamond', 'triangle',
  'hexagon', 'star', 'cloud', 'parallelogram'
] as const;

export type ShapeType = typeof SHAPE_TYPES[number];

export interface BaseElement {
  id: string;
  pageId: string;
  elementType: ElementType;
  x: number;
  y: number;
  width: number | null;
  height: number | null;
  rotation: number;
  zIndex: number;
  opacity: number;
  isLocked: boolean;
  parentId: string | null;
  properties: Record<string, unknown>;
  style: Record<string, unknown>;
  crdtVersion: number;
  crdtNonce: number;
  createdBy: string;
  lastEditedBy: string | null;
  createdAt: string;
  updatedAt: string;
}

export interface ShapeProperties {
  shapeType: ShapeType;
  textContent?: string;
  textAlign?: 'left' | 'center' | 'right';
  fontSize?: number;
  fontFamily?: string;
  borderRadius?: number;
}

export interface ShapeStyle {
  fillColor?: string;
  fillStyle?: 'solid' | 'hachure' | 'cross-hatch' | 'none';
  strokeColor: string;
  strokeWidth: number;
  strokeStyle: 'solid' | 'dashed' | 'dotted';
  roughness?: number;
}

export interface ConnectorProperties {
  startElementId: string | null;
  endElementId: string | null;
  startPosition?: 'top' | 'bottom' | 'left' | 'right' | 'auto';
  endPosition?: 'top' | 'bottom' | 'left' | 'right' | 'auto';
  lineType: 'straight' | 'curved' | 'elbowed';
  startCap: 'none' | 'arrow' | 'diamond' | 'circle';
  endCap: 'none' | 'arrow' | 'diamond' | 'circle';
  caption?: string;
  waypoints?: [number, number][];
}

export interface ConnectorStyle {
  strokeColor: string;
  strokeWidth: number;
  strokeStyle: 'solid' | 'dashed' | 'dotted';
}

export interface StickyNoteProperties {
  content: string;
  tag?: string;
}

export interface StickyNoteStyle {
  backgroundColor: string;
  fontSize: number;
  textAlign: 'left' | 'center' | 'right';
}

export interface TextProperties {
  content: string;
  fontSize: number;
  fontFamily: string;
  fontWeight: 'normal' | 'bold';
  fontStyle: 'normal' | 'italic';
  lineHeight: number;
}

export interface TextStyle {
  textColor: string;
}

export interface FreedrawProperties {
  points: [number, number, number][];  // [x, y, pressure]
  smoothing: number;
  taperStart: number;
  taperEnd: number;
}

export interface FreedrawStyle {
  strokeColor: string;
  strokeWidth: number;
}

export interface ImageProperties {
  assetId: string;
  crop?: { x: number; y: number; width: number; height: number };
  objectFit: 'contain' | 'cover' | 'fill';
  altText?: string;
}

export interface FrameProperties {
  title?: string;
  clipContent: boolean;
  showTitle: boolean;
}

export interface FrameStyle {
  backgroundColor: string;
}
```

`packages/shared/src/types/boards.ts`:
```typescript
export interface Board {
  id: string;
  workspaceId: string;
  name: string;
  description: string | null;
  thumbnailUrl: string | null;
  settings: BoardSettings;
  version: number;
  isTemplate: boolean;
  templateId: string | null;
  createdBy: string;
  lastEditedBy: string | null;
  lastEditedAt: string | null;
  createdAt: string;
  updatedAt: string;
}

export interface BoardSettings {
  backgroundColor: string;
  gridEnabled: boolean;
  gridSize: number;
  snapToGrid: boolean;
  showMinimap: boolean;
  exportScale: number;
}

export const DEFAULT_BOARD_SETTINGS: BoardSettings = {
  backgroundColor: '#FFFFFF',
  gridEnabled: false,
  gridSize: 20,
  snapToGrid: true,
  showMinimap: true,
  exportScale: 2,
};

export interface Page {
  id: string;
  boardId: string;
  name: string;
  sortOrder: number;
  createdAt: string;
  updatedAt: string;
}

export interface Workspace {
  id: string;
  organizationId: string;
  name: string;
  description: string | null;
  visibility: 'private' | 'team' | 'organization';
  createdBy: string;
  createdAt: string;
  updatedAt: string;
}
```

`packages/shared/src/types/users.ts`:
```typescript
export interface User {
  id: string;
  email: string;
  displayName: string;
  avatarUrl: string | null;
  authProvider: 'email' | 'google' | 'github' | 'saml';
  preferences: UserPreferences;
  lastLoginAt: string | null;
  createdAt: string;
  updatedAt: string;
}

export interface UserPreferences {
  theme: 'light' | 'dark' | 'system';
  defaultStrokeColor: string;
  gridSnap: boolean;
  cursorColor: string;
}

export interface Organization {
  id: string;
  name: string;
  slug: string;
  plan: 'free' | 'starter' | 'business' | 'enterprise';
  logoUrl: string | null;
  settings: OrganizationSettings;
  createdAt: string;
  updatedAt: string;
}

export interface OrganizationSettings {
  defaultBoardVisibility: 'private' | 'team' | 'organization';
  allowedAuthProviders: string[];
  maxBoardsPerWorkspace: number;
  aiEnabled: boolean;
}

export type OrgRole = 'owner' | 'admin' | 'member' | 'guest';
export type BoardPermission = 'view' | 'comment' | 'edit' | 'admin';
```

`packages/shared/src/types/events.ts`:
```typescript
export interface CursorUpdate {
  userId: string;
  x: number;
  y: number;
  color: string;
  displayName: string;
}

export interface ViewportUpdate {
  userId: string;
  x: number;
  y: number;
  zoom: number;
}

export interface SelectionUpdate {
  userId: string;
  elementIds: string[];
}

export type PresenceEvent =
  | { type: 'cursor'; data: CursorUpdate }
  | { type: 'viewport'; data: ViewportUpdate }
  | { type: 'selection'; data: SelectionUpdate }
  | { type: 'join'; data: { userId: string; displayName: string } }
  | { type: 'leave'; data: { userId: string } };
```

`packages/shared/src/validation/element-schemas.ts`:
```typescript
import { z } from 'zod';

export const shapePropertiesSchema = z.object({
  shapeType: z.enum(['rectangle', 'ellipse', 'diamond', 'triangle', 'hexagon', 'star', 'cloud', 'parallelogram']),
  textContent: z.string().optional(),
  textAlign: z.enum(['left', 'center', 'right']).optional(),
  fontSize: z.number().min(6).max(200).optional(),
  fontFamily: z.string().optional(),
  borderRadius: z.number().min(0).optional(),
});

export const shapeStyleSchema = z.object({
  fillColor: z.string().regex(/^#[0-9A-Fa-f]{6,8}$/).optional(),
  fillStyle: z.enum(['solid', 'hachure', 'cross-hatch', 'none']).optional(),
  strokeColor: z.string().regex(/^#[0-9A-Fa-f]{6,8}$/).default('#000000'),
  strokeWidth: z.number().min(0.5).max(20).default(2),
  strokeStyle: z.enum(['solid', 'dashed', 'dotted']).default('solid'),
  roughness: z.number().min(0).max(2).optional(),
});

export const connectorPropertiesSchema = z.object({
  startElementId: z.string().uuid().nullable(),
  endElementId: z.string().uuid().nullable(),
  startPosition: z.enum(['top', 'bottom', 'left', 'right', 'auto']).optional(),
  endPosition: z.enum(['top', 'bottom', 'left', 'right', 'auto']).optional(),
  lineType: z.enum(['straight', 'curved', 'elbowed']).default('straight'),
  startCap: z.enum(['none', 'arrow', 'diamond', 'circle']).default('none'),
  endCap: z.enum(['none', 'arrow', 'diamond', 'circle']).default('arrow'),
  caption: z.string().optional(),
  waypoints: z.array(z.tuple([z.number(), z.number()])).optional(),
});

export const stickyNotePropertiesSchema = z.object({
  content: z.string().default(''),
  tag: z.string().max(100).optional(),
});

export const baseElementSchema = z.object({
  elementType: z.enum(['shape', 'connector', 'text', 'sticky_note', 'image', 'frame', 'freedraw', 'embed']),
  x: z.number(),
  y: z.number(),
  width: z.number().nullable().optional(),
  height: z.number().nullable().optional(),
  rotation: z.number().default(0),
  opacity: z.number().min(0).max(1).default(1),
  isLocked: z.boolean().default(false),
  parentId: z.string().uuid().nullable().optional(),
  properties: z.record(z.unknown()),
  style: z.record(z.unknown()),
});
```

**Testing**:
- `Unit: BaseElement interface compiles with valid shape element data`
- `Unit: shapePropertiesSchema validates correct shape properties and returns defaults`
- `Unit: shapePropertiesSchema rejects invalid shapeType → ZodError with path 'shapeType'`
- `Unit: shapeStyleSchema rejects non-hex color string → ZodError with path 'fillColor'`
- `Unit: connectorPropertiesSchema accepts null startElementId (unattached connector)`
- `Unit: baseElementSchema provides correct defaults for rotation (0), opacity (1), isLocked (false)`
- `Unit: all element type interfaces are assignable to BaseElement`
- `Unit: BoardSettings defaults match DEFAULT_BOARD_SETTINGS constant`

---

#### 1.3 — Database Schema and Migrations

**What**: Implement the Drizzle ORM schema matching the Hybrid Relational + JSONB data model (Suggestion 3), create initial migration, and set up Docker Compose for local development.

**Design**:

`docker-compose.yml`:
```yaml
services:
  postgres:
    image: postgres:16-alpine
    ports:
      - "5432:5432"
    environment:
      POSTGRES_DB: whiteboard
      POSTGRES_USER: whiteboard
      POSTGRES_PASSWORD: whiteboard_dev
    volumes:
      - pgdata:/var/lib/postgresql/data

  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"

  minio:
    image: minio/minio:latest
    ports:
      - "9000:9000"
      - "9001:9001"
    environment:
      MINIO_ROOT_USER: minioadmin
      MINIO_ROOT_PASSWORD: minioadmin
    command: server /data --console-address ":9001"
    volumes:
      - miniodata:/data

volumes:
  pgdata:
  miniodata:
```

`packages/server/src/db/schema.ts` — Drizzle schema (key excerpt):
```typescript
import { pgTable, uuid, varchar, text, boolean, integer,
         real, doublePrecision, bigint, timestamp, jsonb,
         inet, index, uniqueIndex } from 'drizzle-orm/pg-core';

export const organizations = pgTable('organizations', {
  id: uuid('id').primaryKey().defaultRandom(),
  name: varchar('name', { length: 255 }).notNull(),
  slug: varchar('slug', { length: 100 }).notNull().unique(),
  plan: varchar('plan', { length: 50 }).notNull().default('free'),
  logoUrl: text('logo_url'),
  settings: jsonb('settings').notNull().default({}),
  createdAt: timestamp('created_at', { withTimezone: true }).notNull().defaultNow(),
  updatedAt: timestamp('updated_at', { withTimezone: true }).notNull().defaultNow(),
});

export const users = pgTable('users', {
  id: uuid('id').primaryKey().defaultRandom(),
  email: varchar('email', { length: 255 }).notNull().unique(),
  displayName: varchar('display_name', { length: 255 }).notNull(),
  avatarUrl: text('avatar_url'),
  authProvider: varchar('auth_provider', { length: 50 }).notNull().default('email'),
  authProviderId: varchar('auth_provider_id', { length: 255 }),
  passwordHash: text('password_hash'),
  preferences: jsonb('preferences').notNull().default({}),
  lastLoginAt: timestamp('last_login_at', { withTimezone: true }),
  createdAt: timestamp('created_at', { withTimezone: true }).notNull().defaultNow(),
  updatedAt: timestamp('updated_at', { withTimezone: true }).notNull().defaultNow(),
});

export const organizationMembers = pgTable('organization_members', {
  id: uuid('id').primaryKey().defaultRandom(),
  organizationId: uuid('organization_id').notNull().references(() => organizations.id, { onDelete: 'cascade' }),
  userId: uuid('user_id').notNull().references(() => users.id, { onDelete: 'cascade' }),
  role: varchar('role', { length: 50 }).notNull().default('member'),
  joinedAt: timestamp('joined_at', { withTimezone: true }).notNull().defaultNow(),
}, (table) => [
  uniqueIndex('idx_org_members_unique').on(table.organizationId, table.userId),
]);

export const workspaces = pgTable('workspaces', {
  id: uuid('id').primaryKey().defaultRandom(),
  organizationId: uuid('organization_id').notNull().references(() => organizations.id, { onDelete: 'cascade' }),
  name: varchar('name', { length: 255 }).notNull(),
  description: text('description'),
  visibility: varchar('visibility', { length: 20 }).notNull().default('private'),
  createdBy: uuid('created_by').notNull().references(() => users.id),
  createdAt: timestamp('created_at', { withTimezone: true }).notNull().defaultNow(),
  updatedAt: timestamp('updated_at', { withTimezone: true }).notNull().defaultNow(),
}, (table) => [
  index('idx_workspaces_org').on(table.organizationId),
]);

export const boards = pgTable('boards', {
  id: uuid('id').primaryKey().defaultRandom(),
  workspaceId: uuid('workspace_id').notNull().references(() => workspaces.id, { onDelete: 'cascade' }),
  name: varchar('name', { length: 255 }).notNull(),
  description: text('description'),
  thumbnailUrl: text('thumbnail_url'),
  settings: jsonb('settings').notNull().default({}),
  version: bigint('version', { mode: 'number' }).notNull().default(1),
  isTemplate: boolean('is_template').notNull().default(false),
  templateId: uuid('template_id').references(() => boards.id),
  createdBy: uuid('created_by').notNull().references(() => users.id),
  lastEditedBy: uuid('last_edited_by').references(() => users.id),
  lastEditedAt: timestamp('last_edited_at', { withTimezone: true }),
  createdAt: timestamp('created_at', { withTimezone: true }).notNull().defaultNow(),
  updatedAt: timestamp('updated_at', { withTimezone: true }).notNull().defaultNow(),
}, (table) => [
  index('idx_boards_workspace').on(table.workspaceId),
]);

export const pages = pgTable('pages', {
  id: uuid('id').primaryKey().defaultRandom(),
  boardId: uuid('board_id').notNull().references(() => boards.id, { onDelete: 'cascade' }),
  name: varchar('name', { length: 255 }).notNull().default('Page 1'),
  sortOrder: integer('sort_order').notNull().default(0),
  createdAt: timestamp('created_at', { withTimezone: true }).notNull().defaultNow(),
  updatedAt: timestamp('updated_at', { withTimezone: true }).notNull().defaultNow(),
}, (table) => [
  index('idx_pages_board').on(table.boardId),
]);

export const elements = pgTable('elements', {
  id: uuid('id').primaryKey().defaultRandom(),
  pageId: uuid('page_id').notNull().references(() => pages.id, { onDelete: 'cascade' }),
  elementType: varchar('element_type', { length: 30 }).notNull(),
  x: doublePrecision('x').notNull().default(0),
  y: doublePrecision('y').notNull().default(0),
  width: doublePrecision('width'),
  height: doublePrecision('height'),
  rotation: doublePrecision('rotation').notNull().default(0),
  zIndex: integer('z_index').notNull().default(0),
  opacity: real('opacity').notNull().default(1.0),
  isLocked: boolean('is_locked').notNull().default(false),
  parentId: uuid('parent_id').references(() => elements.id, { onDelete: 'set null' }),
  properties: jsonb('properties').notNull().default({}),
  style: jsonb('style').notNull().default({}),
  crdtVersion: bigint('crdt_version', { mode: 'number' }).notNull().default(0),
  crdtNonce: bigint('crdt_nonce', { mode: 'number' }).notNull().default(0),
  createdBy: uuid('created_by').notNull().references(() => users.id),
  lastEditedBy: uuid('last_edited_by').references(() => users.id),
  createdAt: timestamp('created_at', { withTimezone: true }).notNull().defaultNow(),
  updatedAt: timestamp('updated_at', { withTimezone: true }).notNull().defaultNow(),
}, (table) => [
  index('idx_elements_page').on(table.pageId),
  index('idx_elements_page_zindex').on(table.pageId, table.zIndex),
  index('idx_elements_type').on(table.pageId, table.elementType),
  index('idx_elements_parent').on(table.parentId),
]);

export const elementBindings = pgTable('element_bindings', {
  id: uuid('id').primaryKey().defaultRandom(),
  fromElementId: uuid('from_element_id').notNull().references(() => elements.id, { onDelete: 'cascade' }),
  toElementId: uuid('to_element_id').notNull().references(() => elements.id, { onDelete: 'cascade' }),
  bindingType: varchar('binding_type', { length: 30 }).notNull(),
  properties: jsonb('properties').notNull().default({}),
  createdAt: timestamp('created_at', { withTimezone: true }).notNull().defaultNow(),
}, (table) => [
  index('idx_bindings_from').on(table.fromElementId),
  index('idx_bindings_to').on(table.toElementId),
]);

export const boardPermissions = pgTable('board_permissions', {
  id: uuid('id').primaryKey().defaultRandom(),
  boardId: uuid('board_id').notNull().references(() => boards.id, { onDelete: 'cascade' }),
  granteeType: varchar('grantee_type', { length: 20 }).notNull(),
  granteeId: uuid('grantee_id'),
  permission: varchar('permission', { length: 20 }).notNull().default('view'),
  shareToken: varchar('share_token', { length: 64 }).unique(),
  expiresAt: timestamp('expires_at', { withTimezone: true }),
  createdAt: timestamp('created_at', { withTimezone: true }).notNull().defaultNow(),
}, (table) => [
  index('idx_board_perms_board').on(table.boardId),
]);

export const assets = pgTable('assets', {
  id: uuid('id').primaryKey().defaultRandom(),
  organizationId: uuid('organization_id').notNull().references(() => organizations.id, { onDelete: 'cascade' }),
  filename: varchar('filename', { length: 255 }).notNull(),
  mimeType: varchar('mime_type', { length: 100 }).notNull(),
  fileSizeBytes: bigint('file_size_bytes', { mode: 'number' }).notNull(),
  storageKey: text('storage_key').notNull(),
  width: integer('width'),
  height: integer('height'),
  uploadedBy: uuid('uploaded_by').notNull().references(() => users.id),
  createdAt: timestamp('created_at', { withTimezone: true }).notNull().defaultNow(),
});

export const comments = pgTable('comments', {
  id: uuid('id').primaryKey().defaultRandom(),
  boardId: uuid('board_id').notNull().references(() => boards.id, { onDelete: 'cascade' }),
  elementId: uuid('element_id').references(() => elements.id, { onDelete: 'cascade' }),
  parentId: uuid('parent_id').references(() => comments.id, { onDelete: 'cascade' }),
  authorId: uuid('author_id').notNull().references(() => users.id),
  content: text('content').notNull(),
  isResolved: boolean('is_resolved').notNull().default(false),
  pinX: doublePrecision('pin_x'),
  pinY: doublePrecision('pin_y'),
  createdAt: timestamp('created_at', { withTimezone: true }).notNull().defaultNow(),
  updatedAt: timestamp('updated_at', { withTimezone: true }).notNull().defaultNow(),
}, (table) => [
  index('idx_comments_board').on(table.boardId),
  index('idx_comments_element').on(table.elementId),
]);

export const templates = pgTable('templates', {
  id: uuid('id').primaryKey().defaultRandom(),
  category: varchar('category', { length: 100 }).notNull(),
  boardId: uuid('board_id').notNull().references(() => boards.id),
  name: varchar('name', { length: 255 }).notNull(),
  description: text('description'),
  thumbnailUrl: text('thumbnail_url'),
  isOfficial: boolean('is_official').notNull().default(false),
  isPublic: boolean('is_public').notNull().default(false),
  tags: text('tags').array().notNull().default([]),
  useCount: bigint('use_count', { mode: 'number' }).notNull().default(0),
  createdBy: uuid('created_by').notNull().references(() => users.id),
  createdAt: timestamp('created_at', { withTimezone: true }).notNull().defaultNow(),
});

export const aiRequests = pgTable('ai_requests', {
  id: uuid('id').primaryKey().defaultRandom(),
  boardId: uuid('board_id').notNull().references(() => boards.id, { onDelete: 'cascade' }),
  userId: uuid('user_id').notNull().references(() => users.id),
  requestType: varchar('request_type', { length: 50 }).notNull(),
  prompt: text('prompt').notNull(),
  config: jsonb('config').notNull().default({}),
  status: varchar('status', { length: 20 }).notNull().default('pending'),
  result: jsonb('result'),
  errorMessage: text('error_message'),
  createdAt: timestamp('created_at', { withTimezone: true }).notNull().defaultNow(),
  completedAt: timestamp('completed_at', { withTimezone: true }),
}, (table) => [
  index('idx_ai_requests_board').on(table.boardId),
]);

export const boardVersions = pgTable('board_versions', {
  id: uuid('id').primaryKey().defaultRandom(),
  boardId: uuid('board_id').notNull().references(() => boards.id, { onDelete: 'cascade' }),
  versionNumber: bigint('version_number', { mode: 'number' }).notNull(),
  name: varchar('name', { length: 255 }),
  snapshot: jsonb('snapshot').notNull(),
  createdBy: uuid('created_by').notNull().references(() => users.id),
  createdAt: timestamp('created_at', { withTimezone: true }).notNull().defaultNow(),
}, (table) => [
  index('idx_versions_board').on(table.boardId),
]);

export const auditLog = pgTable('audit_log', {
  id: uuid('id').primaryKey().defaultRandom(),
  organizationId: uuid('organization_id').notNull(),
  actorId: uuid('actor_id'),
  action: varchar('action', { length: 100 }).notNull(),
  resourceType: varchar('resource_type', { length: 50 }).notNull(),
  resourceId: uuid('resource_id').notNull(),
  details: jsonb('details'),
  ipAddress: inet('ip_address'),
  createdAt: timestamp('created_at', { withTimezone: true }).notNull().defaultNow(),
}, (table) => [
  index('idx_audit_org_time').on(table.organizationId, table.createdAt),
  index('idx_audit_resource').on(table.resourceType, table.resourceId),
]);

export const integrations = pgTable('integrations', {
  id: uuid('id').primaryKey().defaultRandom(),
  organizationId: uuid('organization_id').notNull().references(() => organizations.id, { onDelete: 'cascade' }),
  provider: varchar('provider', { length: 50 }).notNull(),
  config: jsonb('config').notNull().default({}),
  credentials: jsonb('credentials').notNull().default({}),
  enabled: boolean('enabled').notNull().default(true),
  createdAt: timestamp('created_at', { withTimezone: true }).notNull().defaultNow(),
  updatedAt: timestamp('updated_at', { withTimezone: true }).notNull().defaultNow(),
});

export const webhooks = pgTable('webhooks', {
  id: uuid('id').primaryKey().defaultRandom(),
  organizationId: uuid('organization_id').notNull().references(() => organizations.id, { onDelete: 'cascade' }),
  url: text('url').notNull(),
  events: text('events').array().notNull(),
  secret: text('secret').notNull(),
  enabled: boolean('enabled').notNull().default(true),
  createdAt: timestamp('created_at', { withTimezone: true }).notNull().defaultNow(),
});
```

`packages/server/src/config.ts`:
```typescript
import { z } from 'zod';

const envSchema = z.object({
  NODE_ENV: z.enum(['development', 'production', 'test']).default('development'),
  PORT: z.coerce.number().default(3000),
  DATABASE_URL: z.string().default('postgresql://whiteboard:whiteboard_dev@localhost:5432/whiteboard'),
  REDIS_URL: z.string().default('redis://localhost:6379'),
  S3_ENDPOINT: z.string().default('http://localhost:9000'),
  S3_ACCESS_KEY: z.string().default('minioadmin'),
  S3_SECRET_KEY: z.string().default('minioadmin'),
  S3_BUCKET: z.string().default('whiteboard-assets'),
  SESSION_SECRET: z.string().min(32).default('development-secret-change-in-production!!'),
  CORS_ORIGIN: z.string().default('http://localhost:5173'),
});

export type Config = z.infer<typeof envSchema>;
export const config = envSchema.parse(process.env);
```

**Testing**:
- `Unit: docker-compose up creates PostgreSQL, Redis, and MinIO containers successfully`
- `Integration: drizzle-kit push applies schema to PostgreSQL without errors`
- `Integration: insert a row into organizations → select returns the row with defaults applied`
- `Integration: insert element with JSONB properties → select returns properties as parsed JSON`
- `Integration: FK constraint prevents inserting element with non-existent page_id`
- `Integration: ON DELETE CASCADE removes elements when parent page is deleted`
- `Unit: config.ts validates required environment variables and applies defaults`
- `Unit: config.ts throws for missing SESSION_SECRET in production mode`

---

## Phase 2: Canvas Rendering Engine

### Purpose
Build the core canvas rendering engine that can display shapes, connectors, text, sticky notes, and freedraw strokes on an HTML5 Canvas element with pan, zoom, and hit-testing. After this phase, a standalone React page can render a board from a JSON fixture and support basic viewport navigation — no networking or server required.

### Tasks

#### 2.1 — Canvas Renderer Core

**What**: Implement the main rendering loop that draws elements on a 2D canvas context with double-buffering and viewport transforms.

**Design**:

`packages/canvas/src/renderer/CanvasRenderer.ts`:
```typescript
export interface CanvasRendererOptions {
  canvas: HTMLCanvasElement;
  devicePixelRatio?: number;
}

export interface Viewport {
  x: number;        // pan offset X (world coordinates)
  y: number;        // pan offset Y (world coordinates)
  zoom: number;     // zoom level (1.0 = 100%)
  width: number;    // viewport width in screen pixels
  height: number;   // viewport height in screen pixels
}

export class CanvasRenderer {
  private ctx: CanvasRenderingContext2D;
  private viewport: Viewport;
  private elements: BaseElement[];
  private animationFrameId: number | null;
  private dirty: boolean;

  constructor(options: CanvasRendererOptions);

  setViewport(viewport: Viewport): void;
  setElements(elements: BaseElement[]): void;
  markDirty(): void;
  render(): void;        // single frame render
  startLoop(): void;     // requestAnimationFrame loop
  stopLoop(): void;
  destroy(): void;

  // Coordinate transforms
  screenToWorld(screenX: number, screenY: number): { x: number; y: number };
  worldToScreen(worldX: number, worldY: number): { x: number; y: number };

  // Hit testing
  elementAtPoint(worldX: number, worldY: number): BaseElement | null;
  elementsInRect(x: number, y: number, w: number, h: number): BaseElement[];
}
```

The render loop:
1. Clear canvas
2. Apply viewport transform (translate + scale) to canvas context
3. Determine visible bounds via `ViewportCulling`
4. Query `QuadTree` for elements intersecting visible bounds
5. Sort by `zIndex`
6. Delegate each element to its type-specific renderer
7. Draw selection handles if any elements are selected
8. Draw grid if enabled

**Testing**:
- `Unit: screenToWorld(400, 300) with zoom=2 and pan=(100, 50) → { x: 300, y: 200 }`
- `Unit: worldToScreen(300, 200) with zoom=2 and pan=(100, 50) → { x: 400, y: 300 }`
- `Unit: setElements([...10 elements]) → render() calls context drawing methods for visible elements only`
- `Unit: elementAtPoint returns topmost (highest zIndex) element whose bounding box contains the point`
- `Unit: elementsInRect returns all elements intersecting the selection rectangle`
- `Fixture: render sample-board.json → no errors, canvas drawing calls match expected count`

---

#### 2.2 — Shape and Element Renderers

**What**: Implement type-specific renderers for shapes, connectors, text, sticky notes, frames, freedraw strokes, and images.

**Design**:

Each renderer implements a common interface:
```typescript
export interface ElementRenderer<P = Record<string, unknown>, S = Record<string, unknown>> {
  render(ctx: CanvasRenderingContext2D, element: BaseElement, props: P, style: S): void;
  getBounds(element: BaseElement, props: P): { x: number; y: number; width: number; height: number };
  hitTest(element: BaseElement, props: P, worldX: number, worldY: number): boolean;
}
```

`ShapeRenderer` handles fill (solid, hachure, cross-hatch), stroke, optional text centering, border-radius for rectangles, and the roughness parameter for hand-drawn style (using rough.js-style strokes when `roughness > 0`).

`ConnectorRenderer` draws lines between elements using their connection points, with straight, curved (cubic bezier), or elbowed (orthogonal) routing. Arrow/diamond/circle caps are drawn at endpoints.

`StickyNoteRenderer` draws a colored rectangle with rounded corners, shadow, and centered text with word wrapping.

`FreedrawRenderer` draws pen strokes from the points array using quadratic bezier curves for smoothing, with pressure-sensitive stroke width.

**Testing**:
- `Unit: ShapeRenderer.render with shapeType='rectangle' calls ctx.fillRect and ctx.strokeRect`
- `Unit: ShapeRenderer.render with shapeType='ellipse' calls ctx.ellipse`
- `Unit: ShapeRenderer.hitTest with point inside shape → true`
- `Unit: ShapeRenderer.hitTest with point outside shape → false`
- `Unit: ConnectorRenderer.render with lineType='elbowed' → draws orthogonal path segments`
- `Unit: ConnectorRenderer.render with endCap='arrow' → draws arrowhead triangle`
- `Unit: StickyNoteRenderer.render wraps text that exceeds note width`
- `Unit: FreedrawRenderer.render with 3 points → draws smooth quadratic bezier`
- `Unit: FreedrawRenderer.render with pressure data → varies stroke width along path`

---

#### 2.3 — Spatial Indexing and Viewport Culling

**What**: Implement a QuadTree for O(log n) hit-testing and a viewport culling system that skips rendering off-screen elements.

**Design**:

```typescript
export interface BoundingBox {
  x: number;
  y: number;
  width: number;
  height: number;
}

export class QuadTree<T extends { id: string } & BoundingBox> {
  constructor(bounds: BoundingBox, maxItems?: number, maxDepth?: number);

  insert(item: T): void;
  remove(id: string): boolean;
  update(item: T): void;              // remove + reinsert
  query(region: BoundingBox): T[];     // all items intersecting region
  queryPoint(x: number, y: number): T[];
  clear(): void;
  get size(): number;
}

export class ViewportCulling {
  constructor(margin?: number);  // extra margin in world units

  getVisibleBounds(viewport: Viewport): BoundingBox;
  isVisible(element: BoundingBox, viewport: Viewport): boolean;
}
```

**Testing**:
- `Unit: insert 1000 elements → query a small region returns only elements in that region (not all 1000)`
- `Unit: queryPoint(150, 150) on tree with one element at (100, 100, 100, 100) → returns that element`
- `Unit: queryPoint(250, 250) on same tree → returns empty array`
- `Unit: update element position → subsequent query reflects new position`
- `Unit: remove element → subsequent query no longer returns it`
- `Unit: ViewportCulling.isVisible returns false for element entirely outside viewport`
- `Unit: ViewportCulling.isVisible returns true for element partially overlapping viewport`
- `Perf: query on QuadTree with 10,000 elements completes in under 1ms`

---

#### 2.4 — Pan, Zoom, and Grid

**What**: Implement viewport pan (click-drag or scroll), zoom (pinch or scroll-wheel), and an optional snap grid.

**Design**:

```typescript
export class PanZoomManager {
  private viewport: Viewport;
  private minZoom: number;   // 0.1
  private maxZoom: number;   // 10.0

  constructor(canvas: HTMLCanvasElement, options?: { minZoom?: number; maxZoom?: number });

  onWheel(event: WheelEvent): Viewport;           // zoom toward cursor
  onPointerDown(event: PointerEvent): void;        // start pan
  onPointerMove(event: PointerEvent): Viewport | null;  // continue pan
  onPointerUp(event: PointerEvent): void;
  onPinchStart(event: TouchEvent): void;
  onPinchMove(event: TouchEvent): Viewport | null;

  zoomTo(zoom: number, centerX?: number, centerY?: number): Viewport;
  panTo(x: number, y: number): Viewport;
  fitToContent(bounds: BoundingBox, padding?: number): Viewport;

  getViewport(): Viewport;
}

export class SnapGrid {
  constructor(gridSize: number, enabled: boolean);

  snap(x: number, y: number): { x: number; y: number };
  snapSize(width: number, height: number): { width: number; height: number };
  render(ctx: CanvasRenderingContext2D, viewport: Viewport): void;
}
```

**Testing**:
- `Unit: onWheel with deltaY < 0 → zoom increases`
- `Unit: onWheel with deltaY > 0 → zoom decreases`
- `Unit: zoom does not exceed maxZoom (10.0)`
- `Unit: zoom does not go below minZoom (0.1)`
- `Unit: zoomTo(2.0, centerX, centerY) → viewport.x and viewport.y adjusted to keep center point stable`
- `Unit: fitToContent with bounds (100, 100, 500, 300) → viewport centers on content with padding`
- `Unit: SnapGrid.snap(23, 47) with gridSize=20 → { x: 20, y: 40 }`
- `Unit: SnapGrid.snap(30, 50) with gridSize=20 → { x: 40, y: 60 } (rounds to nearest)`
- `Unit: SnapGrid.render draws grid lines only within visible viewport bounds`

---

## Phase 3: CRDT Sync Layer and WebSocket Server

### Purpose
Implement real-time collaborative editing using Yjs CRDTs. After this phase, multiple browser tabs can connect to the same board and see each other's changes in real time — creating, moving, editing, and deleting elements with automatic conflict resolution.

### Tasks

#### 3.1 — Yjs Board Document Structure

**What**: Define how a whiteboard board is represented as a Yjs document, mapping elements to Y.Map entries within a Y.Map keyed by page ID.

**Design**:

```typescript
import * as Y from 'yjs';

/**
 * Board document structure in Yjs:
 *
 * Y.Doc
 * ├── boardMeta: Y.Map          { name, description, settings, version }
 * ├── pages: Y.Map<Y.Map>       keyed by page ID
 * │   └── [pageId]: Y.Map       { name, sortOrder }
 * └── elements: Y.Map<Y.Map>    keyed by element ID
 *     └── [elementId]: Y.Map    { pageId, elementType, x, y, width, height, rotation,
 *                                  zIndex, opacity, isLocked, parentId,
 *                                  properties: Y.Map, style: Y.Map,
 *                                  createdBy, createdAt }
 */

export class BoardDocument {
  readonly doc: Y.Doc;
  readonly boardMeta: Y.Map<unknown>;
  readonly pages: Y.Map<Y.Map<unknown>>;
  readonly elements: Y.Map<Y.Map<unknown>>;

  constructor(doc?: Y.Doc);

  // Element CRUD — these produce Yjs operations that sync automatically
  createElement(pageId: string, elementType: ElementType, data: Partial<BaseElement>): string;
  updateElement(elementId: string, updates: Partial<BaseElement>): void;
  updateElementProperties(elementId: string, props: Partial<Record<string, unknown>>): void;
  updateElementStyle(elementId: string, style: Partial<Record<string, unknown>>): void;
  moveElement(elementId: string, x: number, y: number): void;
  resizeElement(elementId: string, width: number, height: number): void;
  deleteElement(elementId: string): void;
  deleteElements(elementIds: string[]): void;

  // Batch operations (transacted)
  batchMoveElements(elementIds: string[], deltaX: number, deltaY: number): void;

  // Page operations
  createPage(name?: string): string;
  renamePage(pageId: string, name: string): void;
  deletePage(pageId: string): void;

  // Serialization
  getElementsForPage(pageId: string): BaseElement[];
  getAllElements(): BaseElement[];
  toJSON(): object;
  static fromJSON(data: object): BoardDocument;
}
```

**Testing**:
- `Unit: createElement('page-1', 'shape', { x: 100, y: 200 }) → element added to elements Y.Map`
- `Unit: updateElement sets properties on existing Y.Map entry`
- `Unit: deleteElement removes entry from elements Y.Map`
- `Unit: batchMoveElements applies delta to all specified element positions in a single transaction`
- `Unit: two BoardDocuments synced via Y.applyUpdate → createElement on doc1 appears in doc2`
- `Unit: concurrent moves on different elements merge without conflict`
- `Unit: concurrent edits to same element's different properties merge correctly (last-writer-wins per property)`
- `Unit: getElementsForPage filters to elements matching the specified pageId`
- `Unit: toJSON → fromJSON round-trip preserves all element data`

---

#### 3.2 — WebSocket Server with y-websocket

**What**: Implement a WebSocket server that manages Yjs document rooms per board, authenticates connections, and persists document state to PostgreSQL.

**Design**:

```typescript
import { WebSocketServer } from 'ws';

export interface RoomOptions {
  persistenceInterval: number;  // ms between DB saves (default: 30000)
  gcEnabled: boolean;           // Yjs garbage collection
}

export class WhiteboardWSServer {
  constructor(options: {
    server: http.Server;
    authenticate: (token: string) => Promise<{ userId: string; boardId: string; permission: BoardPermission } | null>;
    persistence: PersistenceAdapter;
    redis: RedisClient;          // for multi-server pub-sub
  });

  // Lifecycle
  start(): void;
  stop(): Promise<void>;

  // Metrics
  getActiveRooms(): string[];
  getConnectionCount(boardId: string): number;
}

export class RoomManager {
  constructor(persistence: PersistenceAdapter, redis: RedisClient);

  getOrCreateRoom(boardId: string): Promise<Y.Doc>;
  closeRoom(boardId: string): Promise<void>;
  persistRoom(boardId: string): Promise<void>;
  broadcastPresence(boardId: string, event: PresenceEvent): void;
}

export class PersistenceAdapter {
  constructor(db: DrizzleClient);

  // Load Yjs document state from DB (latest snapshot + incremental updates)
  loadDocument(boardId: string): Promise<Uint8Array | null>;
  // Save Yjs document state to DB
  saveDocument(boardId: string, state: Uint8Array, version: number): Promise<void>;
  // Save element snapshots for REST API queries
  syncElementsToDb(boardId: string, elements: BaseElement[]): Promise<void>;
}
```

Connection flow:
1. Client connects to `ws://host/ws/:boardId?token=<jwt>`
2. Server validates JWT, extracts userId and boardId
3. Server checks board permissions (view/comment/edit)
4. If authorized, joins the Yjs room for that board
5. Server loads document from DB (or creates new)
6. Client receives initial state via Yjs sync protocol
7. Subsequent updates flow bidirectionally over WebSocket
8. Every 30 seconds, server persists document state to PostgreSQL

**Testing**:
- `Integration (mocked auth): valid token → connection accepted, initial sync sent`
- `Integration (mocked auth): invalid token → connection rejected with 401`
- `Integration (mocked auth): token with 'view' permission → connection accepted but writes rejected`
- `Integration: two clients connect to same board → changes on client A appear on client B within 100ms`
- `Integration: client disconnects → room stays open for remaining clients`
- `Integration: all clients disconnect → room persisted and closed after timeout`
- `Integration: persistence saves document state → reload produces identical document`
- `Integration: syncElementsToDb updates elements table rows to match Yjs document state`

---

#### 3.3 — Presence and Cursors

**What**: Implement the Yjs Awareness protocol for broadcasting cursor positions, viewport state, and active selections to all connected users.

**Design**:

```typescript
import { Awareness } from 'y-protocols/awareness';

export interface AwarenessState {
  userId: string;
  displayName: string;
  cursorColor: string;
  cursor: { x: number; y: number } | null;
  selection: string[];  // selected element IDs
  viewport: { x: number; y: number; zoom: number };
}

export class AwarenessProtocol {
  private awareness: Awareness;

  constructor(doc: Y.Doc, userId: string, displayName: string, cursorColor: string);

  setCursor(x: number, y: number): void;
  clearCursor(): void;
  setSelection(elementIds: string[]): void;
  setViewport(x: number, y: number, zoom: number): void;

  getOtherUsers(): AwarenessState[];

  onUpdate(callback: (states: AwarenessState[]) => void): () => void;

  destroy(): void;
}
```

Cursor updates are throttled to 50ms intervals to avoid flooding the WebSocket. The server relays awareness updates via Redis pub-sub for multi-server deployments.

**Testing**:
- `Unit: setCursor(100, 200) → awareness state contains cursor { x: 100, y: 200 }`
- `Unit: clearCursor → awareness state cursor is null`
- `Unit: setSelection(['elem-1', 'elem-2']) → awareness state contains those IDs`
- `Unit: getOtherUsers returns all connected users except self`
- `Integration: user A sets cursor → user B receives cursor update via awareness callback within 100ms`
- `Unit: cursor updates are throttled — rapid setCursor calls result in at most 1 update per 50ms`

---

#### 3.4 — Undo/Redo

**What**: Implement per-user undo/redo using Yjs UndoManager, scoped so each user undoes only their own actions.

**Design**:

```typescript
export class UndoRedoManager {
  private undoManager: Y.UndoManager;

  constructor(doc: BoardDocument, userId: string);

  undo(): void;
  redo(): void;
  canUndo(): boolean;
  canRedo(): boolean;

  // Track specific element types for undo
  addTrackedOrigin(origin: string): void;

  onStackChange(callback: (canUndo: boolean, canRedo: boolean) => void): () => void;

  destroy(): void;
}
```

The UndoManager is scoped to the current user's client ID as the transaction origin. This means pressing Ctrl+Z only undoes the current user's operations, not other collaborators'. Stack changes emit events so the UI can enable/disable undo/redo buttons.

**Testing**:
- `Unit: create element → undo → element removed`
- `Unit: create element → undo → redo → element restored`
- `Unit: user A creates element, user B moves it → user A undo → element removed (user A's action undone)`
- `Unit: user A creates element, user B moves it → user B undo → element back to original position (user B's move undone, user A's create intact)`
- `Unit: canUndo returns false on empty stack`
- `Unit: onStackChange fires when stack changes`

---

## Phase 4: API Server and Authentication

### Purpose
Build the Hono API server with authentication (email/password and OAuth), board/workspace CRUD, and permission management. After this phase, users can register, log in, create organizations and workspaces, create and share boards, and manage permissions — the full account and collaboration infrastructure.

### Tasks

#### 4.1 — Authentication System

**What**: Implement email/password registration, login, session management with Lucia, and OAuth via Arctic (Google, GitHub).

**Design**:

```typescript
// Route definitions
// POST /api/auth/register
interface RegisterRequest {
  email: string;
  password: string;
  displayName: string;
}
interface RegisterResponse {
  user: User;
  sessionToken: string;
}

// POST /api/auth/login
interface LoginRequest {
  email: string;
  password: string;
}
interface LoginResponse {
  user: User;
  sessionToken: string;
}

// GET /api/auth/oauth/:provider  → redirects to OAuth provider
// GET /api/auth/oauth/:provider/callback  → handles OAuth callback

// POST /api/auth/logout
// GET /api/auth/me → current user from session

// Session middleware
export function authMiddleware(): MiddlewareHandler;
// Returns 401 if no valid session; sets c.var.user and c.var.session
```

Password hashing uses Argon2id. Sessions are stored in PostgreSQL via Lucia's PostgreSQL adapter. Session tokens are sent as HTTP-only cookies with `SameSite=Lax`.

**Testing**:
- `Integration: POST /api/auth/register with valid data → 201, user created, session cookie set`
- `Integration: POST /api/auth/register with existing email → 409 Conflict`
- `Integration: POST /api/auth/register with weak password (<8 chars) → 400 validation error`
- `Integration: POST /api/auth/login with correct credentials → 200, session cookie set`
- `Integration: POST /api/auth/login with wrong password → 401`
- `Integration: GET /api/auth/me with valid session → 200, returns user`
- `Integration: GET /api/auth/me without session → 401`
- `Integration: POST /api/auth/logout → session invalidated, cookie cleared`
- `Integration: GET /api/auth/oauth/google → 302 redirect to Google OAuth URL`
- `Integration (mocked OAuth): callback with valid code → user created/linked, session set, redirect to app`

---

#### 4.2 — Organization and Workspace CRUD

**What**: Implement REST endpoints for creating, listing, updating, and deleting organizations and workspaces with role-based access.

**Design**:

```typescript
// Organizations
// POST   /api/organizations                → create org (creator becomes owner)
// GET    /api/organizations                → list user's organizations
// GET    /api/organizations/:id            → get org details
// PATCH  /api/organizations/:id            → update org (admin+)
// DELETE /api/organizations/:id            → delete org (owner only)
// POST   /api/organizations/:id/members    → invite member
// GET    /api/organizations/:id/members    → list members
// PATCH  /api/organizations/:id/members/:userId → change member role
// DELETE /api/organizations/:id/members/:userId → remove member

// Workspaces
// POST   /api/workspaces                   → create workspace in org
// GET    /api/workspaces?orgId=:id         → list workspaces in org
// GET    /api/workspaces/:id               → get workspace details
// PATCH  /api/workspaces/:id               → update workspace
// DELETE /api/workspaces/:id               → delete workspace

// Permission checks via PermissionService:
export class PermissionService {
  canManageOrg(userId: string, orgId: string): Promise<boolean>;
  canViewWorkspace(userId: string, workspaceId: string): Promise<boolean>;
  canEditBoard(userId: string, boardId: string): Promise<boolean>;
  canAdminBoard(userId: string, boardId: string): Promise<boolean>;
  getBoardPermission(userId: string, boardId: string): Promise<BoardPermission | null>;
}
```

**Testing**:
- `Integration: POST /api/organizations → 201, org created, user is owner`
- `Integration: GET /api/organizations returns only orgs the user belongs to`
- `Integration: PATCH /api/organizations/:id as member → 403 Forbidden`
- `Integration: POST /api/organizations/:id/members with valid email → member added with 'member' role`
- `Integration: DELETE /api/organizations/:id as non-owner → 403`
- `Integration: POST /api/workspaces → 201, workspace created`
- `Integration: GET /api/workspaces?orgId=:id → returns workspaces visible to user based on visibility setting`

---

#### 4.3 — Board CRUD and Sharing

**What**: Implement board creation, listing, update, deletion, and link-based sharing with permission levels.

**Design**:

```typescript
// Boards
// POST   /api/boards                       → create board in workspace
// GET    /api/boards?workspaceId=:id       → list boards in workspace
// GET    /api/boards/:id                   → get board details
// PATCH  /api/boards/:id                   → update board metadata
// DELETE /api/boards/:id                   → delete board (admin only)
// POST   /api/boards/:id/duplicate         → duplicate board

// Sharing
// POST   /api/boards/:id/share             → create share link
// GET    /api/boards/:id/share             → list active share links
// DELETE /api/boards/:id/share/:tokenId    → revoke share link

// POST /api/boards/:id/share request:
interface CreateShareLinkRequest {
  permission: 'view' | 'comment' | 'edit';
  expiresInHours?: number;  // null = never expires
}
interface CreateShareLinkResponse {
  shareUrl: string;  // https://app.example.com/board/:boardId?token=<token>
  token: string;
  permission: string;
  expiresAt: string | null;
}

// Guest access: GET /api/boards/:boardId/guest?token=<share_token>
// Returns board data if token is valid and not expired
```

Board creation auto-creates a default page ("Page 1") within the board.

**Testing**:
- `Integration: POST /api/boards → 201, board created with default page`
- `Integration: GET /api/boards/:id → 200, returns board with settings and page list`
- `Integration: DELETE /api/boards/:id as non-admin → 403`
- `Integration: POST /api/boards/:id/share → returns share URL with token`
- `Integration: GET /api/boards/:id/guest with valid token → 200, returns board data`
- `Integration: GET /api/boards/:id/guest with expired token → 403`
- `Integration: GET /api/boards/:id/guest with revoked token → 403`
- `Integration: POST /api/boards/:id/duplicate → new board with copied elements and pages`

---

## Phase 5: React Frontend — Board Editor

### Purpose
Build the React single-page application that ties together the canvas renderer, CRDT sync, and API server into a fully interactive board editor. After this phase, users can log in, create boards, draw shapes, move elements, see other users' cursors, and have everything persist and sync in real time.

### Tasks

#### 5.1 — Application Shell and Routing

**What**: Set up the React app with Vite, routing (React Router), state management (Zustand), and the workspace/board listing pages.

**Design**:

```typescript
// Route structure
// /login                → LoginPage
// /register             → RegisterPage
// /                     → WorkspacePage (default org/workspace)
// /org/:orgId           → WorkspacePage
// /workspace/:wsId      → BoardListPage
// /board/:boardId       → BoardEditorPage
// /board/:boardId?token=<token> → BoardEditorPage (guest access)

// Zustand stores
interface BoardStore {
  board: Board | null;
  pages: Page[];
  currentPageId: string | null;
  elements: Map<string, BaseElement>;
  selectedElementIds: Set<string>;

  setBoard(board: Board, pages: Page[]): void;
  setCurrentPage(pageId: string): void;
  setElements(elements: BaseElement[]): void;
  selectElements(ids: string[]): void;
  clearSelection(): void;
}

interface ToolStore {
  activeTool: 'select' | 'shape' | 'text' | 'sticky' | 'connector' | 'pen' | 'pan';
  shapeType: ShapeType;
  strokeColor: string;
  fillColor: string;
  strokeWidth: number;

  setTool(tool: string): void;
  setShapeType(type: ShapeType): void;
}

interface UIStore {
  showPropertyPanel: boolean;
  showLayerPanel: boolean;
  showMinimap: boolean;
  showComments: boolean;

  togglePanel(panel: string): void;
}
```

**Testing**:
- `E2E: navigate to / without auth → redirected to /login`
- `E2E: login with valid credentials → redirected to workspace page`
- `E2E: navigate to /board/:id → board editor loads with canvas`
- `E2E: navigate to /board/:id?token=<valid> → guest access loads board in view mode`
- `Unit: BoardStore.selectElements updates selectedElementIds`
- `Unit: ToolStore.setTool updates activeTool and resets dependent state`

---

#### 5.2 — Board Canvas Component

**What**: Build the main `BoardCanvas` React component that integrates the canvas renderer, CRDT sync, and interaction tools.

**Design**:

```typescript
interface BoardCanvasProps {
  boardId: string;
  pageId: string;
  permission: BoardPermission;  // controls whether editing is allowed
}

// BoardCanvas lifecycle:
// 1. Mount → connect to WebSocket (useYjsSync hook)
// 2. Yjs document sync → populate elements store
// 3. CanvasRenderer renders elements to <canvas>
// 4. Pointer events dispatched to active tool handler
// 5. Tool handler mutates BoardDocument (Yjs operations)
// 6. Yjs sync propagates changes to server and other clients
// 7. Elements store updates → CanvasRenderer re-renders

// useYjsSync hook
function useYjsSync(boardId: string, token: string): {
  doc: BoardDocument;
  awareness: AwarenessProtocol;
  connected: boolean;
  synced: boolean;
  undoManager: UndoRedoManager;
};

// useCanvas hook
function useCanvas(
  canvasRef: RefObject<HTMLCanvasElement>,
  elements: BaseElement[],
  selectedIds: Set<string>,
): {
  renderer: CanvasRenderer;
  viewport: Viewport;
  panZoom: PanZoomManager;
};
```

**Testing**:
- `E2E: open board → canvas renders with existing elements visible`
- `E2E: select shape tool → click and drag on canvas → shape appears`
- `E2E: click on existing shape → selection handles appear`
- `E2E: drag selected shape → shape moves, position updates in real time`
- `E2E: open same board in two tabs → shape created in tab 1 appears in tab 2`
- `E2E: guest with view permission → cannot create or move elements`
- `E2E: Ctrl+Z → last action undone`
- `E2E: Ctrl+Shift+Z → undone action redone`

---

#### 5.3 — Toolbar and Property Panel

**What**: Build the toolbar for selecting tools/shapes and the property panel for editing selected element properties (color, stroke, text, etc.).

**Design**:

The Toolbar renders horizontally at the top of the canvas:
- Select (pointer) tool
- Shape tool with dropdown: rectangle, ellipse, diamond, triangle, etc.
- Text tool
- Sticky note tool
- Connector tool
- Pen (freedraw) tool
- Pan (hand) tool

The PropertyPanel renders as a right-side panel when elements are selected:
- Fill color picker
- Stroke color picker + width + style (solid/dashed/dotted)
- Text properties (font, size, weight, alignment) — shown only for text-bearing elements
- Opacity slider
- Lock/unlock toggle
- Delete button
- Z-order controls (bring forward, send backward, bring to front, send to back)

Property changes update the Yjs document directly, so they sync in real time.

**Testing**:
- `E2E: click shape tool → shape dropdown appears with options`
- `E2E: select rectangle → click and drag on canvas → rectangle created`
- `E2E: select element → property panel appears with current fill/stroke values`
- `E2E: change fill color in property panel → element updates on canvas immediately`
- `E2E: change stroke to dashed → element renders with dashed stroke`
- `E2E: click delete → element removed from canvas`
- `E2E: click bring to front → element rendered above all others`

---

#### 5.4 — Presence Cursors and User Indicators

**What**: Render other users' cursors, display names, and selection highlights on the canvas.

**Design**:

```typescript
interface PresenceCursorsProps {
  awareness: AwarenessProtocol;
  viewport: Viewport;
}
```

`PresenceCursors` is a React component overlaid on the canvas. It renders:
- A colored cursor arrow for each connected user (using their `cursorColor`)
- The user's `displayName` as a label below the cursor
- A colored border around elements selected by other users

Cursor positions are in world coordinates and transformed to screen coordinates using the viewport. Cursors are rendered in a separate overlay `<div>` using CSS transforms (not on the canvas itself) for performance — DOM elements are cheaper to animate than redrawing the canvas.

**Testing**:
- `E2E: two users on same board → user A sees user B's cursor moving`
- `E2E: user B selects an element → user A sees colored selection border on that element`
- `E2E: user B disconnects → cursor and selection highlights disappear`
- `Unit: PresenceCursors renders one cursor per awareness state`
- `Unit: cursor position transforms correctly with viewport zoom and pan`

---

## Phase 6: Comments and Export

### Purpose
Add asynchronous collaboration through comment threads on elements and board-level comments, plus export to PNG, SVG, and PDF. After this phase, teams can have discussions pinned to specific diagram elements and export boards for use outside the tool.

### Tasks

#### 6.1 — Comment System

**What**: Implement comment threads that can be pinned to elements or canvas positions, with threaded replies and resolution.

**Design**:

```typescript
// API endpoints
// POST   /api/boards/:boardId/comments        → create comment
// GET    /api/boards/:boardId/comments        → list all comments for board
// POST   /api/comments/:commentId/replies     → reply to comment
// PATCH  /api/comments/:commentId             → edit comment content
// POST   /api/comments/:commentId/resolve     → mark resolved
// DELETE /api/comments/:commentId             → delete comment

interface CreateCommentRequest {
  content: string;
  elementId?: string;   // attach to element
  pinX?: number;        // or pin to canvas position
  pinY?: number;
}

interface CommentWithReplies {
  id: string;
  content: string;
  author: { id: string; displayName: string; avatarUrl: string | null };
  elementId: string | null;
  pinX: number | null;
  pinY: number | null;
  isResolved: boolean;
  replies: CommentWithReplies[];
  createdAt: string;
  updatedAt: string;
}
```

On the canvas, comments are rendered as small pin icons. Clicking a pin opens the comment thread in a side panel. Unresolved comments show a colored pin; resolved comments show a muted pin.

**Testing**:
- `Integration: POST comment with elementId → comment created, linked to element`
- `Integration: POST comment with pinX/pinY → comment created at canvas position`
- `Integration: GET comments → returns all comments with nested replies`
- `Integration: POST resolve → isResolved set to true`
- `Integration: DELETE comment with replies → comment and all replies deleted (cascade)`
- `E2E: click element → open comment panel → type and submit → comment pin appears`
- `E2E: click comment pin → thread panel opens with replies`

---

#### 6.2 — Export to PNG, SVG, and PDF

**What**: Implement server-side export of board content to PNG, SVG, and PDF formats.

**Design**:

```typescript
// API endpoints
// POST /api/boards/:boardId/export
interface ExportRequest {
  format: 'png' | 'svg' | 'pdf';
  pageId?: string;          // specific page; null = all pages
  scale?: number;           // export resolution multiplier (default: 2)
  backgroundColor?: string; // override board background
  selection?: string[];     // export only selected elements; null = all
}
// Returns: 202 Accepted with { jobId: string }

// GET /api/boards/:boardId/export/:jobId
// Returns: { status: 'pending' | 'completed' | 'failed', downloadUrl?: string }

// SVG export uses SVGExporter from packages/canvas
// PNG export renders canvas to OffscreenCanvas then encodes via sharp
// PDF export uses PDFKit with SVG embedded
```

Export runs as a BullMQ job to avoid blocking the API server. The client polls the job status endpoint until the export is ready.

**Testing**:
- `Integration: POST export with format=svg → 202, job created`
- `Integration: job completes → GET returns downloadUrl pointing to S3`
- `Integration: SVG export output is valid W3C SVG 2 (passes SVG validator)`
- `Integration: PNG export at scale=2 produces image with 2x dimensions`
- `Integration: export with selection → only specified elements included`
- `Unit: SVGExporter produces correct SVG for rectangle with fill and stroke`
- `Unit: SVGExporter produces correct SVG for connector with arrow cap`
- `Unit: SVGExporter produces correct SVG for text element with font properties`

---

## Phase 7: Template Library and Board Duplication

### Purpose
Build the template system that lets users create boards from pre-built templates and share their own boards as templates. This addresses the competitive gap: Miro has 6,000+ templates. Starting with a curated set of 50 and enabling community templates creates the foundation.

### Tasks

#### 7.1 — Template CRUD and Gallery

**What**: Implement template browsing, creation (from existing board), and instantiation (create board from template).

**Design**:

```typescript
// API endpoints
// GET    /api/templates                    → list public templates (with category filter)
// GET    /api/templates/:id               → get template details with preview
// POST   /api/templates/instantiate        → create board from template
// POST   /api/boards/:boardId/save-as-template → save board as template

interface TemplateListParams {
  category?: string;
  tags?: string[];
  search?: string;
  page?: number;
  limit?: number;
}

interface InstantiateTemplateRequest {
  templateId: string;
  workspaceId: string;
  boardName: string;
}

// Template categories (seed data)
const TEMPLATE_CATEGORIES = [
  'retrospective',
  'brainstorming',
  'customer-journey',
  'architecture',
  'product-brief',
  'meeting-notes',
  'project-planning',
  'user-story-mapping',
  'wireframing',
  'org-chart',
] as const;
```

Template instantiation deep-copies all pages and elements from the template board into a new board, generating new UUIDs for all entities.

**Testing**:
- `Integration: GET /api/templates → returns paginated list of public templates`
- `Integration: GET /api/templates?category=retrospective → filtered results`
- `Integration: POST instantiate → new board created with all template elements copied`
- `Integration: instantiated board has different UUIDs from template (no shared IDs)`
- `Integration: POST save-as-template → template created, board marked as template source`
- `Integration: template use_count increments on each instantiation`
- `E2E: open template gallery → browse categories → select template → board created`

---

#### 7.2 — Seed Templates

**What**: Create 50 seed templates across 10 categories with representative elements (shapes, sticky notes, connectors, text).

**Design**:

Seed templates are stored as JSON fixtures in `packages/server/src/db/seeds/templates/`. Each fixture contains:
```typescript
interface TemplateSeed {
  name: string;
  category: string;
  tags: string[];
  description: string;
  pages: Array<{
    name: string;
    elements: Array<Partial<BaseElement>>;
  }>;
}
```

Categories and target counts:
- Retrospective (6): Mad/Sad/Glad, Start/Stop/Continue, 4Ls, Sailboat, Starfish, Timeline
- Brainstorming (5): Brainwriting, Affinity Diagram, Mind Map, Crazy 8s, SCAMPER
- Customer Journey (5): Basic Journey Map, Service Blueprint, Empathy Map, Persona Canvas, Experience Map
- Architecture (5): System Context (C4), Container Diagram, Sequence Diagram, ERD Template, Microservices Map
- Product Brief (5): PRD Template, Feature Canvas, Lean Canvas, Business Model Canvas, Value Proposition Canvas
- Meeting Notes (5): Daily Standup, Sprint Planning, Sprint Review, All-Hands, 1-on-1
- Project Planning (5): Kanban Board, Gantt Timeline, RACI Matrix, Risk Register, OKR Tracker
- User Story Mapping (4): Story Map, Impact/Effort Matrix, MoSCoW Prioritization, Kano Model
- Wireframing (5): Mobile App, Dashboard, Landing Page, Form Layout, Navigation Flow
- Org Chart (5): Hierarchy, Matrix Org, Flat Org, Team Topology, RACI Roles

**Testing**:
- `Integration: seed script creates 50 templates across 10 categories`
- `Integration: each template has at least 5 elements`
- `Integration: template names are unique`
- `Integration: all template categories exist in TEMPLATE_CATEGORIES`
- `E2E: template gallery shows all 10 categories with template counts`

---

## Phase 8: AI Diagram Generation

### Purpose
Implement the AI-native features that differentiate Digital Whiteboard from incumbents: text-to-diagram generation, smart layout, and canvas understanding. After this phase, users can type a natural language prompt and get a fully laid-out diagram (flowchart, ERD, sequence diagram, architecture diagram) placed on their canvas.

### Tasks

#### 8.1 — LLM Provider Abstraction

**What**: Build a provider-agnostic interface for LLM calls supporting Anthropic (Claude) and OpenAI (GPT-4), with structured output parsing.

**Design**:

```typescript
export interface LLMProvider {
  name: string;
  generateStructuredOutput<T>(options: {
    systemPrompt: string;
    userPrompt: string;
    outputSchema: z.ZodSchema<T>;
    temperature?: number;
    maxTokens?: number;
  }): Promise<{ result: T; usage: { inputTokens: number; outputTokens: number } }>;
}

export class AnthropicProvider implements LLMProvider {
  name = 'anthropic';
  constructor(options: { apiKey: string; model?: string });
  // Uses Claude's tool_use for structured output
}

export class OpenAIProvider implements LLMProvider {
  name = 'openai';
  constructor(options: { apiKey: string; model?: string });
  // Uses GPT's json_schema response format
}

export class AIService {
  private providers: Map<string, LLMProvider>;
  private defaultProvider: string;

  constructor(config: { anthropicApiKey?: string; openaiApiKey?: string; defaultProvider?: string });

  getProvider(name?: string): LLMProvider;
  listProviders(): string[];
}

// Config env vars
// AI_ANTHROPIC_API_KEY
// AI_OPENAI_API_KEY
// AI_DEFAULT_PROVIDER=anthropic
// AI_DEFAULT_MODEL=claude-sonnet-4-20250514
```

**Testing**:
- `Unit: AIService.getProvider('anthropic') returns AnthropicProvider instance`
- `Unit: AIService.getProvider('openai') returns OpenAIProvider instance`
- `Unit: AIService.getProvider() returns default provider`
- `Unit: AIService.getProvider('invalid') throws ProviderNotFoundError`
- `Integration (mocked): AnthropicProvider.generateStructuredOutput returns parsed result matching schema`
- `Integration (mocked): output that doesn't match schema → retries once with error context`
- `Unit: usage tracking captures inputTokens and outputTokens`

---

#### 8.2 — Diagram Generation from Prompts

**What**: Implement prompt-to-diagram generation that converts natural language descriptions into positioned canvas elements.

**Design**:

```typescript
// API endpoint
// POST /api/boards/:boardId/ai/generate
interface AIGenerateRequest {
  prompt: string;
  diagramType: 'flowchart' | 'erd' | 'sequence' | 'architecture' | 'mindmap' | 'auto';
  provider?: string;
  model?: string;
  pageId: string;
  insertX?: number;  // where to place generated elements
  insertY?: number;
  contextElementIds?: string[];  // existing elements to consider
}

// LLM output schema (what the LLM returns)
const diagramOutputSchema = z.object({
  elements: z.array(z.object({
    tempId: z.string(),
    type: z.enum(['shape', 'connector', 'text', 'sticky_note']),
    label: z.string().optional(),
    properties: z.record(z.unknown()),
    style: z.record(z.unknown()),
  })),
  connections: z.array(z.object({
    fromTempId: z.string(),
    toTempId: z.string(),
    label: z.string().optional(),
    lineType: z.enum(['straight', 'curved', 'elbowed']).optional(),
  })),
});

// Layout engine applies auto-layout after LLM generates the logical structure
export class LayoutEngine {
  layoutFlowchart(elements: GeneratedElement[], connections: GeneratedConnection[]): PositionedElement[];
  layoutERD(elements: GeneratedElement[], connections: GeneratedConnection[]): PositionedElement[];
  layoutSequence(elements: GeneratedElement[], connections: GeneratedConnection[]): PositionedElement[];
  layoutTree(elements: GeneratedElement[], connections: GeneratedConnection[]): PositionedElement[];
  layoutForceDirected(elements: GeneratedElement[], connections: GeneratedConnection[]): PositionedElement[];
}
```

System prompt structure for diagram generation:
```
You are a diagram generator. Given a natural language description, produce a structured
diagram as JSON. Output elements (shapes, text labels) and connections between them.

Rules:
- Each element has a unique tempId
- Connections reference elements by tempId
- Choose appropriate shape types (rectangle for processes, diamond for decisions, etc.)
- Use meaningful labels
- For ERDs: use rectangle shapes with field lists as text content
- For flowcharts: use diamonds for decisions, rectangles for processes, rounded rectangles for start/end
```

The flow:
1. User submits prompt → API creates ai_requests row with status='pending'
2. BullMQ job picks up request
3. Job calls LLM with system prompt + user prompt + optional context
4. LLM returns structured JSON matching schema
5. LayoutEngine positions elements (avoids overlap, creates clear flow)
6. Elements inserted into Yjs document via BoardDocument
7. ai_requests row updated with status='completed', output element IDs, token count

**Testing**:
- `Integration (mocked LLM): prompt "Create a login flow" → returns elements and connections`
- `Integration (mocked LLM): diagramType='erd' prompt → LLM receives ERD-specific system prompt`
- `Unit: LayoutEngine.layoutFlowchart positions nodes top-to-bottom with no overlap`
- `Unit: LayoutEngine.layoutERD positions entities in grid with connections between them`
- `Unit: generated elements have unique UUIDs (not the LLM's tempIds)`
- `Unit: generated connections reference correct element UUIDs (tempId → UUID mapping)`
- `Integration: AI request stored in ai_requests table with token count and duration`
- `E2E: type prompt in AI dialog → loading indicator → diagram appears on canvas`
- `E2E: generated diagram elements are selectable and editable`

---

#### 8.3 — Smart Layout and Beautification

**What**: Implement AI-powered layout cleanup that aligns, distributes, and beautifies hand-placed elements.

**Design**:

```typescript
// API endpoint
// POST /api/boards/:boardId/ai/beautify
interface BeautifyRequest {
  elementIds: string[];   // elements to beautify (or all on page if empty)
  pageId: string;
  mode: 'align' | 'distribute' | 'full';
  // align: snap elements to nearest grid, fix alignment
  // distribute: even spacing between elements
  // full: AI-powered layout optimization
}

// For 'full' mode, the LLM receives the current element positions and types
// and suggests optimized positions that preserve logical groupings
```

The `align` and `distribute` modes use geometric algorithms (no LLM call). The `full` mode sends element metadata to the LLM and receives position adjustments.

**Testing**:
- `Unit: align mode snaps all elements to nearest grid position`
- `Unit: distribute mode equalizes spacing between horizontally/vertically arranged elements`
- `Integration (mocked LLM): full mode → elements repositioned without overlap`
- `Integration: beautify preserves connector relationships (connections still valid after repositioning)`
- `E2E: select scattered elements → click beautify → elements rearranged into clean layout`

---

## Phase 9: Integrations

### Purpose
Connect Digital Whiteboard to external tools (Jira, Slack, Microsoft Teams) and expose a REST API + webhooks for custom automation. This addresses the integration surface that enterprise buyers expect.

### Tasks

#### 9.1 — REST API and OpenAPI Specification

**What**: Ensure all API endpoints are documented with OpenAPI 3.1 via @hono/zod-openapi and serve a Swagger UI.

**Design**:

All existing routes are refactored to use `createRoute` from `@hono/zod-openapi`:

```typescript
import { createRoute, z } from '@hono/zod-openapi';

const createBoardRoute = createRoute({
  method: 'post',
  path: '/api/boards',
  tags: ['Boards'],
  summary: 'Create a new board',
  request: {
    body: {
      content: {
        'application/json': {
          schema: z.object({
            workspaceId: z.string().uuid(),
            name: z.string().min(1).max(255),
            description: z.string().optional(),
            templateId: z.string().uuid().optional(),
          }),
        },
      },
    },
  },
  responses: {
    201: {
      description: 'Board created',
      content: { 'application/json': { schema: boardResponseSchema } },
    },
    400: { description: 'Validation error' },
    401: { description: 'Unauthorized' },
  },
});
```

OpenAPI JSON served at `/api/docs/openapi.json`. Swagger UI served at `/api/docs`.

**Testing**:
- `Integration: GET /api/docs/openapi.json → returns valid OpenAPI 3.1 document`
- `Integration: OpenAPI spec includes all CRUD endpoints for boards, workspaces, organizations`
- `Integration: request schemas match Zod validation (schema and runtime agree)`
- `E2E: /api/docs renders Swagger UI that can execute requests`

---

#### 9.2 — Webhooks

**What**: Implement outgoing webhooks that notify external systems when board events occur.

**Design**:

```typescript
// API endpoints
// POST   /api/organizations/:orgId/webhooks    → register webhook
// GET    /api/organizations/:orgId/webhooks    → list webhooks
// PATCH  /api/webhooks/:id                     → update webhook
// DELETE /api/webhooks/:id                     → delete webhook

interface CreateWebhookRequest {
  url: string;
  events: WebhookEventType[];
  secret?: string;  // auto-generated if not provided
}

type WebhookEventType =
  | 'board.created'
  | 'board.updated'
  | 'board.deleted'
  | 'element.created'
  | 'element.updated'
  | 'element.deleted'
  | 'comment.created'
  | 'comment.resolved'
  | 'member.joined'
  | 'member.left';

interface WebhookPayload {
  event: WebhookEventType;
  timestamp: string;
  boardId: string;
  data: Record<string, unknown>;
}
// Payload is signed with HMAC-SHA256 using the webhook secret
// Signature sent in X-Webhook-Signature header
```

Webhook delivery runs as a BullMQ job with exponential backoff retry (3 retries: 1s, 5s, 30s).

**Testing**:
- `Integration: POST webhook → webhook created with auto-generated secret`
- `Integration: board.created event → webhook delivered to registered URL with valid HMAC signature`
- `Integration (mocked endpoint): endpoint returns 500 → delivery retried 3 times`
- `Integration: webhook with events=['board.created'] does not fire on element.updated`
- `Unit: HMAC signature verification succeeds with correct secret`
- `Unit: HMAC signature verification fails with wrong secret`

---

#### 9.3 — Jira and Slack Integration

**What**: Implement OAuth-based Jira and Slack integrations for linking boards to Jira projects/issues and posting board updates to Slack channels.

**Design**:

Jira integration:
```typescript
// POST /api/integrations/jira/connect → initiate OAuth flow
// GET  /api/integrations/jira/callback → OAuth callback
// POST /api/boards/:boardId/jira/link → link board to Jira project
// POST /api/boards/:boardId/jira/create-issue → create Jira issue from board element

interface JiraLinkRequest {
  projectKey: string;
  boardId: string;
}

interface JiraCreateIssueRequest {
  projectKey: string;
  issueType: 'Story' | 'Task' | 'Bug';
  summary: string;
  description?: string;
  elementIds?: string[];  // elements to include as context
}
```

Slack integration:
```typescript
// POST /api/integrations/slack/connect → initiate OAuth flow
// GET  /api/integrations/slack/callback → OAuth callback
// POST /api/boards/:boardId/slack/share → post board snapshot to Slack channel

interface SlackShareRequest {
  channelId: string;
  message?: string;
  includePreview: boolean;  // attach board thumbnail
}
```

**Testing**:
- `Integration (mocked OAuth): Jira connect → redirect to Atlassian OAuth`
- `Integration (mocked OAuth): Jira callback → tokens stored in integrations table`
- `Integration (mocked Jira API): create issue → returns issue key (e.g., PROJ-123)`
- `Integration (mocked Slack API): share board → message posted with thumbnail attachment`
- `E2E: connect Jira → link board → create issue from sticky note → issue appears in Jira`

---

## Phase 10: Advanced AI Features

### Purpose
Implement the differentiating AI capabilities: live semantic canvas understanding, meeting-to-canvas synthesis, and whiteboard-to-document export. These are the features that position Digital Whiteboard ahead of Miro and FigJam on AI capability.

### Tasks

#### 10.1 — Live Semantic Canvas Understanding

**What**: Build a background AI analysis system that periodically reads canvas content and surfaces connections, contradictions, and suggestions.

**Design**:

```typescript
// The semantic analyzer runs when:
// 1. User explicitly triggers it (button click)
// 2. After a period of inactivity (30 seconds since last edit)
// 3. When the board reaches a complexity threshold (>20 elements)

interface CanvasAnalysis {
  connections: Array<{
    elementIdA: string;
    elementIdB: string;
    relationship: string;
    confidence: number;  // 0.0-1.0
  }>;
  contradictions: Array<{
    elementIds: string[];
    description: string;
    suggestion: string;
  }>;
  missingComponents: Array<{
    description: string;
    suggestedType: ElementType;
    relatedElementIds: string[];
  }>;
  summary: string;
}

// API endpoint
// POST /api/boards/:boardId/ai/analyze
interface AnalyzeRequest {
  pageId: string;
  analysisType: 'connections' | 'contradictions' | 'missing' | 'full';
}
// Returns: 202 Accepted with { jobId }
// Poll GET /api/boards/:boardId/ai/analyze/:jobId for results
```

The LLM receives a serialized description of all elements on the page (type, text content, position, connections) and returns structured analysis. Results are displayed as non-intrusive suggestion cards in a collapsible side panel.

**Testing**:
- `Integration (mocked LLM): board with "Start" → "Process" → "End" flow → analysis identifies it as a process flow`
- `Integration (mocked LLM): board with contradictory labels → contradictions detected`
- `Integration (mocked LLM): board with flowchart missing error handling → missing components suggested`
- `E2E: click analyze → loading → suggestion cards appear in side panel`
- `E2E: click suggestion → highlighted elements scrolled into view`

---

#### 10.2 — Meeting-to-Canvas Synthesis

**What**: Accept a meeting transcript (text or VTT) and automatically populate a whiteboard with decisions, action items, topics, and concept maps extracted from it.

**Design**:

```typescript
// API endpoint
// POST /api/boards/:boardId/ai/synthesize-meeting
interface MeetingSynthesizeRequest {
  transcript: string;            // plain text or VTT format
  pageId: string;
  outputFormat: 'action-items' | 'concept-map' | 'decisions' | 'full';
}

// LLM output schema
const meetingSynthesisSchema = z.object({
  decisions: z.array(z.object({
    text: z.string(),
    participants: z.array(z.string()),
    timestamp: z.string().optional(),
  })),
  actionItems: z.array(z.object({
    text: z.string(),
    assignee: z.string().optional(),
    dueDate: z.string().optional(),
    priority: z.enum(['high', 'medium', 'low']).optional(),
  })),
  topics: z.array(z.object({
    name: z.string(),
    subtopics: z.array(z.string()),
    relatedDecisions: z.array(z.number()),
  })),
  keyQuotes: z.array(z.object({
    text: z.string(),
    speaker: z.string(),
  })),
});
```

The synthesis creates:
- A frame labeled "Decisions" with sticky notes for each decision
- A frame labeled "Action Items" with sticky notes (color-coded by priority)
- A concept map connecting topics to subtopics with connectors
- Text elements for key quotes

**Testing**:
- `Integration (mocked LLM): 500-word transcript → structured extraction with decisions and action items`
- `Unit: synthesis output maps to canvas elements — decisions become sticky notes in a frame`
- `Unit: action items color-coded — high=red, medium=yellow, low=green sticky notes`
- `Integration: synthesized elements inserted into Yjs document on specified page`
- `E2E: paste transcript → click synthesize → board populated with organized content`

---

#### 10.3 — Whiteboard-to-Document Export

**What**: Convert a whiteboard's content into a structured written document (PRD, design doc, executive summary) using AI.

**Design**:

```typescript
// API endpoint
// POST /api/boards/:boardId/ai/export-document
interface DocumentExportRequest {
  pageId: string;
  documentType: 'prd' | 'design-doc' | 'executive-summary' | 'meeting-notes';
  title?: string;
  additionalContext?: string;
}

// Returns: { jobId: string }
// Poll: GET /api/boards/:boardId/ai/export-document/:jobId
// Result: { markdown: string, downloadUrl: string }
```

The LLM receives all canvas content (text from shapes, sticky notes, text elements; connection structure; frame groupings) and produces a structured Markdown document. The document is stored in S3 and available for download.

**Testing**:
- `Integration (mocked LLM): board with architecture diagram → design doc with sections matching diagram structure`
- `Integration (mocked LLM): board with sticky notes in frames → PRD with sections per frame`
- `Unit: canvas serializer extracts all text content and preserves grouping hierarchy`
- `E2E: click export document → select PRD → loading → download Markdown file`

---

## Phase 11: Enterprise Features

### Purpose
Add enterprise-grade features: advanced RBAC with granular permissions, audit logging, SSO via SAML 2.0, and self-hosted deployment support. These are required for enterprise procurement.

### Tasks

#### 11.1 — Advanced RBAC

**What**: Implement fine-grained role-based access control with custom roles, board-level permissions, and workspace-level visibility controls.

**Design**:

```typescript
// Custom roles (enterprise plan only)
interface CustomRole {
  id: string;
  organizationId: string;
  name: string;
  permissions: Permission[];
}

type Permission =
  | 'board.create' | 'board.delete' | 'board.share'
  | 'workspace.create' | 'workspace.delete'
  | 'member.invite' | 'member.remove' | 'member.manage-roles'
  | 'integration.manage' | 'webhook.manage'
  | 'ai.generate' | 'ai.analyze'
  | 'template.create' | 'template.publish'
  | 'audit.view' | 'settings.manage';

// API endpoints
// POST   /api/organizations/:orgId/roles    → create custom role
// GET    /api/organizations/:orgId/roles    → list custom roles
// PATCH  /api/roles/:id                     → update role permissions
// DELETE /api/roles/:id                     → delete custom role
// PATCH  /api/organizations/:orgId/members/:userId → assign custom role
```

**Testing**:
- `Integration: create custom role with ['board.create', 'board.share'] → role stored`
- `Integration: user with custom role can create boards but cannot delete them`
- `Integration: user with custom role cannot manage members`
- `Integration: revoking a permission immediately affects access checks`
- `Unit: PermissionService.canPerform checks custom role permissions`

---

#### 11.2 — Audit Logging

**What**: Implement comprehensive audit logging for all significant actions, with filtering and export capabilities.

**Design**:

```typescript
// Audit events are logged automatically via middleware/service layer
export class AuditService {
  log(event: {
    organizationId: string;
    actorId: string | null;
    action: string;
    resourceType: string;
    resourceId: string;
    details?: Record<string, unknown>;
    ipAddress?: string;
  }): Promise<void>;
}

// API endpoint (admin/owner only)
// GET /api/organizations/:orgId/audit-log
interface AuditLogQuery {
  actorId?: string;
  action?: string;
  resourceType?: string;
  resourceId?: string;
  startDate?: string;
  endDate?: string;
  page?: number;
  limit?: number;
}

// Logged actions include:
// board.created, board.deleted, board.shared, board.permission_changed
// member.invited, member.removed, member.role_changed
// integration.connected, integration.disconnected
// auth.login, auth.logout, auth.password_changed
// settings.changed
```

Audit log entries are stored in the `audit_log` table (ISO/IEC 27001 aligned) and retained for the organization's data retention period (default: 1 year, configurable for enterprise).

**Testing**:
- `Integration: creating a board → audit_log entry with action='board.created'`
- `Integration: sharing a board → audit_log entry with share details in JSONB`
- `Integration: GET audit-log with date filter → returns entries in range`
- `Integration: GET audit-log as non-admin → 403`
- `Integration: audit entries include IP address and user agent`

---

#### 11.3 — SAML 2.0 SSO

**What**: Implement SAML 2.0 single sign-on for enterprise identity provider integration (Okta, Azure AD, OneLogin).

**Design**:

```typescript
// API endpoints
// POST   /api/organizations/:orgId/sso       → configure SSO
// GET    /api/organizations/:orgId/sso       → get SSO config
// DELETE /api/organizations/:orgId/sso       → disable SSO

interface SSOConfig {
  provider: 'okta' | 'azure-ad' | 'onelogin' | 'custom';
  entityId: string;
  ssoUrl: string;
  certificate: string;  // X.509 cert for signature verification
  enforced: boolean;     // if true, SSO is the only login method
}

// SAML endpoints
// GET  /api/auth/saml/:orgSlug/metadata     → SP metadata XML
// POST /api/auth/saml/:orgSlug/acs          → assertion consumer service
// GET  /api/auth/saml/:orgSlug/login        → initiate SSO login
```

Use `@node-saml/node-saml` library for SAML assertion parsing and validation. When SSO is enforced, email/password login is disabled for that organization.

**Testing**:
- `Integration: configure SSO → SSO config stored`
- `Integration: GET metadata → returns valid SAML SP metadata XML`
- `Integration (mocked IdP): SAML assertion with valid signature → user logged in`
- `Integration (mocked IdP): SAML assertion with invalid signature → 401`
- `Integration: SSO enforced → POST /api/auth/login for org members → 403 "Use SSO"`
- `Integration: JIT provisioning — first SAML login creates user and org membership`

---

#### 11.4 — Self-Hosted Deployment

**What**: Package the application for self-hosted deployment with Docker Compose and Helm chart for Kubernetes.

**Design**:

Multi-stage `Dockerfile`:
```dockerfile
FROM node:22-alpine AS builder
WORKDIR /app
COPY . .
RUN corepack enable && pnpm install --frozen-lockfile && pnpm -r build

FROM node:22-alpine AS runner
WORKDIR /app
COPY --from=builder /app/packages/server/dist ./server
COPY --from=builder /app/apps/web/dist ./web
COPY --from=builder /app/node_modules ./node_modules
EXPOSE 3000
CMD ["node", "server/index.js"]
```

`docker-compose.production.yml` includes:
- Application container
- PostgreSQL with persistent volume
- Redis with persistent volume
- MinIO for asset storage
- Nginx reverse proxy with TLS termination

Helm chart values:
```yaml
# values.yaml
replicaCount: 2
image:
  repository: ghcr.io/digital-whiteboard/whiteboard
  tag: latest
postgresql:
  enabled: true
  auth:
    database: whiteboard
redis:
  enabled: true
minio:
  enabled: true
ingress:
  enabled: true
  tls: true
```

**Testing**:
- `Integration: docker build succeeds`
- `Integration: docker-compose up (production) → all services start and health checks pass`
- `Integration: application serves web UI at / and API at /api`
- `Integration: environment variables correctly configure DB, Redis, S3 connections`
- `E2E: self-hosted instance → register → create board → draw shapes → persist across restart`

---

## Phase 12: Mobile Support and Performance

### Purpose
Add iPad and mobile browser support, and optimize rendering performance for large boards (5,000+ elements). This addresses the mobile support table-stakes requirement and ensures the product scales.

### Tasks

#### 12.1 — Touch Interaction Support

**What**: Add touch event handling for tap-to-select, touch-drag, pinch-to-zoom, and two-finger pan on iPad and mobile browsers.

**Design**:

```typescript
export class TouchInteractionManager {
  constructor(canvas: HTMLCanvasElement, panZoom: PanZoomManager);

  // Gesture recognition
  onTouchStart(event: TouchEvent): void;
  onTouchMove(event: TouchEvent): void;
  onTouchEnd(event: TouchEvent): void;

  // Detected gestures:
  // - Single tap → select element (or deselect if tapping empty space)
  // - Long press → context menu
  // - Single touch drag → move selected element
  // - Two finger drag → pan viewport
  // - Pinch → zoom viewport
  // - Double tap → edit text (for text-bearing elements)
}
```

Mobile layout adjustments:
- Toolbar collapses into a bottom sheet
- Property panel becomes a bottom drawer
- Touch targets enlarged to minimum 44x44px (WCAG 2.2 2.5.5)

**Testing**:
- `E2E (iPad): single tap on element → element selected`
- `E2E (iPad): drag selected element → element moves`
- `E2E (iPad): pinch → canvas zooms in/out`
- `E2E (iPad): two-finger drag → canvas pans`
- `E2E (iPad): long press → context menu appears`
- `Unit: TouchInteractionManager distinguishes tap from drag (movement threshold > 5px)`
- `Unit: pinch gesture correctly computes zoom delta from touch distance change`

---

#### 12.2 — Rendering Performance Optimization

**What**: Optimize the canvas renderer for boards with 5,000+ elements using virtualization, layer caching, and incremental rendering.

**Design**:

Performance strategies:
1. **Viewport culling**: Only render elements visible in the current viewport (already in Phase 2)
2. **Level-of-detail (LOD)**: At low zoom levels, simplify rendering (skip text, reduce detail)
3. **Layer caching**: Cache static elements (not currently being edited) on an OffscreenCanvas; only redraw the active layer
4. **Dirty rectangle tracking**: Only re-render the region that changed, not the entire canvas
5. **Web Worker rendering**: Move heavy rendering computations to a Web Worker

```typescript
export class LayerCache {
  private staticLayer: OffscreenCanvas;
  private activeLayer: OffscreenCanvas;
  private dirtyRegion: BoundingBox | null;

  invalidateRegion(region: BoundingBox): void;
  invalidateElement(elementId: string): void;
  renderStatic(elements: BaseElement[]): void;
  composite(targetCtx: CanvasRenderingContext2D, viewport: Viewport): void;
}

export class LODManager {
  getDetailLevel(zoom: number): 'full' | 'simplified' | 'minimal';
  shouldRenderText(zoom: number): boolean;         // false below zoom 0.3
  shouldRenderShadows(zoom: number): boolean;       // false below zoom 0.5
  shouldRenderStrokeDetails(zoom: number): boolean; // false below zoom 0.2
}
```

**Testing**:
- `Perf: render 5,000 elements at 60fps (frame time < 16ms)`
- `Perf: render 10,000 elements at 30fps (frame time < 33ms)`
- `Unit: LODManager.shouldRenderText(0.2) → false`
- `Unit: LODManager.shouldRenderText(0.5) → true`
- `Unit: LayerCache.invalidateElement only marks affected region as dirty`
- `Unit: LayerCache.composite only redraws dirty region`
- `Perf: moving a single element in a 5,000-element board → frame time < 16ms`

---

## Phase Summary & Dependencies

```
Phase 1: Project Scaffolding & Core Types   ─── required by everything
    │
Phase 2: Canvas Rendering Engine            ─── requires Phase 1
    │
Phase 3: CRDT Sync & WebSocket Server       ─── requires Phase 1 (types), independent of Phase 2
    │
Phase 4: API Server & Authentication        ─── requires Phase 1 (types, DB schema)
    │
    ├─── Phase 2 + Phase 3 + Phase 4 all feed into Phase 5
    │
Phase 5: React Frontend — Board Editor      ─── requires Phases 2, 3, 4
    │
    ├── Phase 6: Comments & Export           ─── requires Phase 5
    │       can parallel with Phase 7
    ├── Phase 7: Template Library            ─── requires Phase 4 (API), Phase 5 (UI)
    │       can parallel with Phase 6
    │
Phase 8: AI Diagram Generation              ─── requires Phase 5 (canvas + CRDT integration)
    │
Phase 9: Integrations (Jira, Slack, API)    ─── requires Phase 4 (auth, API framework)
    │       can parallel with Phase 8
    │
Phase 10: Advanced AI Features              ─── requires Phase 8
    │
Phase 11: Enterprise Features               ─── requires Phase 4 (auth), Phase 9 (API)
    │       can parallel with Phase 10
    │
Phase 12: Mobile & Performance              ─── requires Phase 5 (frontend)
            can parallel with Phases 10, 11
```

Parallelism opportunities:
- Phases 2, 3, and 4 can be developed concurrently after Phase 1
- Phases 6 and 7 can be developed concurrently after Phase 5
- Phases 8 and 9 can be developed concurrently after Phase 5
- Phases 10, 11, and 12 can be developed concurrently after their dependencies

---

## Definition of Done (per phase)

1. All tasks in the phase are implemented per their design specification.
2. All listed unit tests pass.
3. All listed integration tests pass.
4. All listed E2E tests pass (where applicable).
5. Biome lint and format checks pass with no errors.
6. TypeScript strict-mode compilation succeeds with no errors.
7. Docker build succeeds (Phase 1+).
8. All new API endpoints appear in the generated OpenAPI spec (Phase 9+).
9. Database migrations created and tested (if schema changes).
10. No regressions in previously-passing tests.
11. Performance benchmarks met (where specified).
12. WCAG 2.2 Level AA compliance for new UI components (keyboard navigation, color contrast, focus indicators).
