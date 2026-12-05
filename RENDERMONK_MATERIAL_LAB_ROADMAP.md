# RenderMonk AI
## Material Lab & AI Visualization Workspace Roadmap

**Document status:** Product and engineering baseline  
**Scope:** Interactive Material Lab, AI visualization workspace, asset catalog, render jobs, collaboration, exports, and future 3D Studio  
**Current baseline:** Premium marketing frontend exists as a static React/Vite experience. The next stage introduces authenticated workspaces, persistent projects, AI generation, storage, background jobs, and collaboration.

---

## 1. Product direction

RenderMonk should feel like a visual instrument rather than a generic AI chat interface. A user arrives with a layout, product image, material reference, moodboard, or rough prompt. They leave with a coherent visual system: a room, product placement, material study, presentation board, or a set of client-ready renders.

The product has two connected surfaces:

1. **Material Lab:** A focused environment for building, testing, comparing, and saving materials, finishes, palettes, and product variants.
2. **AI Visualization Workspace:** A project-based canvas where users combine layouts, products, materials, references, prompts, camera directions, and generated outputs into a repeatable design workflow.

The two surfaces should share the same asset library, project permissions, generation history, credits, and export system. A material created in Material Lab must be usable in a scene without re-uploading it. A material discovered in a scene should be saveable back to the Lab as a reusable asset.

### Product principles

- **Visual continuity:** Preserve geometry, camera intent, material identity, and scene context when users change one variable.
- **Controlled exploration:** Every generation exposes what changed and supports compare, branch, restore, and reuse.
- **Fast first result:** A user should reach a useful visual in minutes, not configure a complex pipeline first.
- **Professional handoff:** Outputs should be suitable for client review, presentations, specification, and internal decision-making.
- **Human direction stays central:** AI proposes visual outcomes; the designer decides which one becomes part of the project.

---

## 2. Feature roadmap

### Phase 0 — Foundation and product instrumentation

**Goal:** Convert the current public marketing experience into a reliable entry point for the product.

Features:

- Authentication and workspace creation.
- User profile, organization, role, and invitation model.
- Project list with recent projects, starred projects, and empty states.
- Workspace shell with persistent navigation:
  - Projects
  - Material Lab
  - Asset Library
  - Generations
  - Team
  - Usage and billing
- Feature flags for staged rollout of generation and collaboration.
- Product analytics events for onboarding, upload, generation, save, compare, export, and invite flows.
- Credit balance and estimated generation cost shown before expensive jobs.

Acceptance criteria:

- A new user can sign in, create a project, and return to it later.
- A user can invite a teammate with a role.
- Every major product action has an event name and project/user identifier.
- The marketing site can route into the authenticated workspace without exposing private project data.

### Phase 1 — Material Lab MVP

**Goal:** Make materials useful before adding full scene generation.

Core features:

- Material Lab dashboard with collections and recent studies.
- Material creation from:
  - Image upload
  - Multi-image references
  - Text prompt
  - Existing saved material
  - Extracted material from an uploaded room image
- Material editor with four synchronized views:
  - Albedo/base color
  - Roughness
  - Normal or bump impression
  - Full material preview
- Material metadata:
  - Name
  - Category
  - Tags
  - Finish
  - Color family
  - Scale or repeat size
  - Manufacturer or source note
  - License/source status
- Parametric controls for generated variants:
  - Hue
  - Saturation
  - Brightness
  - Contrast
  - Warmth/coolness
  - Roughness
  - Scale
  - Seam visibility
  - Pattern direction
- Side-by-side compare with up to four variants.
- Save variant, duplicate study, rename, archive, and restore.
- Apply a material to a simple preview surface:
  - Wall
  - Floor
  - Countertop
  - Upholstery panel
  - Product swatch
- Export material board as PNG and PDF-ready image.

AI behavior:

- Prompt generation produces multiple variants, not one irreversible result.
- Every result stores its input prompt, references, model, seed where available, settings, and parent asset.
- Regenerate and edit actions create a new version rather than mutating the prior result.
- Users can lock a visual characteristic such as color, grain direction, or pattern density while changing another.

Acceptance criteria:

- A designer can upload a material reference, generate variants, compare them, and save one to a collection.
- A saved material can be applied to a project scene without a second upload.
- The system clearly distinguishes original uploads, AI-generated materials, and derived variants.
- Failed jobs can be retried without losing the original input.

### Phase 2 — AI Visualization Workspace MVP

**Goal:** Support the full layout-to-render loop in a project workspace.

Workspace areas:

- **Project header:** project name, status, owner, collaborators, credits, share/export controls.
- **Input rail:** layout, room photos, product assets, material collections, moodboard references.
- **Scene canvas:** main visual composition and generated result viewer.
- **Inspector:** selected object/material/camera/prompt controls.
- **Generation tray:** job progress, queued jobs, previous outputs, comparison mode.
- **Activity/history:** chronological project actions and branches.

Core features:

- Upload floor plans, sketches, room images, product images, and reference boards.
- Create a project brief with room type, dimensions, style, audience, and desired output.
- Generate an initial concept from layout plus mood references.
- Apply materials to semantic zones such as wall, floor, ceiling, cabinetry, upholstery, and accent surfaces.
- Add, remove, replace, and reposition products through natural-language commands and direct selection.
- Camera controls:
  - Preserve source camera
  - Generate new viewpoint
  - Eye-level interior
  - Wide architectural
  - Detail/macro
  - Top-down plan view
- Render modes:
  - Draft
  - Presentation
  - High-detail
  - Material study
  - Product hero
- Before/after compare and slider comparison.
- Branch a scene into alternate directions without overwriting the parent.
- Save a scene state as a named milestone.
- Export a single render, contact sheet, moodboard, or client presentation board.

Acceptance criteria:

- A user can create a project from a layout and obtain a first render.
- A user can change one material while retaining the composition and camera.
- A user can create two branches, compare them, and restore either branch.
- The generation tray remains usable while another job is processing.
- Reloading the page restores the project and current scene state.

### Phase 3 — Professional Material Intelligence

**Goal:** Make Material Lab valuable for specification and product workflows.

Features:

- Manufacturer and vendor catalogs.
- Product/material ingestion from structured spreadsheets and APIs.
- SKU, finish, collection, price, lead time, and availability metadata.
- Material search by visual similarity, tags, and natural language.
- Material sampling from renders with “save to lab.”
- Seamless/tileable material generation.
- Scale-aware texture previews based on approximate dimensions.
- Light-condition previews:
  - Daylight
  - Warm artificial
  - Cool artificial
  - Low light
- Material application map showing where a finish is used across a project.
- Product and finish schedule for client or procurement handoff.
- Brand lock mode that only permits approved catalog materials.
- Permission controls for private, team, and public catalog assets.

Acceptance criteria:

- A team can import a catalog and search it inside a project.
- A render can produce an understandable list of products and finishes used.
- A brand administrator can restrict a workspace to approved assets.

### Phase 4 — Collaboration, presentations, and team operations

**Goal:** Make RenderMonk part of the review and approval process.

Features:

- Comment pins on a render or material region.
- Mentions and task states: open, reviewing, approved, archived.
- Version timeline with named checkpoints.
- Shareable client review link with read-only access.
- Password-protected or expiring review links.
- Presentation mode with a controlled sequence of boards and render comparisons.
- Brand themes for presentation exports.
- Approval lock preventing accidental edits to approved outputs.
- Team usage dashboard and generation budget controls.
- Organization-level audit log.

Acceptance criteria:

- A client can review without creating an account when invited through a protected link.
- A collaborator can comment on a specific image region.
- An approved output can be exported with project and material metadata.

### Phase 5 — Live 3D Studio

**Goal:** Add a persistent editable 3D scene after the 2D workflow is reliable.

Features:

- Layout-to-3D room shell reconstruction.
- Editable walls, openings, floors, ceilings, and zones.
- Product placement with approximate dimensions.
- Material assignment to 3D surfaces.
- Camera bookmarks.
- Lightweight real-time preview.
- Render current 3D view using the same AI and deterministic scene inputs.
- Manual edits and prompt edits share a version history.
- Build usage shown clearly before model creation or prompt-driven changes.

This phase should not block the first product release. A strong 2D and image-based workflow provides value sooner and creates the asset, project, and usage foundation required by Live 3D Studio.

---

## 3. Target user journeys

### Journey A: Material exploration

1. User opens Material Lab.
2. User uploads a reference image or types “warm honed travertine with subtle horizontal movement.”
3. System generates four materially distinct variants.
4. User adjusts warmth and scale while locking the stone family.
5. User compares variants on wall, floor, and countertop previews.
6. User saves one as “Villa 04 / Honed Travertine / Warm.”
7. User applies it to a project scene.
8. User exports a material study for review.

### Journey B: Layout to concept render

1. User creates a project and uploads a floor plan.
2. System detects likely zones and asks for confirmation.
3. User adds a moodboard and selects a project brief.
4. System produces three concept directions.
5. User chooses one and locks camera and layout.
6. User swaps a saved material and one product.
7. System produces a high-detail render.
8. User branches a second direction and compares both.

### Journey C: Brand catalog visualization

1. Catalog manager imports product images and metadata.
2. System creates product asset records and detects duplicate assets.
3. Designer searches “low lounge chair, saddle leather, warm neutral.”
4. Designer places the approved product into a scene.
5. Designer tests approved fabric variants.
6. The final render records product and finish usage.
7. Team exports a client board and product schedule.

---

## 4. Technical architecture

### 4.1 Recommended platform shape

The current project is a React/Vite frontend with a prepared Express/tRPC/Drizzle starter. The product stage should enable the managed server and database capabilities, then add object storage and a background job layer. The browser should never call an AI provider directly with a secret key.

```text
Browser / React workspace
        |
        | HTTPS, session cookie or bearer fallback
        v
Express application + tRPC API
        |
        +--> Authentication and authorization
        +--> MySQL via Drizzle
        +--> Object storage for source files and generated assets
        +--> Generation job dispatcher
        +--> Usage and credit ledger
        +--> Realtime event stream
        |
        v
Background workers
        |
        +--> image understanding
        +--> material generation
        +--> scene render generation
        +--> masking / segmentation
        +--> export composition
        +--> asset metadata extraction
        |
        v
AI and media providers through server-side service adapters
```

### 4.2 Frontend architecture

Recommended client structure:

```text
client/src/
  app/
    router.tsx
    providers.tsx
    queryClient.ts
  components/
    shell/
      WorkspaceShell.tsx
      ProjectHeader.tsx
      WorkspaceNav.tsx
    canvas/
      SceneCanvas.tsx
      RenderViewer.tsx
      CompareSlider.tsx
      CameraControls.tsx
    material-lab/
      MaterialLabPage.tsx
      MaterialGenerator.tsx
      MaterialInspector.tsx
      MaterialPreview.tsx
      MaterialCompare.tsx
      MaterialCollection.tsx
    generation/
      GenerationTray.tsx
      GenerationCard.tsx
      GenerationProgress.tsx
    assets/
      AssetUploader.tsx
      AssetLibrary.tsx
      AssetPicker.tsx
      CatalogImport.tsx
    collaboration/
      CommentPins.tsx
      ActivityTimeline.tsx
      ShareDialog.tsx
  pages/
    Home.tsx
    Projects.tsx
    ProjectWorkspace.tsx
    MaterialLab.tsx
    AssetLibrary.tsx
    Settings.tsx
```

State should be separated into three layers:

- **Server state:** projects, scenes, assets, generations, comments, usage, permissions. Use TanStack Query through tRPC.
- **Ephemeral UI state:** selected asset, active tab, inspector values, compare slider, modal state. Keep local or in a small workspace store.
- **Durable draft state:** unsaved prompt edits, active branch, pending composition changes. Persist debounced drafts through a project-scoped API so refresh does not destroy work.

The scene canvas should be driven by a normalized scene document rather than ad hoc component state. This makes branching, history, export, and future 3D support possible.

Example scene document:

```ts
type SceneDocument = {
  id: string;
  projectId: string;
  parentSceneId?: string;
  name: string;
  sourceAssetIds: string[];
  zones: Array<{
    id: string;
    kind: "wall" | "floor" | "ceiling" | "cabinetry" | "upholstery" | "accent";
    maskAssetId?: string;
    materialAssetId?: string;
  }>;
  products: Array<{
    id: string;
    assetId: string;
    transform?: { x: number; y: number; scale: number; rotation: number };
    locked?: boolean;
  }>;
  camera: {
    mode: "source" | "wide" | "eye-level" | "detail" | "top-down";
    crop?: { x: number; y: number; width: number; height: number };
  };
  promptContext: string;
  lockedAttributes: string[];
  latestGenerationId?: string;
};
```

### 4.3 Backend modules

Recommended server modules:

```text
server/
  routers/
    projects.ts
    scenes.ts
    materials.ts
    assets.ts
    generations.ts
    exports.ts
    collaboration.ts
    usage.ts
  services/
    authz.ts
    storage.ts
    assetPipeline.ts
    generationOrchestrator.ts
    materialService.ts
    sceneService.ts
    exportService.ts
    usageLedger.ts
    notifications.ts
  workers/
    generationWorker.ts
    assetAnalysisWorker.ts
    exportWorker.ts
```

The tRPC layer should handle user-facing mutations and queries. Long-running AI work should be represented as jobs and processed asynchronously. A mutation such as `generations.create` should validate inputs, reserve credits, create a job record, and return a generation ID immediately. The client then observes progress through polling or a realtime channel.

### 4.4 Data model

The minimum durable schema should include:

- `organizations`: workspace owner, plan, settings, created time.
- `organization_members`: user, organization, role, invitation state.
- `projects`: organization, name, brief, status, cover asset, timestamps.
- `project_members`: project-level access overrides.
- `assets`: source file, type, storage key, dimensions, checksum, visibility, metadata.
- `asset_versions`: transformations, derived assets, parent asset, analysis data.
- `material_studies`: prompt, reference assets, controls, status, collection.
- `material_variants`: material study, preview asset, maps, metadata, approval state.
- `scenes`: project, parent scene, scene document, branch name, status.
- `scene_assignments`: scene, zone/product, asset/material, transform, lock state.
- `generations`: project, scene, generation type, prompt, settings, provider, model, status, error, output asset.
- `generation_inputs`: generation, input asset, input role, mask/region data.
- `generation_events`: generation, status transition, progress, message, timestamp.
- `comments`: project/scene/generation, author, body, region, status.
- `exports`: project/scene, format, status, output asset, settings.
- `usage_ledger`: organization, user, event type, units, credits, generation reference.
- `catalog_products`: organization, SKU, product metadata, asset references, approval state.
- `audit_events`: organization, actor, action, entity, timestamp, metadata.

Every user-owned record should be scoped through the organization or project. Never trust an organization ID sent by the browser without checking membership server-side.

### 4.5 Storage strategy

Use object storage for all binary assets. Keep database records small and searchable.

Suggested key layout:

```text
org/{organizationId}/projects/{projectId}/assets/{assetId}/original
org/{organizationId}/projects/{projectId}/assets/{assetId}/derived/{version}.webp
org/{organizationId}/projects/{projectId}/generations/{generationId}/output.webp
org/{organizationId}/projects/{projectId}/exports/{exportId}/presentation.pdf
```

Store these fields in the database:

- Original filename and MIME type
- Byte size and checksum
- Width, height, and orientation
- Storage key and signed URL expiry policy
- Visibility and retention status
- Parent asset and derivation type
- AI/provider metadata where applicable

Source uploads should be virus-scanned and type-validated before entering the asset pipeline. Browser clients should upload using short-lived signed URLs, then notify the server to finalize the asset record.

### 4.6 AI generation pipeline

A generation is a state machine, not a single HTTP request.

```text
draft
  -> validating
  -> inputs_ready
  -> queued
  -> running
  -> post_processing
  -> ready
  -> exported
```

Terminal failure states:

- `failed_validation`
- `failed_provider`
- `failed_timeout`
- `cancelled`
- `expired`

Pipeline steps:

1. **Validate:** Confirm project access, input types, size limits, prompt limits, and available credits.
2. **Normalize:** Convert files to supported formats, normalize orientation, create thumbnails, and preserve originals.
3. **Understand:** Extract dimensions, scene cues, likely zones, product regions, material regions, and image embeddings where needed.
4. **Build prompt package:** Combine user prompt, project brief, scene document, locked attributes, masks, references, and negative constraints.
5. **Reserve usage:** Create a pending ledger entry so the user sees the cost before the provider call.
6. **Dispatch:** Send the job through a provider adapter with a provider-neutral internal request shape.
7. **Track:** Store provider request ID and progress events. Do not expose provider secrets or raw credentials to the client.
8. **Post-process:** Validate output, generate thumbnails, extract dimensions, optionally create masks or material crops, and attach derived assets.
9. **Finalize:** Mark the generation ready, settle the usage ledger, update the scene pointer, and notify subscribers.
10. **Recover:** On failure, release or refund reserved credits according to policy and preserve the failed job for diagnostics.

Provider adapter interface:

```ts
interface VisualizationProvider {
  createImageGeneration(input: ProviderGenerationInput): Promise<{ providerJobId: string }>;
  getGenerationStatus(providerJobId: string): Promise<ProviderStatus>;
  cancelGeneration?(providerJobId: string): Promise<void>;
}
```

Do not couple the UI to a specific model name. The UI should ask for an intent such as `material_variant`, `draft_scene`, or `presentation_render`; the server selects an approved model and provider based on plan, quality, latency, and capability.

### 4.7 Material Lab technical behavior

Material Lab should represent a material as a reusable asset bundle rather than a single flat image:

```text
MaterialAsset
  - preview image
  - albedo/base color image
  - roughness map or inferred value
  - normal/bump map or inferred value
  - scale metadata
  - repeat/seam metadata
  - extraction/generation provenance
  - approved variants
```

For the first release, map generation can be inferred or simulated from the source image and represented as metadata. Do not promise physically accurate PBR output until it has been validated across representative surfaces.

The interaction model should be:

- **Generate:** produce a small set of variants.
- **Tune:** adjust a constrained set of controls.
- **Compare:** show a stable preview surface and preserve the same lighting/camera.
- **Apply:** attach the material to a project zone.
- **Save:** create a named, versioned asset.
- **Branch:** preserve the original while exploring a new direction.

A material change in a scene should create a new scene version or scene assignment revision. It should never mutate the original shared material without explicit permission.

### 4.8 Realtime updates

Use a simple and resilient model:

- Initial release: tRPC query plus short polling for generation status.
- Next step: Server-Sent Events for generation and collaboration updates.
- Later: WebSocket channels for cursor presence, live comments, and simultaneous editing.

Events should be project-scoped and resumable. The client should be able to reconnect and request events after the last known event ID.

Example events:

```text
generation.created
generation.progress
generation.ready
generation.failed
scene.updated
material.saved
comment.created
export.ready
member.joined
```

### 4.9 Export architecture

Exports should be asynchronous jobs because presentation boards and PDFs may combine many large assets.

Export types:

- Single image
- Before/after comparison
- Material study board
- Moodboard
- Client presentation board
- Product/finish schedule
- Project archive

The export service should accept a declarative export document:

```ts
type ExportDocument = {
  title: string;
  subtitle?: string;
  brandTheme?: string;
  pages: Array<{
    layout: "hero" | "grid" | "compare" | "material" | "schedule";
    items: Array<{ assetId: string; caption?: string; metadata?: Record<string, string> }>;
  }>;
};
```

This keeps exports repeatable and makes branded presentation templates possible later.

---

## 5. API surface

Initial tRPC routers should expose these operations:

### Projects

- `projects.list`
- `projects.get`
- `projects.create`
- `projects.update`
- `projects.archive`
- `projects.inviteMember`

### Assets

- `assets.createUpload`
- `assets.finalizeUpload`
- `assets.list`
- `assets.get`
- `assets.createDerived`
- `assets.delete`
- `assets.search`

### Material Lab

- `materials.listCollections`
- `materials.createStudy`
- `materials.generateVariants`
- `materials.updateControls`
- `materials.compare`
- `materials.saveVariant`
- `materials.applyToScene`
- `materials.extractFromImage`

### Scenes

- `scenes.create`
- `scenes.get`
- `scenes.updateDraft`
- `scenes.branch`
- `scenes.restore`
- `scenes.applyMaterial`
- `scenes.addProduct`
- `scenes.updateCamera`

### Generations

- `generations.create`
- `generations.list`
- `generations.get`
- `generations.cancel`
- `generations.retry`
- `generations.compare`

### Collaboration and exports

- `comments.list`
- `comments.create`
- `comments.resolve`
- `exports.create`
- `exports.get`
- `exports.download`
- `shareLinks.create`
- `shareLinks.revoke`

All mutations should return stable IDs and timestamps. Long-running operations should return a job or generation ID rather than waiting for provider completion.

---

## 6. Security and trust model

- Require authentication for projects, assets, generations, and exports.
- Enforce organization and project membership on every protected procedure.
- Use signed, short-lived asset URLs.
- Do not expose AI-provider keys, storage credentials, or internal job IDs that can be used to access another tenant.
- Validate MIME type, file size, image dimensions, and file signature.
- Sanitize filenames and never use user-provided paths directly in storage keys.
- Rate-limit upload, generation, export, and invitation endpoints.
- Reserve credits before generation and reconcile after completion.
- Record audit events for asset deletion, sharing, catalog changes, and approval actions.
- Allow organization owners to delete source and generated assets.
- Define retention rules for failed jobs and temporary provider files.
- Treat generated images as untrusted content; never execute or parse them as code.
- Sanitize prompt and metadata fields before rendering them into HTML or PDFs.
- Use `SameSite=None; Secure` for cross-site Preview session cookies where cookie-based login is enabled.

---

## 7. Reliability and observability

Track the following metrics:

- Time to first useful render
- Generation success rate by intent and provider
- Median queue time and provider time
- Material variant save rate
- Render retry rate
- Asset upload failure rate
- Export completion time
- Credits consumed per organization
- Active projects and weekly returning workspaces
- Percentage of scenes with a saved branch or approved output

Each generation should have a correlation ID shared across API logs, job logs, provider calls, and UI events. Store user-facing failure messages separately from internal diagnostic messages.

Required operational controls:

- Idempotency keys for generation and export creation.
- Retry with exponential backoff for transient provider failures.
- Dead-letter state for jobs requiring manual inspection.
- Timeouts for upload finalization, provider polling, and exports.
- Cancellation support for queued and provider-supported running jobs.
- Daily cleanup of expired signed URLs and temporary assets.
- Admin view for failed jobs and usage reconciliation.

---

## 8. Suggested implementation sequence

### Sprint 1 — Workspace foundation

Enable server and database, add authentication and organization membership, create the workspace shell, and establish project routing. Add the route and permission helpers before building feature screens.

### Sprint 2 — Asset pipeline

Add signed uploads, asset records, thumbnails, asset browsing, and the first project input rail. Make uploads reliable before connecting AI generation.

### Sprint 3 — Generation jobs

Add generation records, usage reservation, async processing, status polling, retry/cancel states, and a provider adapter. Start with one approved generation intent: `draft_scene`.

### Sprint 4 — Material Lab MVP

Add material studies, variant generation, compare view, save/apply actions, and a stable preview surface. Keep the first control set small and understandable.

### Sprint 5 — Scene workspace

Add scene document persistence, branch/restore, material assignments, product placement, inspector controls, and the generation tray.

### Sprint 6 — Export and review

Add image export, material board export, comments, share links, and presentation-ready output. Instrument the full review journey.

### Sprint 7 — Catalog and team features

Add product catalogs, approvals, organization roles, brand lock mode, usage dashboard, and team activity.

### Sprint 8+ — Live 3D Studio

Validate the 2D workflow and asset model first. Then introduce 3D reconstruction, editable scene geometry, camera bookmarks, and render-from-view.

---

## 9. Definition of a strong first release

The first production release does not need a full 3D editor. It should be considered successful if a designer can:

1. Sign in and create a project.
2. Upload a layout and one or more references.
3. Generate a useful first concept.
4. Open Material Lab and create or save a material variant.
5. Apply that material to the scene.
6. Generate a refined render while preserving the chosen camera and composition.
7. Compare two directions.
8. Export a polished image or material board.
9. Return later and find every input, generation, variant, and decision intact.

That loop is the core of RenderMonk. Live 3D, catalogs, multi-user review, and advanced presentation features should deepen the loop rather than distract from it.
