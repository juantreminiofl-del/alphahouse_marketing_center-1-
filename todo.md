# AlphaHouse Marketing Command Center — TODO

## Foundation
- [x] Define database schema (alerts, campaigns, content_items, creative_assets, compliance_rules, publishing_settings, users) — Content Calendar is derived from content_items.scheduledFor; Campaign History is derived from campaigns with status approved/archived plus their associated content_items (no separate tables needed)
- [x] Generate and apply Drizzle migration
- [x] Seed demo data (alerts, campaigns, current content, scheduled content for next week, archived/published history with performance notes)
- [x] Build backend tRPC routers covering all features
- [x] Establish premium dark theme aligned with AlphaHouse brand (deep black + cyan/magenta accents)
- [x] Build a custom CommandLayout shell with sidebar navigation tailored to the Marketing Command Center brand (intentional deviation from the generic DashboardLayout: navigation labels, badge counts, brand mark, and live UTC clock are all command-center specific)

## Features
- [x] Feature 1 — Marketing Command Center overview (alerts, pending campaigns, awaiting approval, scheduled posts, compliance warnings)
- [x] Feature 2 — Intel Agent Feed (real-time crypto alerts; approve / ignore / save-for-Friday actions; noise filtering)
- [x] Feature 3 — AI Content Generation Engine (auto-triggered when an alert is approved; produces social posts, carousel copy, video scripts, blog angles)
- [x] Feature 4 — Weekly Campaign Generator (3 Friday proposals: Educational, Contrarian, Brand/Trust; uses saved alerts)
- [x] Feature 5 — Content Calendar (Instagram, Facebook, X, TikTok, YouTube Shorts, blog rhythm)
- [x] Feature 6 — Compliance Review Agent (scans risky phrases; suggests safer alternatives)
- [x] Feature 7 — Creative Studio renders real generated images (built-in image generator wired in via creative.generate; previewUrl rendered)
- [x] Feature 8 — Campaign-to-Content Repurposing Engine (one campaign → blog + social + scripts + email)
- [x] Feature 9 — Human-in-the-Loop Approval Workflow (campaign-level + piece-level approve/reject)
- [x] Feature 10 — Campaign History shows associated approved/rejected/published content items per campaign with counts
- [x] Feature 11 — Publishing Settings (Meta, X, TikTok, YouTube, email API connections)

## Quality
- [x] Vitest test: campaign approval / Repurposing Engine produces multi-channel content tied to campaign
- [x] Final smoke check via webdev_check_status
- [x] Initial checkpoint saved

## Documentation
- [x] Write user manual covering all features and ideal workflows

## v2 production roadmap — pre-build gate (STOPPED, awaiting user)
- [ ] User answers 14 pre-build questions (publishing path, migration policy, secrets, worker, locking, LLM guardrails, industry packs, GDPR, timeline, acceptance bar, Manus dependency, phase ordering, IP logging, trust-page feature flags)
- [ ] Write Sprint 1 detailed implementation plan (files / tables / migrations / tests / risks per phase)
- [ ] User signs off on Sprint 1 plan
- [ ] Execute Sprint 1: System Status, multi-tenant, RBAC, audit log, secrets, security audit

## v2 redirected to Manual-Publishing-first — pre-build gate (STOPPED, awaiting user)
- [ ] User reviews "Manual-First Pivot — Pre-Build Reality Check" and answers remaining decisions
- [ ] Write revised Sprint 1 implementation plan (Manual Publishing Assistant focus)
- [ ] User signs off on revised Sprint 1 plan
- [ ] Execute revised Sprint 1

## Sprint 1 — Trust-first foundation + Manual Publishing Assistant
- [x] Phase 1.1 — Multi-tenant foundation + AlphaHouse/Demo workspace split (12/12 vitest passing, including 6 isolation specs; tsc/lsp clean; AlphaHouse clean tenant + Demo seeded tenant verified)
- [x] Phase 1.2 — RBAC + permission guards (approved by user)
- [ ] Phase 1.3 — Append-only audit log + approval events (implementation done; gaps below to close before report + approval)
- [ ] Phase 1.4 — Content versioning + optimistic locking (content_versions, campaign_versions, lockVersion; edit-after-approval flow)
- [ ] Phase 1.5 — Feature flags + System Status page (controlledBy column; feature_runs; honest cards per capability)
- [ ] Phase 1.6 — Manual Publishing Assistant (post_packages rename; 11-status state machine; Queue + Detail pages; live URL validation; creative provider layer)
- [ ] Phase 1.7 — UTM generation + reminders + Resend email
- [ ] Phase 1.8 — Encrypted secrets + privacy foundation + security audit

## Phase 1.1 audit (held before 1.2)
- [x] Produce Phase 1.1 completion audit report (delivered)
- [x] Received user approval to proceed to Phase 1.2

## Phase 1.2 sub-tasks
- [x] Wrote canonical Phase 1.1 manual migration SQL at drizzle/manual/0002_phase_1_1_manual.sql
- [x] Designed permission matrix (six roles × every action) in server/_core/permissions.ts
- [x] Implemented permissionProcedure(action) in server/_core/trpc.ts
- [x] Applied permissionProcedure (or in-handler can()) to every mutation in server/routers.ts
- [x] Added members router (list, invite, changeRole, remove) with last-Owner guard
- [x] Built Workspace Settings → Members UI at /members with role-gated controls
- [x] Added role-aware vitest specs (14 unit + 8 integration = 22 new tests, total 34/34)
- [x] Added two vitests proving the last-Owner-of-a-workspace cannot be demoted (changeRole) or removed (remove) — 36/36 passing
- [x] Confirmed tsc/lsp clean and all tests pass
- [x] Saved Phase 1.2 checkpoint (version 2e7cfaf9)
- [x] Wrote Phase 1.2 completion report (delivered) and HOLDING for explicit user approval before Phase 1.3

## Phase 1.3 — append-only audit log + approval events (in progress)

User-imposed constraints (must hold for the rest of Sprint 1):
- Strict separation between content generation, approval, and publishing
- No AI-generated content may bypass approval gates
- Audit trails must be immutable once written
- Server-side RBAC remains the trust boundary
- Publishing controls stay Owner/Admin only unless explicitly expanded

Sub-tasks:
- [x] Designed audit_events table (id, workspaceId, actorUserId, actorRole, action, entityType, entityId, summary, contextJson, ipHash, userAgent, createdAt) + 6 indexes
- [x] Generated migration (0003_wonderful_rachel_grey.sql) and applied; canonical safe-migration SQL captured at drizzle/manual/0003_phase_1_3_manual.sql
- [x] Built server/_core/audit.ts (emitAuditEvent, audit, listAuditEvents, countAuditEvents, hashIp) — insert-only, no update/delete export, verified by surface test
- [x] IP hashing: HMAC-SHA256 with AUDIT_IP_SALT (falls back to JWT_SECRET, then to a dev-fallback string), truncated to 16 hex chars; will be reported in System Status when 1.5 lands
- [x] Wired audit() into every state-changing mutation in routers.ts (members + alerts + campaigns + content + compliance + creative + publishing + workspace)
- [x] Added audit.list and audit.count procedures (read-only) with filters: actorUserId, entityType, entityId, action, since, until
- [x] Added /activity page with filters and immutability disclosure
- [ ] Add role-based redaction: Viewer / Writer / Compliance Reviewer must NOT see hashed IP values (redact server-side in audit.list)
- [ ] Vitest spec: lower roles get null/redacted ipHash from audit.list; Owner/Admin/MarketingLead get the hash
- [ ] Vitest spec (documented separation-of-duties): if the same actor creates and approves the same campaign, both audit rows surface in the trail under the same actor — documents that v1 trusts the trail; v2 will enforce SoD
- [x] Vitest specs (11 new audit tests, 47/47 total):
      (a) emission — admin approval emits audit row with actor + role + IP-hash
      (b) module-surface immutability — no update/delete export from audit.ts (asserted by Object.keys scan against forbidden patterns + exact surface assertion)
      (c) workspace isolation — audit.list refuses non-member; events from workspace 2 are not surfaced to workspace 1 caller
      (d) separation-of-duties — denied actions emit no audit row; allowed actions capture role correctly (Admin / MarketingLead distinct from Writer / Viewer)
      (e) IP hashing — 5 specs: null-safety, determinism, distinctness, 16-char hex output, never echoes raw IP
- [x] tsc/lsp clean (0 errors), 47/47 tests passing
- [x] Saved Phase 1.3 checkpoint (version 5866a020)
- [ ] Close gaps (IP redaction + SoD documentation test) above
- [ ] Write Phase 1.3 completion report and HOLD for approval before Phase 1.4
