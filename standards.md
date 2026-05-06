# Standards & API Reference

> Project: Digital Whiteboard · Generated: 2026-05-03

## Industry Standards & Specifications

### ISO Standards

- **ISO/IEC 27001:2022** — Information security management; governs access controls and data handling for collaborative whiteboard platforms containing confidential design, strategy, and planning content; Annex A A.8.3 (Information access restriction) and A.5.14 (Information transfer) are applicable. URL: https://www.iso.org/standard/82875.html

- **W3C WCAG 2.2 — Web Content Accessibility Guidelines** — Governs accessibility of digital whiteboard web interfaces; requires sufficient keyboard navigation, colour contrast, focus indicators, and screen-reader-compatible controls; relevant for whiteboard platforms targeting enterprise and education markets with accessibility mandates. URL: https://www.w3.org/TR/WCAG22/

### W3C & IETF Standards

- **W3C SVG 2 — Scalable Vector Graphics** — W3C standard for two-dimensional vector graphics; the underlying rendering format for whiteboard canvas elements (shapes, connectors, arrows); SVG is used for export, import, and rendering of whiteboard content across all major platforms. URL: https://www.w3.org/TR/SVG2/

- **RFC 6455 — WebSocket Protocol** — IETF standard for full-duplex real-time communication; the primary transport protocol for real-time whiteboard collaboration (cursor positions, shape updates, drawing strokes) between clients and servers. URL: https://datatracker.ietf.org/doc/html/rfc6455

- **RFC 8825 — WebRTC Overview** — W3C/IETF standard suite for browser-based peer-to-peer real-time communication; used for peer-to-peer whiteboard state synchronisation in small-group scenarios; hybrid WebRTC-WebSocket architectures are used for scalable collaborative whiteboards (WebSocket for groups >15-30 users where WebRTC mesh topology becomes inefficient). URL: https://datatracker.ietf.org/doc/html/rfc8825

- **RFC 6749 — OAuth 2.0** — Authorization framework used by Miro, Mural, and FigJam for third-party app authorisation and SSO integration. URL: https://datatracker.ietf.org/doc/html/rfc6749

- **RFC 7519 — JSON Web Token (JWT)** — Used in whiteboard platform API authentication flows and embed token generation for embedding whiteboards in third-party applications. URL: https://datatracker.ietf.org/doc/html/rfc7519

### Data Model & API Specifications

- **OpenAPI 3.1** — Used by Miro to describe its REST API; enables SDK code generation and Postman collection creation for whiteboard automation workflows. URL: https://spec.openapis.org/oas/latest.html

- **CRDT — Conflict-Free Replicated Data Types** — Algorithm class (not a single RFC standard) for enabling convergent real-time collaboration without a central coordination server; Yjs (the leading CRDT library for JavaScript) is used by many collaborative whiteboard implementations; CRDTs eliminate operational transform coordination overhead and allow offline-first collaborative editing. URL: https://github.com/yjs/yjs

- **Yjs CRDT** — The most widely-used CRDT library for real-time collaboration (whiteboard and text editing); implements a sophisticated sequence CRDT with support for text, arrays, maps, and XML; network-agnostic (works with WebSockets, WebRTC, or any transport); used as the sync engine in many open-source collaborative whiteboard implementations. URL: https://docs.yjs.dev/

- **OT — Operational Transformation** — Algorithm for real-time collaborative editing; used by older collaborative systems (Google Docs' original architecture); increasingly replaced by CRDT approaches in new whiteboard implementations due to simpler reasoning and better performance.

- **Excalidraw File Format (.excalidraw)** — Open JSON-based file format for Excalidraw drawings; specifies elements array (shapes, text, arrows), appState, and files (embedded images); becoming a de facto standard for hand-drawn-style diagram interchange. URL: https://github.com/excalidraw/excalidraw/blob/master/src/types.ts

- **PNG / SVG Export Standards** — W3C SVG and ISO/IEC 15948 (PNG) are the universal export formats for whiteboard content; all major platforms support SVG for vector export and PNG for raster; PDF/A is used for archival exports.

- **WebRTC Data Channels (RFC 8831)** — SCTP-based data channel mechanism used for non-media real-time data exchange in collaborative whiteboards; enables low-latency peer-to-peer sync of canvas state between participants. URL: https://datatracker.ietf.org/doc/html/rfc8831

### Security & Authentication Standards

- **GDPR Article 32 — Security of Processing** — Collaborative whiteboard platforms containing strategy documents, design assets, and business plans must implement appropriate access controls, encryption in transit and at rest, and data retention/deletion capabilities. URL: https://gdpr-info.eu/art-32-gdpr/

- **SOC 2 Type II** — Required enterprise compliance certification for SaaS whiteboard platforms; Miro, Mural, and Lucid hold SOC 2 Type II reports for enterprise procurement. URL: https://www.aicpa-cima.com/topic/audit-assurance/audit-and-assurance-greater-than-soc-2

- **SAML 2.0 / OIDC** — Required for enterprise SSO integration in whiteboard platforms; governs how board access is tied to enterprise identity lifecycle for provisioning and deprovisioning. URL: https://docs.oasis-open.org/security/saml/v2.0/

- **OWASP API Security Top 10 (2023)** — Governs REST API and embed token security for whiteboard platforms; API1 (Broken Object Level Authorization) is critical for ensuring users can only access boards they are authorised to view. URL: https://owasp.org/API-Security/

- **Content Security Policy (CSP)** — W3C standard for controlling resources the browser is allowed to load; critical for whiteboard embed security to prevent XSS attacks in iframed whiteboard embeds. URL: https://www.w3.org/TR/CSP3/

### MCP Server Specifications

Digital whiteboards are emerging as AI-accessible knowledge surfaces:

- **Miro MCP Integration** — Miro's Developer Platform supports AI integrations through their Web SDK and REST API; community MCP servers for Miro enable AI agents to create and manipulate whiteboard content (sticky notes, shapes, diagrams) programmatically.

- **Emerging AI Whiteboard Pattern** — Whiteboard platforms are integrating AI for text-to-diagram generation, automatic layout, and content summarisation; platforms like Excalidraw+ (text→diagram feature) and FigJam AI (template generation, Jambot brainstorming) represent the leading edge; MCP integration for programmatic whiteboard manipulation by AI agents is emerging but not yet standardised.

---

## Similar Products — Developer Documentation & APIs

### Miro

- **Description:** Leading commercial digital whiteboard and visual collaboration platform; REST API and Web SDK for building apps and integrations on Miro boards; 200+ marketplace apps; strong enterprise security and compliance.
- **API Documentation:** https://developers.miro.com/reference/overview
- **REST API Reference:** https://developers.miro.com/docs/rest-api-reference-guide
- **Web SDK Reference:** https://developers.miro.com/docs/miro-web-sdk-vs-rest-apis
- **SDKs/Libraries:** @mirohq/miro-api (Node.js/TypeScript); Python SDK; Web SDK (JavaScript, embedded apps)
- **Developer Guide:** https://developers.miro.com/
- **Standards:** REST/JSON (OpenAPI), OAuth 2.0 (authorization code flow required), Webhooks, WebSocket (real-time board events)
- **Authentication:** OAuth 2.0 (authorization code flow); access tokens per user; board-level API scopes

### FigJam (Figma)

- **Description:** Figma's built-in digital whiteboard product; tightly integrated with Figma designs; AI features (template generation, Jambot brainstorming assistant); accessible via Figma's Plugin API and REST API.
- **API Documentation:** https://www.figma.com/developers/api#figjam
- **Plugin API Reference:** https://www.figma.com/plugin-docs/
- **SDKs/Libraries:** Figma Plugin API (TypeScript); @figma/rest-api-spec (OpenAPI); figma-js community client
- **Developer Guide:** https://www.figma.com/developers/
- **Standards:** REST/JSON, OpenAPI, OAuth 2.0, WebSocket (Plugin API real-time events)
- **Authentication:** OAuth 2.0 for REST API; Plugin message passing for in-canvas plugins

### Mural

- **Description:** Enterprise-focused visual collaboration platform with strong facilitation features; REST API for template and mural management; enterprise security and compliance; used extensively in design thinking and workshop contexts.
- **API Documentation:** https://developers.mural.co/ (requires account)
- **SDKs/Libraries:** REST API (JSON); Webhooks; OAuth 2.0 client libraries
- **Developer Guide:** https://developers.mural.co/
- **Standards:** REST/JSON, OpenAPI, OAuth 2.0, SAML 2.0 (enterprise SSO)
- **Authentication:** OAuth 2.0; personal access tokens; SAML 2.0 for enterprise

### Lucidspark / Lucidchart (Lucid)

- **Description:** Lucid's whiteboard (Lucidspark) and diagramming (Lucidchart) products with REST APIs; strong in flowchart, org chart, and technical diagram use cases; Lucid platform API for automation and integration.
- **API Documentation:** https://developer.lucid.co/
- **SDKs/Libraries:** REST API; Lucid Extension API (JavaScript, for custom shapes/integrations); Webhooks
- **Developer Guide:** https://developer.lucid.co/
- **Standards:** REST/JSON, OpenAPI, OAuth 2.0, Webhooks
- **Authentication:** OAuth 2.0; API keys for server-to-server

### Excalidraw (Open Source)

- **Description:** Open-source (MIT licence) virtual whiteboard for hand-drawn-style diagrams; browser-only, no server required for local use; Excalidraw npm package for embedding; JSON-based `.excalidraw` format; Excalidraw+ adds collaboration and generative AI (text→diagram, wireframe→code).
- **API Documentation:** https://docs.excalidraw.com/docs/introduction/development
- **npm Package:** `excalidraw` (https://www.npmjs.com/package/excalidraw)
- **SDKs/Libraries:** `@excalidraw/excalidraw` (React component); excalidraw-to-svg (Node.js export); collab server (self-hostable WebSocket server)
- **Developer Guide:** https://docs.excalidraw.com/
- **Standards:** JSON (.excalidraw format), SVG export, PNG export, WebSocket (collab), MIT licence
- **Authentication:** No auth for local use; Excalidraw+ uses Google/GitHub OAuth 2.0

### tldraw SDK

- **Description:** Infinite canvas SDK for React; open-source core with a proprietary production licence (tldraw SDK licence, dual licensing model); powerful runtime API for programmatic canvas control; used for embedding infinite-canvas editors in applications; tldraw SDK 4.0 with new starter kits (2025/2026).
- **API Documentation:** https://tldraw.dev/
- **SDKs/Libraries:** `tldraw` (npm); React hooks and components; server-side sync primitives
- **Developer Guide:** https://tldraw.dev/
- **Standards:** JSON (tldraw schema), SVG export, React (TypeScript); proprietary production licence (free trial 100 days; commercial licence required for production)
- **Authentication:** Licence key required for production; user auth left to application

### Liveblocks (Collaboration Infrastructure)

- **Description:** Real-time collaboration infrastructure-as-a-service (conflict-free presence, multiplayer cursors, collaborative text and canvas); provides the synchronisation layer that whiteboard applications build on top of; REST API and SDKs.
- **API Documentation:** https://liveblocks.io/docs/api-reference/rest-api-endpoints
- **SDKs/Libraries:** @liveblocks/client (JavaScript/TypeScript); @liveblocks/react; @liveblocks/yjs (Yjs provider); @liveblocks/node; Python REST client
- **Developer Guide:** https://liveblocks.io/docs/
- **Standards:** REST/JSON, WebSocket (real-time sync), Yjs CRDT (via provider), OpenAPI
- **Authentication:** API key (per project); JWT tokens for per-user room access

### Yjs (Open Source CRDT Library)

- **Description:** Open-source (MIT licence) CRDT implementation for JavaScript; the most popular collaboration engine for building custom whiteboard and collaborative editing applications; network-agnostic (works with y-websocket, y-webrtc, or any transport).
- **API Documentation:** https://docs.yjs.dev/
- **SDKs/Libraries:** yjs (core); y-websocket (WebSocket provider); y-webrtc (WebRTC provider); y-indexeddb (local persistence); TipTap, BlockNote, ProseMirror, CodeMirror bindings
- **Developer Guide:** https://docs.yjs.dev/
- **Standards:** Sequence CRDT algorithm; MIT licence; WebSocket/WebRTC transport
- **Authentication:** None (infrastructure layer; auth handled by application)

---

## Notes

- **CRDT over OT for new implementations**: Yjs-based CRDT is now the preferred synchronisation algorithm for new collaborative whiteboard projects; it avoids the coordination server complexity of operational transformation and supports offline-first editing.

- **Hybrid WebRTC-WebSocket architecture**: Research (2025) confirms that WebRTC mesh topology becomes inefficient above 15-30 concurrent users; modern collaborative whiteboards use WebSocket SFU-style servers (e.g., y-websocket, Liveblocks) for large groups while keeping peer-to-peer WebRTC for small group low-latency scenarios.

- **SVG as the universal canvas format**: W3C SVG 2 is the standard vector format for whiteboard content interchange; all major platforms (Miro, FigJam, Lucid, Excalidraw) support SVG import/export; new platforms should treat SVG as the canonical interoperability format.

- **Excalidraw MIT licence**: Excalidraw's MIT licence and open `.excalidraw` JSON format make it the most permissive starting point for building a custom whiteboard product; the npm package can be embedded in any application.

- **tldraw licensing evolution**: tldraw SDK 4.0 (2025/2026) introduced new starter kits and a commercial production licence model; suitable for non-commercial/hobby projects with a free tier but requires a commercial licence for production SaaS deployments.

- **AI whiteboard integration (2025-2026)**: Text-to-diagram (Excalidraw+, FigJam AI), AI summarisation of sticky notes (Miro AI), and Jambot brainstorming are the leading AI whiteboard features; MCP integration for programmatic whiteboard manipulation by AI agents is emerging.

- **Open-source landscape**: Excalidraw (MIT), tldraw (dual licence), and drafft-ink (AGPL-3.0, Rust + WebGPU, self-hostable) represent the main open-source whiteboard options; Liveblocks (paid SaaS) and Yjs (MIT, self-hosted) are the leading collaboration infrastructure layers.
