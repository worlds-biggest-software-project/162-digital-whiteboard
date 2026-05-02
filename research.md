# Digital Whiteboard

> Candidate #162 · Researched: 2026-05-02

## Existing Products and Software Packages

| Tool | Description | Type | Pricing | Strengths / Weaknesses |
|------|-------------|------|---------|------------------------|
| Miro | Market-leading collaborative canvas with templates, diagramming, and Miro AI (text-to-diagram, summarization) | SaaS | Free (3 boards); Starter $8/user/mo; Business $16 | Largest template library; powerful AI; can feel cluttered; expensive at scale |
| FigJam | Figma's companion whiteboard; design-team-first with First Draft AI layout generation | SaaS | Free (3 files); Professional $12/editor/mo | Tight Figma integration; great for design teams; limited outside design workflows |
| Lucidspark | Visual brainstorming board from Lucid, integrates with Lucidchart | SaaS | Free tier; Individual $7.95/mo; Team $9/user/mo | Strong Lucidchart diagramming bridge; less AI-native than Miro |
| Excalidraw | Open-source virtual whiteboard with hand-drawn aesthetic; Excalidraw+ adds generative features | Open Source / SaaS | Free OSS; Plus from ~$7/mo | Beloved developer community; limited enterprise features |
| Jeda.ai | AI-native whiteboard with 11 generation commands (flowcharts, wireframes, infographics); multi-LLM agent | SaaS | Free tier; Pro from $19/mo | Purpose-built AI canvas; less established; smaller ecosystem |
| Boardmix | All-in-one online whiteboard with real-time collaboration and integrated video conferencing | SaaS | Free; Pro $8/user/mo | Good value; relative newcomer; fewer integrations |
| Microsoft Whiteboard | Persistent collaborative canvas built into Microsoft 365; ink-first UX | SaaS | Included with Microsoft 365 | Zero friction for M365 shops; weak AI; limited outside Microsoft ecosystem |
| Canva Whiteboard | Whiteboard surface inside Canva with design asset access | SaaS | Included with Canva Free/Pro | Excellent design asset access; shallow collaboration features |
| Mural | Enterprise-focused collaborative canvas with facilitation features | SaaS | Team $9.99/user/mo; Business custom | Strong facilitation toolkit; less AI investment than Miro |
| Concept Board | Collaborative visual workspace with presentation mode and guest access | SaaS | Free; Professional $8/user/mo | Clean UX; strong presentation mode; limited AI features |

## Relevant Industry Standards or Protocols

- **CRDT (Conflict-free Replicated Data Types)** — mathematical data structures enabling concurrent edits across distributed clients to merge automatically without conflicts; foundational to real-time whiteboard sync (implementations: Yjs, Automerge)
- **Operational Transformation (OT)** — earlier approach to real-time collaborative editing used by Google Docs; CRDTs have largely superseded OT for canvas use cases
- **WebRTC (W3C/IETF)** — browser-native peer-to-peer protocol used for low-latency video/audio in collaborative sessions embedded in whiteboard tools
- **WebSockets (RFC 6455)** — persistent full-duplex connection protocol underpinning real-time canvas state synchronisation
- **SVG / Canvas API (W3C)** — web standards for rendering vector and raster graphics in browser-based whiteboard surfaces
- **OpenAPI / JSON** — standard interchange formats used to expose whiteboard content for integration with external AI diagram generation services

## Available Research Materials

1. Shapiro, M. et al. (2011). *Conflict-Free Replicated Data Types*. INRIA Research Report. https://inria.hal.science/inria-00609399 — Peer-reviewed conference paper; foundational CRDT theory
2. Ahmed-Nacer, M. & Urso, P. (2014). *Merging OT and CRDT Algorithms*. INRIA. https://inria.hal.science/hal-00957167v1/document — Preprint; examines hybrid OT/CRDT approaches for collaborative editors
3. IJERT (2023). *Real-Time Collaboration Whiteboard*. International Journal of Engineering Research and Technology. https://www.ijert.org/real-time-collaboration-whiteboard — Peer-reviewed journal; architecture overview
4. Shandilya, S. (2024). *Understanding Real-Time Collaboration with CRDTs*. Medium/Software Engineering blog. https://shambhavishandilya.medium.com/understanding-real-time-collaboration-with-crdts-e764eb65024e — Not peer-reviewed; practitioner explainer
5. ISPRS Archives (2025). *Real-Time Co-editing of High Vertex Count Geometries Using CRDTs*. ISPRS Annals. https://isprs-archives.copernicus.org/articles/XLVIII-4-W13-2025/171/2025/ — Peer-reviewed; evaluates CRDTs under 60 concurrent users on complex geometries
6. Hua, J. et al. (2025). *Geometry-Aware CRDTs for Efficient Collaborative Geospatial Editing*. MDPI ISPRS International Journal. https://www.mdpi.com/2220-9964/14/12/468 — Peer-reviewed; spatial-semantic CRDT model
7. Innovecs (2025). *Collaboration Technologies in 2025: Examples and Trends*. https://innovecs.com/blog/what-is-collaboration-technology/ — Not peer-reviewed; market survey

## Market Research

**Market Size:** The broader online collaboration tools market was valued at over $14 billion in 2024, with collaborative whiteboard tools representing a growing segment; Miro alone was valued at $17.5 billion in its 2022 Series C.

**Funding:** Miro raised $400 million at a $17.5B valuation (2022). Lucid Software raised $500 million in 2021 at a $3B valuation. Jeda.ai has raised seed-stage funding. Excalidraw is community-supported.

**Pricing Landscape:** Most tools offer a free tier of 3 boards; team plans run $8–$16/user/month; enterprise contracts are custom-priced.

**Key Buyer Personas:** Product managers running remote workshops; UX designers doing collaborative ideation; engineering teams diagramming system architecture; facilitators running design sprints and retrospectives.

**Notable Trends:** AI diagram generation from text prompts is now an expected feature; 40% reduction in project turnaround time cited for AI-assisted canvas work; tools are expanding from whiteboarding into persistent project workspaces; tight integration with Jira, Figma, and Notion is a differentiator.

## AI-Native Opportunity

- **Prompt-to-full-diagram**: Go beyond text-to-flowchart to fully-reasoned architecture diagrams, ERDs, and sequence diagrams generated from natural language requirements with automatic layout and labelling
- **Live semantic understanding**: AI that continuously reads canvas content to surface connections, flag contradictions, and suggest missing components rather than waiting for a manual prompt
- **Meeting-to-canvas synthesis**: Automatically populate a whiteboard from a video call transcript, extracting decisions, action items, and concept maps in real time
- **Smart layout and beautification**: Continuously clean up hand-placed sticky notes, align elements, and apply consistent visual hierarchy without user intervention
- **Whiteboard-to-document export**: One-click conversion of a chaotic brainstorm canvas into a structured design document, PRD, or executive summary
