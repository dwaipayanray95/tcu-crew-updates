## v8.2.7 - 2026-12-28

- Modules are set per company, not per person (223e564)
- Add a smoke test for the employee profile page (9896038)
- Remove dead code and update docs after the ClickUp removal (d25c081)
- Remove ClickUp and close a shift-delete hole (4503dab)
- feat(ui): align leave, dispute, and personal task modals with tonal design language (5d58e06)
- Fix ProJets task modal blur, slim quick-add bar, and pass project code (aaf841f)
- Polish ProJets task detail panel layout, pickers, and auto-save (df711d2)
- Unify ProJets task detail panel layout and inline inputs (4908b07)
- feat(projets): add due times, searchable project picker, and inline task metadata (2ad62dd)
- Unify ProJets task metadata layout, add searchable project picker, and inline assignee avatars (6b4c02c)
- Unify ProJets task metadata layout and assignee display (cf98453)
- Unify ProJets task metadata into a consistent 3x2 labeled grid (efb249e)
- Add project code selection to ProJets task creation and polish modal/form layouts (a0e4987)
- Add debug-only Skip button to desktop clock-in gate (63ee215)
- Docs: how to add tables and code now that there are several companies (3101db3)
- App: hide switched-off modules on the dashboard, profile and search (074f2a6)
- App: Company admin page (bae0b06)
- App: company-aware sign-in, About screen and module switches (ad31e18)
- Backend and functions: stay inside the company being served (6c2f8c7)
- Database: keep every company's data separate, with invite-only sign-up (47a7ba3)
- Redesign Appearance tab and scope display scaling to the content canvas (500f951)
- Redesign About page and restyle Sign Out button to match theme (f22dcf0)
- Restyle Settings Sign Out button to match the tonal sidebar theme (d5658d5)
- Redesign Profile page for better density, clarity, and ProJets integration (1604b6a)
- Redesign profile page with expanded stats, compact 7-day strip, and ProJets tasks (0fa3183)
- Log warning diagnostics when ProJets returns no tasks for a peer (1856225)
- Align Comms desktop UI with tonal theme and connect inspector tasks to ProJets (97efa32)
- chore: bump app version for admin UI alignment and layout fixes (cf81c83)
- Give the Mails tab the app's card layout (1a1e7c3)
- Align admin app cards with elevation theme and widen admin subpages (3ffcdab)
- Hold the chosen font until typing and compact its list (73f7cbc)
- Keep the chosen font and close new mail with Esc (cf591ca)
- Redesign the mail composer (fec9a7b)
- Open the mail when its notification is tapped (483405c)
- Keep PGlite 0.3: 0.6 runs out of memory on the database tests (c23bd56)
- Update dependencies (4e163d4)
- macOS: build for Apple-chip Macs only (6350b02)
- Shrink the downloads: compress APK libraries, drop unused assets, LZMA DMG (cfbba65)
- Speed up local lookups, clean up temp files, stop double mail checks (c426215)
- CI: faster releases and database tests; smaller Mac DMG (d0b7ab9)
- Web: update sqlite3.wasm and drift_worker.js to match pubspec.lock (50c4a62)
- Mails: list and order conversations the way Gmail does (fdd0393)
- Mails: don't lose new mail when a sync step fails (8f207e8)
- Startup: don't show the sign-in page to someone already signed in (093418b)
- Startup: show the Clock-In Gate without waiting for the cloud (6547be0)
- Windows: don't restyle the window again on hot restart (1d7b9f3)
- Web: no clock in/out, layout chosen by device (0e313e5)
- Keep each person's preferences with their account (cb3089f)
- Mails: name the alert topic; stop the reply bar overflowing on phones (a376a54)
- Mails: alert for every new reply, and only once per mail (76618ed)
- feat(mail): style mail trail and reply bar as a unified grouped stack (89bb8ce)
- Mails: alerts for new mail while the app is closed (Android) (fcecac6)
- Mails: make the tab a full mailbox (3688fd1)
- Ensure new Gmail messages notify reliably and appear instantly in the inbox (5dede57)
- Improve mail reader formatting, inline replies, and grouped action bar (d6ae026)
- feat(mail): add rich-text composing, HTML mail rendering, LRU search cache, and reliable background mail notifications (71479f0)
- Show cached mail views immediately while revalidating in the background (1994e11)
- feat(mail): add incremental Gmail history sync and notification integration (c7d1d47)
- Add Gmail-integrated Mails tab next to Dashboard (dfa0458)
- ProJets: live updates through one Realtime channel (115f361)
- ProJets: link tasks to a project code; Drive files follow the code (d14cfe9)

<details><summary>Full commit list</summary>

- Modules are set per company, not per person (223e564)
- Add a smoke test for the employee profile page (9896038)
- Remove dead code and update docs after the ClickUp removal (d25c081)
- Remove ClickUp and close a shift-delete hole (4503dab)
- feat(ui): align leave, dispute, and personal task modals with tonal design language (5d58e06)
- Fix ProJets task modal blur, slim quick-add bar, and pass project code (aaf841f)
- Polish ProJets task detail panel layout, pickers, and auto-save (df711d2)
- Unify ProJets task detail panel layout and inline inputs (4908b07)
- feat(projets): add due times, searchable project picker, and inline task metadata (2ad62dd)
- Unify ProJets task metadata layout, add searchable project picker, and inline assignee avatars (6b4c02c)
- Unify ProJets task metadata layout and assignee display (cf98453)
- Unify ProJets task metadata into a consistent 3x2 labeled grid (efb249e)
- Add project code selection to ProJets task creation and polish modal/form layouts (a0e4987)
- Add debug-only Skip button to desktop clock-in gate (63ee215)
- Docs: how to add tables and code now that there are several companies (3101db3)
- App: hide switched-off modules on the dashboard, profile and search (074f2a6)
- App: Company admin page (bae0b06)
- App: company-aware sign-in, About screen and module switches (ad31e18)
- Backend and functions: stay inside the company being served (6c2f8c7)
- Database: keep every company's data separate, with invite-only sign-up (47a7ba3)
- Redesign Appearance tab and scope display scaling to the content canvas (500f951)
- Redesign About page and restyle Sign Out button to match theme (f22dcf0)
- Restyle Settings Sign Out button to match the tonal sidebar theme (d5658d5)
- Redesign Profile page for better density, clarity, and ProJets integration (1604b6a)
- Redesign profile page with expanded stats, compact 7-day strip, and ProJets tasks (0fa3183)
- Log warning diagnostics when ProJets returns no tasks for a peer (1856225)
- Align Comms desktop UI with tonal theme and connect inspector tasks to ProJets (97efa32)
- chore: bump app version for admin UI alignment and layout fixes (cf81c83)
- Give the Mails tab the app's card layout (1a1e7c3)
- Align admin app cards with elevation theme and widen admin subpages (3ffcdab)
- Hold the chosen font until typing and compact its list (73f7cbc)
- Keep the chosen font and close new mail with Esc (cf591ca)
- Redesign the mail composer (fec9a7b)
- Open the mail when its notification is tapped (483405c)
- Keep PGlite 0.3: 0.6 runs out of memory on the database tests (c23bd56)
- Update dependencies (4e163d4)
- macOS: build for Apple-chip Macs only (6350b02)
- Shrink the downloads: compress APK libraries, drop unused assets, LZMA DMG (cfbba65)
- Speed up local lookups, clean up temp files, stop double mail checks (c426215)
- CI: faster releases and database tests; smaller Mac DMG (d0b7ab9)
- Web: update sqlite3.wasm and drift_worker.js to match pubspec.lock (50c4a62)
- Mails: list and order conversations the way Gmail does (fdd0393)
- Mails: don't lose new mail when a sync step fails (8f207e8)
- Startup: don't show the sign-in page to someone already signed in (093418b)
- Startup: show the Clock-In Gate without waiting for the cloud (6547be0)
- Windows: don't restyle the window again on hot restart (1d7b9f3)
- Web: no clock in/out, layout chosen by device (0e313e5)
- Keep each person's preferences with their account (cb3089f)
- Mails: name the alert topic; stop the reply bar overflowing on phones (a376a54)
- Mails: alert for every new reply, and only once per mail (76618ed)
- feat(mail): style mail trail and reply bar as a unified grouped stack (89bb8ce)
- Mails: alerts for new mail while the app is closed (Android) (fcecac6)
- Mails: make the tab a full mailbox (3688fd1)
- Ensure new Gmail messages notify reliably and appear instantly in the inbox (5dede57)
- Improve mail reader formatting, inline replies, and grouped action bar (d6ae026)
- feat(mail): add rich-text composing, HTML mail rendering, LRU search cache, and reliable background mail notifications (71479f0)
- Show cached mail views immediately while revalidating in the background (1994e11)
- feat(mail): add incremental Gmail history sync and notification integration (c7d1d47)
- Add Gmail-integrated Mails tab next to Dashboard (dfa0458)
- ProJets: live updates through one Realtime channel (115f361)
- ProJets: link tasks to a project code; Drive files follow the code (d14cfe9)

</details>

## v7.2.20 - 2026-12-23

### New
- **ProJets**: Introduced ProJets, an embedded project tracking and management system complete with multi-tenant workspaces, folders, Kanban board and list views, custom fields, checklists, attachments synced to Google Drive, activity history, and org-scoped comments.
- **Admin Projects**: Added an admin Projects page and project catalog support to scale large catalogs and manage ProJets folders.

### Improved
- **Desktop Navigation & UI**: Unified desktop navigation directly into the window title bar, consolidated the More/Settings hub, added design tokens with spring motion, and implemented compact, data-dense layouts across desktop views.
- **Reimbursements**: Redesigned reimbursement modals (New Reimbursement, user detail, and Review & File dialogs) for faster entry, inline previews, safer deletion, and app-wide dropdown theming consistency. Filing no longer emails zips directly to accounts.
- **Admin & Monitoring**: Moved the TCU backend monitoring card from Settings to Admin Monitoring and added a dismiss button for stuck Zoho sync jobs.

### Fixed
- **Windows & Shell**: Prevented Windows from painting a classic caption bar over frameless windows, restored window controls and sign-out access on the clock-in/out gate, and stopped the update overlay pulse animation when hidden.
- **Notifications**: Refined notification popover alignment, category filtering, and left-aligned header popovers.

<details><summary>Full commit list</summary>

- Fix release quality gate: remove unused code and stray template test (0fd0719)
- Update pubspec.yaml configuration (ca075b2)
- Prevent Windows from painting classic caption bar over frameless window (da00f6f)
- Stop UpdateOverlay pulse animation when hidden (95e0c7a)
- ProJets: upload attachments straight from the app to Drive (5349d08)
- ProJets: keep task attachments in Google Drive through the VPS (d9e77ba)
- Add admin Projects page and ProJets project folders (ab58a5f)
- ProJets: redesign list header, add tabs, search, filters and quick add (bdadc01)
- ProJets: per-person visibility, shared fields, relationships across lists (92ef075)
- ProJets: confirm task delete, hide admin-only deletes, readable history (9e0d3d9)
- Move TCU backend card from Settings to Admin Monitoring (70c05dc)
- Refine notification popover alignment and category filtering (6301ff0)
- Improve notification filtering and left-aligned header popover (217adeb)
- Restore window controls and sign-out access on the clock-in/out gate (7e49f15)
- Refine ProJets UI and unify desktop navigation into the title bar (241bcc6)
- Reorganize desktop navigation bar, notifications, and More/Settings hub (16be27b)
- Consolidate desktop navigation into title bar and add More hub tab (2617174)
- Integrate desktop navigation header into the window title bar (a2e6a4d)
- Merge desktop header into title bar and round frameless window corners (db8fd9c)
- Merge desktop navigation header into the window title bar (6dd7242)
- Integrate desktop navigation header into the window title bar (a1d1634)
- Redesign ProJets task detail modal with breadcrumb navigation and searchable assignees (03edb46)
- ProJets: ClickUp-style grouped list, full task create modal, collapsible sidebar, and modal blurs (e3151ae)
- Update app shell, dashboard, admin, board, and notification views (5e6ce38)
- feat(ui): add design tokens, spring motion, standardized blurs, and progressive edges (e94c5ef)
- v7.0.0+55: Introducing ProJets, TCU Crew's own project tracking and management system. (357ed54)
- projets: polish Kanban board, collapsible sidebar rail, and avatar tooltips (dbd3874)
- feat(projets): compact desktop UI, centered task modal, and searchable assignee picker (e1f1af2)
- fix(projets): show only name and email in assignee picker and clean up dialog controllers (958b1b9)
- feat(projets): compact desktop UI, centered task modal, draggable/resizable columns, and searchable assignee picker (13b9eb9)
- fix(projets): resolve openTaskFromLink merge conflict and make ProJets UI compact and data-dense (f78d79d)
- feat(projets): add custom field editors, checklists, attachments, and activity history to task detail panel (82cfbc1)
- fix(projets): use FilePicker.pickFiles for file_picker 13 compatibility (6c3e8bb)
- feat(projets): complete Round 1 daily-use workflow, records, attachments, and activity history (a2f9f90)
- ProJets: personal saved views, comments locked to their task, notification deep links (539842b)
- feat(projets): add folders, board view, task detail panel, and org-scoped comments/notifications (da9b128)
- ProJets: one workspace per organization, tied to the TCU Crew organization (c9d95a1)
- feat(projets): add multi-tenant ProJets foundations and desktop tab (a29e981)
- release_mac.sh: accept the base64 GitHub-secret key format (cc2cdcc)
- release_mac.sh: ignore the Podfile.lock the build rewrites in the clean-tree check (ad3cba7)
- release_mac.sh: resolve the key path before changing directory (68aa15d)
- release_mac.sh: create the release if missing; Release workflow accepts an existing release lacking the ticked platforms (4296df1)
- Cut Actions minutes: CI on PRs/manual only, per-platform release ticks, local Mac release script (491e166)
- Drop unused tables clickup_list_watchers and app_categories (7bb5a97)
- Fix mobile layout overflows and reclaim vertical space in staff profile and reimbursement detail views (7fb5326)
- Scale admin reimbursement project views for large project catalogs (82f9b7d)
- Align mobile admin experience with desktop and resolve narrow-screen layout issues (beb678b)
- Align mobile admin panel with desktop apps hub (029528c)
- Clean up mobile shell navigation and add reimbursement project catalog (f771baf)
- Re-date dismiss-job migration so it sorts after the already-applied leave migration (9ea97c9)
- Redesign reimbursement selection bar and Review & File modal (fefc3af)
- Monitoring: Dismiss button for stuck Zoho sync jobs (cc275f4)
- Add hotfix release workflow skipping checks with selectable platforms (2073396)
- Redesign user reimbursement detail modal and fix attachment zoom clipping (910ff96)
- Update detail-dialog tests for the redesigned claim dialog (5bb58ac)
- Filing no longer emails the zip to accounts (b5b07a9)
- Reload reimbursement categories each time a claim screen opens (a27dc0c)
- Redesign ReimbursementDetailDialog with inline previews and safer delete (ef5c9a2)
- Redesign reimbursement modals and unify app-wide dropdown theming (804a84b)
- Redesign New Reimbursement modal for readability and faster entry (7f6f97a)
- Render Update Available prompt with Markdown ReleaseNotesDialog (5241c7b)

</details>

## v6.9.10 - 2026-12-17

### New

* **Zoho Books Integration for Reimbursements**: Added full v3 workflow support, including automated bill creation, payment polling, OAuth token management, webhooks, and vendor-matching safeguards.
* **Admin Launcher Hub**: Redesigned the Admin Control Center into a full-screen app-launcher hub with standardized back-button navigation and Escape key support across all admin tools.
* **Admin Monitoring Suite**: Added a dedicated monitoring workspace for system health, server logs with pinned filters, job retries, and update/restart controls.
* **Nightly Drive Backups**: Replaced legacy GitHub workflows with automated nightly database backups to Google Drive, managed via a new Admin Backups card.

### Improved

* **One-Step Reimbursement Approvals**: Admins can now edit, categorize, and approve claims in a single action within a redesigned review modal.
* **Notifications & Date Selection**: Redesigned notifications for cleaner, human-readable leave titles and dates, and replaced manual typing in date range inputs with calendar date pickers.
* **P2P File Transfer Performance**: Coalesced disk writes for P2P uploads, canonicalized transfer keys, and accelerated database reads for activity events.
* **VPS Deployment Resilience**: Updated `setup-vps.sh` to preserve existing unmanaged environment settings (like Zoho variables) on script re-runs.

### Fixed

* **Windows LAN Transfers**: Resolved Windows white-screen crashes and Quick Save path failures when receiving file offers over the LAN.
* **Reimbursement Attachments & Checks**: Fixed Google Drive attachment downloads in review modals, resolved bulk/single approval check logic, and fixed missing-receipt alert messages.
* **Inline Leave Validation**: Leave request validation errors now render inline within the modal.
* **Backup Service Resiliency**: Fixed an issue where invalid backup settings would halt the entire backup daemon.

<details><summary>Full commit list</summary>

- Update version to 6.9.10+52 (52cd48d)
- Simplify notification panel and format leave notifications cleanly (13aeb91)
- Make leave notification titles and dates human-readable (d9ff37b)
- Show leave request validation errors inline inside the modal (25c7fd6)
- Use calendar date pickers instead of manual typing in DateRangeInput (e372abb)
- Align Admin Monitoring view with new design language and pin log filters (4da646f)
- Make Admin apps true full-screen routes with standard back and Escape navigation (ba4db68)
- Make all Admin apps true full-screen routes and align Monitoring with the new design (1246677)
- Make all desktop Admin apps true full-screen routes with standardized ShadBackButton and align Monitoring UI (db788af)
- Push all desktop Admin apps as true full-screen routes (450dc1d)
- Align Admin Monitoring view with the redesigned Admin design language (19a1f55)
- Add admin Monitoring tab: health, logs, job retry, restart/update (e74cccc)
- Remove "Opens in full screen" label from Admin hub (268c8d5)
- zoho: only reuse a vendor contact whose email matches exactly (735deb7)
- setup-vps.sh: keep settings it does not manage (Zoho, hand-added) on re-run (42372cc)
- Redesign Admin Control Center as an app-launcher hub and make Reimbursements full-screen (52b1b29)
- Convert Admin Control Center into an app-launcher hub with full-screen workspaces (6935828)
- Redesign admin reimbursement review modal and fix Drive attachment downloads (35843a1)
- Retire the GitHub database backup workflows (6bf7c1b)
- Backups: a bad backup setting no longer stops the whole service (282bb84)
- Let admins edit, categorize and approve a filed claim in one step (e821750)
- Move the backup_runs migration after the live activity_events one (d00d241)
- Add nightly Drive backups to tcu-backend with an admin Backups card (8c05274)
- Speed up activity_events reads and trim Realtime publication (ab54d4c)
- Coalesce P2P upload disk writes and canonicalize transfer file keys (687ed1c)
- Fix Windows white screen and Quick Save path failures for LAN file offers (0607546)
- Fix Windows white-screen bug and optimize LAN file transfers and UI (fcd0f78)
- fix(reimbursements-zoho): address review findings on bill voiding and partial payments (8613372)
- docs(reimbursements): document v3 approvals, Zoho Books setup, and help topics (5fd8a2a)
- feat(zoho): add org-switch safeguard RPC, backend startup check, and spec (562d4fc)
- chore(android): ignore .kotlin/ directory (7c52488)
- fix(reimbursements): fix bulk/single approve checks and missing-receipt message (84505b7)
- feat(reimbursements): implement v3 approvals and Zoho Books integration UI (4d85768)
- fix(backend): isolate poller errors, persist daily tasks, dedupe attachments (1f2c382)
- docs(backend): document Zoho Books env vars and webhook route (d4c9725)
- feat(backend): add Zoho reimbursements worker, payment poller, webhook, and wiring (2ff8178)
- feat(backend): add Zoho OAuth token source, Books v3 client, and Supabase bindings (3613529)
- db(reimbursements-zoho): add partial payment, external void, and resend RPCs (235ad90)
- test(reimbursements-zoho): cover Phase 1 fixes in PGlite security tests (0166a2b)
- db(reimbursements-zoho): Phase 1 fixes for live-app compatibility, bill numbering, orphan handling, and payments (4b71a89)
- test(reimbursements-zoho): Phase 1 PGlite security and lifecycle tests (4412715)
- db(reimbursements-zoho): Phase 1 migration and schema mirror (c4b828c)
- docs: add spec for reimbursements v3 (Zoho Books bills + approvals) (58a904d)

</details>

## v6.3.10 - 2026-12-08

### New

* **Progressive Web App Support:** TCU Crew can now run as an installable web app (including iPhone home screen support) with Web Push notifications.
* **Admin Reimbursement Exports & Filtering:** Filter claims by date range, export selected claims, include Google Drive links in CSV exports, and download claims with attachments as a ZIP file.
* **Android Remote Wake on Force Update:** Force updates triggered by admins now send FCM notifications to wake closed Android devices.
* **Draft Reimbursement Summary:** Added a draft summary card to track unsubmitted reimbursements.

### Improved

* **Admin Control Center Redesign:** Reorganized top-level navigation, header, Staff view, and Staff crew grid, while compacting vertical header space.
* **Admin Reimbursements View:** Streamlined claim management with collapsible and grouped claim views.
* **Leave & Shift Dispute UI:** Replaced manual time input with a clock picker for shift dispute time selection, polished the overall layout, and added a "Clear All" button to the notification popover.
* **Reimbursement Attachment UX:** Upgraded attachment picker workflows across mobile and desktop.
* **Desktop Title Bar:** Maintained desktop title bar visibility across all application routes.
* **App Quotes:** Added new motivational and clock-out quotes.
* **App Updater:** Removed the beta updater channel.

### Fixed

* Corrected app metadata issues in the Windows installer.

<details><summary>Full commit list</summary>

- Fix Windows installer app metadata and update reimbursement summary tests (6107aaf)
- Update version to 6.3.10+51 (177e0cd)
- fix(web): let tcu-web start; turn on web push (95637b4)
- feat(web): run TCU Crew as an installable web app (iPhone home screen) (d78eb18)
- Redesign Admin Control Center layout, Staff view, and top-level navigation (3db9286)
- feat(updater): wake closed Android devices on force update and drop beta channel (de72e46)
- Redesign Admin Control Center header and Staff crew grid (cdc3497)
- feat(updater): wake closed Android devices on admin force-update via FCM (5fd4f06)
- Admin reimbursements: Drive links in CSV, export with files (ZIP) (d01739a)
- Add new motivational and clock-out quotes (b7d5694)
- Use clock picker for shift dispute time selection (143ec2b)
- Polish Leave & Dispute UI and add Clear All to notification popover (3a73441)
- Keep desktop title bar visible across routes and add draft reimbursement summary card (fe19465)
- Improve reimbursement attachment picker UX across desktop and mobile (7b5ad72)
- Reorganize admin reimbursements layout with grouped and collapsible views (f9e6c06)
- Compact admin dashboard header to reclaim vertical space (828241d)
- Admin reimbursements: export ticked claims, filter by date range (971e47a)

</details>

## v6.2.1 - 2026-12-05

### New
* **Reimbursements v2**: Implemented the full Reimbursements v2 feature set, including a redesigned database schema, backend RPCs, automated security tests, and data layer sync services.
* **Employee Reimbursements UI**: Added a new employee interface for filing and tracking reimbursement requests.
* **Admin Reimbursements Management**: Added a dedicated Reimbursements tab in the Admin dashboard for reviewing and managing crew requests.

### Fixed
* **Multi-Device Clock-In**: Fixed an issue where clocking in from a second device could result in lost hours.
* **Draft Edits with Stale IDs**: Resolved a database issue to allow editing drafts when an `employee_id` is stale.
* **Database Drift**: Aligned shift table permission grants with the live environment to fix DB drift check failures.
* **Reimbursements Edge Cases**: Addressed Phase 2 review findings, fixing filing race conditions, migration bugs, and code generation issues.

### Improvements
* **CI & Android Builds**: Updated Android release builds to JDK 21, pinned Flutter 3.50 compatibility fixes, and capped Gradle memory with timeouts to prevent build hangs.
* **Dependencies**: Upgraded `window_manager` and `tray_manager` for compatibility with Dart 3.14.
* **Documentation**: Updated and corrected Reimbursements v2 specifications, filing workflows, and administrative docs.

<details><summary>Full commit list</summary>

- CI: use JDK 21 for Android release builds (2c2f3f0)
- Cap Gradle memory and add a timeout for CI Android builds (c72440c)
- Fix Android release build for Flutter 3.50; pin Flutter version (568cc03)
- Bump version from 6.1.0 to 6.2.1 (7eb5feb)
- Align shift table grants with live to fix db-drift check (cd18033)
- docs(reimbursements): correct filing order and stale names in v2 docs (31de5f5)
- chore(reimbursements): finalize Reimbursements v2 docs and admin updates (3611048)
- Implement Phase 4 admin Reimbursements tab (de73769)
- Implement Phase 3 employee reimbursements UI and tracking (1b2a5ea)
- build(deps): upgrade window_manager and tray_manager for Dart 3.14 compatibility (86e45ab)
- fix(reimbursements): address Phase 2 review findings (codegen, filing race, migration, tests) (2fa32aa)
- Implement Reimbursements v2 app data layer (Phase 2) (e045bca)
- fix(db): let draft edits through with a stale employee_id; no legacy drafts (d9ca043)
- feat(db): add Reimbursements v2 schema, RPCs, and security tests (57ea260)
- Add Reimbursements v2 spec (shared tracker + admin manager) (a0cb22a)
- Fix lost hours when clocking in on a second device (53478d5)

</details>

## v6.1.0 - 2026-11-04

### New
* **Push Notifications:** Integrated FCM push notification delivery, support for background/closed app notifications, and desktop client handling.
* **Dedicated Go Backend:** Restored and expanded `tcu-backend` to handle ClickUp webhook ingestion, push event fan-out, and task queues.
* **LAN TLS Security:** Added encrypted local area network communication with certificate pinning.
* **VPS Deployment Scripting:** Added single-script VPS bootstrapping (`setup-vps.sh`), HTTPS via Caddy reverse proxy, container hardening, and systemd auto-update timers.

### Improved
* **Admin MCP:** Redesigned layout with full-screen support, a responsive grid, and updated security and device cards.
* **LAN P2P File Sharing:** Upgraded peer-to-peer transfers with resume support, file verification, improved accounting, and removed bearer auth requirements.
* **Storage & Encryption:** Switched database crypto to `pointycastle 4` (AES-CBC) and moved reimbursement file storage to the app-support directory to prevent Windows Defender Controlled Folder Access blocks.
* **Help & Documentation:** Added help content for Settings tabs and MCP cards; updated VPS and Firebase setup guides.
* **Dependency Upgrades:** Updated key dependencies including `window_manager` (0.6), `tray_manager` (0.8), and `google_fonts` (9).

### Fixed
* **Overnight Push Notifications:** Fixed an issue where notifications stopped arriving if the app was left running overnight.
* **Statistics Accuracy:** Resolved missing weeks in breakdown dialogs, standard clock-in averaging rules, and day-based window calculations.
* **ClickUp Webhook Setup:** Reordered ClickUp initialization so webhooks register last after setup completes.
* **API Security & Privacy:** Enabled Supabase JWT validation and hid version information on public health/ping endpoints.
* **CI Quality Job:** Installed required GTK/X11 headers before running Linux test suites.

<details><summary>Full commit list</summary>

- Revert firebase_core/firebase_messaging to the 4.x/16.x majors (29d8e7b)
- Release: install GTK/X11 headers before tests in the quality job (f865832)
- Version 6.1.0 (94279c2)
- Drop `encrypt` for pointycastle AES-CBC; upgrade pointycastle 4 (83420c3)
- Upgrade window_manager 0.6, tray_manager 0.8, google_fonts 9 (8a7a63b)
- Update dependencies to latest compatible versions (bf846d9)
- Restore the DatabaseService import in push_service.dart (c0dc73c)
- help: cover Settings tabs and the newer MCP cards (0cadaf6)
- Version 6.0.0 (73ae39a)
- Show a notification when a push arrives and the app is closed (880c83e)
- Push notifications: database, sender, fan-out and the Flutter client (dd44abd)
- add google json for Firebase functions (2218b3c)
- Document the Firebase setup; stop service account keys reaching git (79c0194)
- docs: refresh owner, user and backlog docs for 5.5.1 state (a0f9728)
- Verify Supabase JWTs; stop the public ping reporting its version (0cecc26)
- Reorder the ClickUp setup so the webhook is registered last (27b2788)
- Fix notifications not arriving in an app left running overnight (#11) (91bcc33)
- Store reimbursement files in app-support dir to avoid Defender Controlled Folder Access (5.5.1) (e0cd15a)
- Detect a foreign web server correctly; distinguish no-route from no-DNS (c3934e5)
- Support an existing reverse proxy instead of always starting our own Caddy (68c66a2)
- Give the containers real DNS resolvers (5164e55)
- Ship setup-vps.sh inside the image so the VPS can bootstrap from a token (509b11d)
- Do not assume sudo exists in setup-vps.sh (87d4342)
- Harden the container; fix auto-updates failing silently for a private image (50c69b3)
- Replace Watchtower with a systemd timer; one script for the whole VPS setup (613a8b0)
- Put Caddy in front of tcu-backend for HTTPS; replace the bundle scripts (ab4af9f)
- Restore tcu-backend and move ClickUp webhook ingestion to it (b969bb1)
- LAN TLS with certificate pinning; version 5.5.0 (dad3ea3)
- LAN P2P: fix transfer accounting, add resume/verification, drop bearer auth (c0e0b86)
- Stats accuracy: fix lost weeks in breakdown dialogs, one avg clock-in rule, day-based windows (5.4.1) (8faa712)
- Admin MCP: full-screen layout, device cards, responsive grid (107637c)

</details>

## v5.4.0 - 2026-10-10

### New
* **In-App Help:** Added a built-in help section and updated documentation covering app workflows, attendance policies, and system setup.
* **Safe Sign-Out Flow:** Added safeguards to prevent data loss by checking for unsynced offline data before allowing sign-out.
* **Activity Privacy Controls:** Added settings for personal device monitoring, personal-title filtering, and privacy retention rules.
* **Admin Storage Card:** Added an admin dashboard component to view current storage usage.
* **Database Management & Backups:** Migrated to a database-as-code workflow with schema migration checks, automated nightly encrypted database backups, and monthly Google Drive backup workflows.

### Improved
* **Automated Release Pipeline:** Updated release workflows so pushing to main automatically deploys database changes, builds the app, and publishes releases.
* **Shift & Attendance Tracking:** Upgraded shift handling with server heartbeats, auto-close logic, manual clock-out evidence prompts, and long-shift checks.
* **Dashboard & App Performance:** Added a shared minute-tick provider for synchronized time displays, offloaded heavy tasks (large backup decoding and attachment zipping) from the UI thread, and paused polling when the app is obscured.
* **Codebase Cleanup:** Removed the legacy Go backend service, dead connectivity services, and unused search/sharing methods.

### Fixed
* Corrected leave request status logic so user cancellations do not overwrite prior admin decisions.
* Ensured offline leave and dispute changes are retained during sync operations.
* Updated open shift calculations to track active shifts as ongoing instead of defaulting to 8-hour estimates.
* Fixed desktop window focus routing when navigating to specific views.

<details><summary>Full commit list</summary>

- Release: one click on main creates the tag, deploys the DB, builds and publishes (46b0440)
- Release: publish also requires the database step to pass; doc fixes (72a582e)
- Help: late cut-off is an admin setting; nightly job comment (c794731)
- docs: refresh README, add how-it-works, owner setup and release guides; update database, backlog, audit and context docs (2ac2e66)
- Release runs the database step first; DB deploy becomes reusable (8d74ef6)
- Phase 7 review fixes (9271088)
- Monthly Drive backup workflow, docs, specs, version 5.4.0 (0676f74)
- Shared minuteTickProvider for clock, dashboard, hours and presence (fadd590)
- Board expiry at render time; admin live poll 60s only while visible and focused (5e79526)
- MCP Storage card and admin_storage_usage() RPC (2755eb0)
- Remove backend/ Go service and its workflows (76f3eb0)
- Dashboard: refresh time-based content once a minute (a702665)
- RepaintBoundary around board ticker (66f4e9a)
- Zip reimbursement attachments and decode large backups off the UI isolate (bc8270b)
- Remove unreferenced ClickUp/search/sharing methods (60e6798)
- Narrow shell/dashboard watches, debounce admin realtime reloads, remove dead ConnectivityService (3a5d6de)
- Isolate dashboard clock into LiveClock, consolidate formatting helpers (a185632)
- Version 5.3.1 (6630200)
- Phase 6: data integrity and attendance policy (5.3.0) (9640595)
- Version 5.2.0 (Phase 4 in-app Help and fixes, Phase 5 activity privacy) (412d4dd)
- Phase 5: activity privacy (personal devices, personal-title filter, retention) (e54f00a)
- docs: Phase 5 spec (activity monitoring, personal devices, retention) (e495fc8)
- Leave cancel: don't show 'cancelled' when an admin decided it first (b8566f9)
- Phase 4: in-app Help, plus leave/dispute fixes found while writing it (5ddb597)
- style: dart format the files Phase 4 touches (no code change) (4e2e8a4)
- docs: Phase 3 live; owner guide for the DB workflows; backlog updated (0721376)
- Phase 3B: live schema as readable files, baseline migration, real-schema tests (5.0.1) (da39a6c)
- Phase 3: workflows connect with SUPABASE_DB_URL only; deploy is manual (6bab0db)
- Phase 3: nightly encrypted database backup; version 5.0.0 (155360b)
- Phase 3A: database-as-code pipeline (baseline, deploy, drift) and legacy SQL freeze (5ba4324)
- docs(backlog): phases 1-2 built and merged, awaiting owner testing (bde52ea)
- Phase 2 review fixes: safe automatic sign-out, no double sends, owned outboxes (0b75c2e)
- Phase 2: manual test checklist for safe sign-out (907531b)
- Phase 2: safe sign-out that never loses unsynced data (251f430)
- docs(spec): phase 2 safe sign-out design (9959a84)
- chore(supabase): ready-to-paste Phase 1 SQL file (de95559)
- docs: checklist scenario 8 moves activity back too, matches the adopted reason (0373571)
- Phase 1 (app): pull from the cloud when the server refuses a heartbeat (dc6acd6)
- Phase 1 follow-up (database): a manual close after an auto-close keeps its reason (9f40c80)
- docs: Phase 1 manual test checklist for the owner (364589a)
- Phase 1 item 4b: route existing show/focus calls through WindowFocus (8aa020b)
- Phase 1 fixes (app): auto clock-outs survive consolidation; own shift history label (43cf11d)
- Phase 1 fixes (app): manual clock-out evidence, conditional closes, persisted prompts (0173132)
- Phase 1 follow-up (database): server close events, auto-close counts on day summaries (f5d2b08)
- Phase 1 fix S2: count any open shift as ongoing, never as a guessed 8h (c21028d)
- test: recovery without evidence now closes at clock-in (Phase 1 rule) (bea73dc)
- WIP Phase 1 (app): unfinished builder work, saved after interruption (027f29b)
- Phase 1 (database): polish - tombstone check for admins, empty device id, employee_id merge (c44d4ec)
- Phase 1 (database): scope auto-close evidence, tombstones, atomic consolidation (4a1bcd5)
- Phase 1 (database): review fixes - old-app evidence, consolidation, notifications (aa54bd0)
- Phase 1 (database): heartbeat, end_reason, shift_events, server auto-close (daf5824)
- docs(spec): long-shift check at 8h; define bring-to-front behaviour (97a1e41)
- docs(spec): phase 1 forgot-to-clock-out design (3acc35a)
- docs(backlog): organize work into phases (1ad2667)
- docs: add BACKLOG.md with agreed priorities and decisions (f96fb3b)
- fix: keep offline leave/dispute changes, scope shift sync to owner; add audit report (e602749)

</details>

## v3.40.0 - 2026-10-01

### New
* Added minisign signature verification for app updates prior to installation.
* Implemented per-device key signing for LAN P2P requests.
* Introduced a server-side shift integrity guard and database audit logging.
* Added a device registry service for tracking connected devices.

### Improved
* Migrated the Android build setup and Gradle wrapper to Gradle 9 and AGP 9 DSL compatibility.
* Updated CI workflows to delete run artifacts after publishing and restructured release pipelines.

### Fixed
* Made database security policies (`policies.sql`) safe to re-run.

<details><summary>Full commit list</summary>

- ci(release): delete run artifacts after publishing (da10099)
- ci: update android build setup in release workflows for gradle 9 compatibility (dd28614)
- fix(db): make policies.sql safe to re-run (7bcf2ca)
- chore: bump version to 3.40.0 (5ab7b34)
- feat(updater): verify minisign signature before installing (e112129)
- feat(lan): sign LAN P2P requests with per-device keys (21fecc0)
- feat(db): server-side shift integrity guard (12a10ef)
- build(android): migrate app Gradle script to AGP 9 DSL (6de30f6)
- feat: harden DB/LAN security, add audit log, device registry, CI and tests (db8392c)
- build(android): upgrade gradle wrapper to 9.1.0 for AGP 9.0.1 compatibility (8ab774c)

</details>

## v3.27.16 - 2026-09-13

### Fixed

* Removed dead code in the admin employee profile page that was causing Flutter analyze checks to fail in CI.

<details><summary>Full commit list</summary>

- ci(release): use cheapest Gemini Flash model first for release notes (e3d301b)
- fix(admin): remove dead code failing CI's flutter analyze (c2a6114)

</details>

## v3.22.12 - 2026-09-03

### Fixed

* **Reimbursements:** Re-sync the backup every time the reimbursements screen is opened to ensure data stays up to date.

### Improved

* **Code Quality & CI:** Updated analysis options, Gradle properties, and GitHub Actions release workflows.

<details><summary>Full commit list</summary>

- fix(reimbursements): re-sync backup on every screen open; bump to v3.22.12 (7f6d34e)

</details>

## v.3.22.8 - 2026-08-19

### New
* **ClickUp Comment Management:** Full comment lifecycle support—including editing, deleting, assigning, and threaded replies—along with webhook notifications for comment assignees and List watchers.
* **Company Holiday Declarations:** Admins can now declare official company holidays that apply effects across attendance calculations.
* **Admin Tools & Version Tracking:** Added app version tracking, force clock-out capabilities for admins, and cleanup of update triggers.
* **Chat Composer Shortcut:** Pressing `Shift+Enter` in the chat composer now inserts a newline.

### Improved
* **ClickUp Task Header:** Condensed the ClickUp task detail header into a single, streamlined row.
* **Dependencies:** Updated project dependencies and removed unused packages.

### Fixed
* **Data Syncing:** Resolved an issue where cloud-closed shifts and personal tasks could get stuck in a sync loop.
* **CI Build Runner:** Fixed Windows release workflow by removing reliance on Chocolatey for `minisign`.

<details><summary>Full commit list</summary>

- fix(ci): stop relying on chocolatey for minisign on Windows runner (89e3819)
- feat(clickup): notify comment assignee and List watchers via webhook (2188fd6)
- feat(clickup): full comment lifecycle — edit, delete, assign, threaded replies UX (ccac3c3)
- refactor(clickup): condense task detail header into a single lean row (3445e47)
- fix(sync): stop cloud-closed shifts and personal tasks getting stuck; feat(admin): version tracking, force clock-out, update trigger cleanup (35abc9c)
- feat(admin): add company holiday declaration with attendance-wide effects (32a75e4)
- chore(deps): update dependencies, remove unused; feat(comms): Shift+Enter newline in chat composer (d9cc1db)

</details>

## v3.22.1 - 2026-08-12

### New

* **Expense Filing & Reimbursements:** Added expense filing functionality with local-first sync, along with a reimbursements summary card on user profiles.
* **Leave & Dispute Management:** Introduced a dedicated leave/dispute manager and consolidated dispute UI tools.
* **Chat Message Replies & Reactions:** Added support for message replies, message reactions, and an alert chime for incoming messages.
* **File Handling Improvements:** Chat files can now auto-open after download, be revealed in the system file explorer, and display in scrollable lists.

### Fixed

* **Authentication:** Prevented forced user sign-outs during temporary Google token refresh failures.
* **Comms & File Transfers:** Resolved an issue where desktop reaction pickers failed to open, fixed silent timeouts during large LAN file transfers, and made plain-text URLs clickable in chat and ClickUp comments.
* **Reimbursements:** Deleting a reimbursement entry now automatically deletes its corresponding Google Drive attachments.
* **Dashboard & UI:** Fixed visibility bugs on the dashboard clock button, corrected the "Reimbursements" shortcut tile label pluralization, and adjusted top navigation and chat header heights.
* **ClickUp Webhooks:** Repaired suspended ClickUp webhooks and added webhook recreation and health-status tooling.

### Improved

* **Dashboard Analytics:** Standardized dashboard statistics using a shared attendance utility and added collapsible breakdown views.
* **Chat Layout:** Enhanced chat UI with dynamic message bubble sizing, tighter message spacing, and improved visual gaps when switching senders.

<details><summary>Full commit list</summary>

- refactor(dashboard): route stats through shared attendance utility, add collapsible breakdowns (0656f81)
- feat(leave-dispute): add leave/dispute manager and consolidate dispute UI (f658409)
- fix(reimbursements): delete Drive attachment files when an entry is deleted (ca6acba)
- fix(dashboard): pluralize "Reimbursement" shortcut tile label (2f277a2)
- fix(dashboard): fix clock button visibility bugs (0ddde95)
- fix(ui): shrink top nav and chat header height (3a024f1)
- fix(comms): dynamic bubble sizing, tighter spacing, sender-switch gaps (25f517a)
- feat(fix(comms): fix dead reaction picker, add message replies): Reaction picker was silently doing nothing on desktop: the gutter icon's handler read a stray `_activeLanPeer` field that was declared but never assigned anywhere in the file, so it was always null and the picker bailed before ever opening. Reply's gutter icon worked fine since setReplyTarget doesn't need a peer. Fixed by wiring through the real `peer` (commsState.activePeer!) already used everywhere else in the view, and deleted the dead field. (a2fd062)
- feat(comms): add message reactions and incoming-alert chime (e48bd26)
- feat(comms): auto-open downloads, reveal files in explorer, scrollable list (b28052a)
- fix(comms): fix large LAN file transfers timing out and failing silently (914da9e)
- fix(links): make plain-text URLs clickable in chat and ClickUp comments (4161083)
- feat(profile): add reimbursements summary card, clean up header (2030f0a)
- feat(reimbursements): add expense filing feature with local-first sync (fab8e45)
- fix(clickup): repair suspended webhook, add recreate + health-status tooling (09c454f)
- fix(auth): stop forced sign-out on transient Google token refresh failure (329210e)

</details>

## v3.20.7 - 2026-08-10

### New
* **Chat Content Search:** Universal search now includes chat message content.
* **Cross-Device Chat Sync & Backups:** Added chat history syncing over LAN and Google Drive, unified manual and automatic backup triggers, and added an app-close safety net that backs up data before quitting.
* **File Sharing Capabilities:** Introduced drag-and-drop multi-file attachments and a new visual file-offer dialog.
* **Attendance & Leave Features:** Added a "clocked-in-since" status indicator and a custom DD/MM/YYYY date range input for leave and WFH request dialogs.

### Improved
* **Chat & File Transfers:** Made P2P chat bubble text selectable with high-contrast highlights, labeled transfer speeds with explicit upload/download directions, and automatically brought the app to the foreground on incoming file offers.
* **UI & Indicators:** Added LAN/relay status coloring to the Team Online card, adjusted the Comms sidebar indicator layout, and refined leave-type dropdown styling.

### Fixed
* **App Close & Shutdown:** Forced immediate process exit on window close to eliminate shutdown hangs on Windows, and ensured activity-tracking data syncs during the app-close backup window.
* **Database Migration:** Renamed the local database file to `tcu_crew.db` with automatic legacy data migration.
* **Chat Sync & History:** Resolved duplicate chat history entries, false "delivered" statuses, data loss during background syncs, and file-offer handshake retries on transient connection failures.
* **Authentication & Settings:** Fixed force-sign-out issues on Android by dropping expired Google scopes, and repaired update-checker feedback in settings.
* **Integrations & Aggregation:** Deduped monthly shift totals by calendar day and resolved missing email addresses for ClickUp task watchers using team profiles.

<details><summary>Full commit list</summary>

- fix(settings): repair update-checker feedback + per-platform release tags (0463a75)
- feat(search): wire chat message content into universal search (0c5b613)
- fix(comms): sync activity-tracking data during app-close backup window (dddcb58)
- fix(db): rename local database file to tcu_crew.db with legacy migration (73d36ed)
- [feat(comms): app-close safety net now hides-and-backs-up before quitting] (2daaec7)
- [feat(comms): unify settings and chat backup triggers and manual backup button] (64c241e)
- fix(comms): correct history dupes, false-delivered status, and sync data loss (64b0c93)
- feat(comms): app-close safety, two-tier Drive backup, foreground sync fix (3159eb8)
- fix(comms): correct history dupes, false-delivered status, and sync data loss (792e983)
- feat(comms): cross-device chat history sync (LAN + Drive backup) (762fdb8)
- fix(comms): retry file-offer handshake on transient connection failure (2761f6d)
- fix(comms): match app dialog design language for incoming file offers (e52bf5a)
- feat(comms): visual file-offer dialog + drag-and-drop multi-file attachments (1914902)
- fix(comms): foreground app on incoming LAN file offer (2ef10ad)
- fix(comms): label transfer speed with upload/download direction (7e49c9c)
- chore: remove dead Google Chat/Tasks code, rename google_chat_service.dart to google_directory_service.dart, dedupe docs (6a3f22b)
- feat: add clocked-in-since status and consolidate attendance/presence math into shared calculations (f10b35f)
- feat: replace built-in date range picker with a custom cursor-aware DD/MM/YYYY input for the leave/WFH dialog (fb5be80)
- fix: give leave-type dropdown items explicit theme styling and default date range to "Select range" placeholder (9750133)
- feat: add date range picker to leave/WFH request dialog on desktop and mobile (9acde2c)
- fix: force process exit after window close instead of waiting for background timers/sockets to drain (fixes slow close on Windows) (01aed45)
- fix: use high-contrast, bubble-aware selection highlight for chat text instead of the theme's low-opacity default (a38f3df)
- make LAN P2P chat bubble text selectable (was only fixed on the unused Google Chat bubble path) (364b605)
- add LAN/relay presence coloring to Team Online card and move Comms sidebar indicator to the right (1ec2895)
- fix: dedupe monthly shift totals by calendar day and log silent consolidation-purge failures (277d4f4)
- fix: [resolve watcher emails via team members when ClickUp's watcher objects omit email] (6ca4a37)
- fix: stop force-signing users out on Android by dropping stale Google Chat scopes and no longer treating expired-token responses as scope failures (b23eb62)

</details>

## v3.17.8 - 2026-08-05

### New
* **Full-Screen Clock-In Gate:** Added a full-screen gate interface active until clocking in, featuring a pinned sign-out avatar and editable, randomized attributed quotes.
* **Universal Search Bar:** Introduced a universal search bar across the application.
* **Private Personal Task Manager:** Replaced the Google Tasks integration with a built-in, private personal task manager.
* **Chat Cloud Relay & Presence:** Added a Supabase cloud-relay fallback for sending chat messages off-LAN, alongside three-state presence indicators (LAN, relay, offline) in the Comms roster and chat headers.
* **macOS DMG Installer Styling:** Updated and styled the macOS DMG installer package.

### Improved
* **ClickUp Sync & Live Updates:** Enhanced ClickUp synchronization to handle partial failures gracefully and added webhook-driven live updates.
* **Crew Profile Dialog:** Reworked and updated the crew profile dialog and views.
* **Task Management UI:** Streamlined personal task controls by replacing text buttons with calendar and task completion icons, and improved task card icon alignments.
* **Elapsed Time Formatting:** Formatted elapsed shift hours as `XXh YYm` instead of the ambiguous `HH:MM`.

### Fixed
* **Dashboard & Overlay Graphics:** Resolved lingering clock-in button and avatar overlays when leaving the dashboard tab, and corrected layout lines on the Clock-In Gate.
* **Shift & Attendance Data:** Fixed attendance data corruption, centralized stats calculations, cleared stale clock-out states after break re-clock-ins, and ensured local shift caches are purged after dispute/consolidation updates.
* **Search & Task Sync:** Fixed search and task synchronization bugs.

<details><summary>Full commit list</summary>

- fix: clear stale clock-in button/avatar overlay rect when leaving dashboard tab (fddaa79)
- feat: correct search/task-sync bugs, rework crew profile dialog (85e5a5d)
- major functionality changes and fixes to universal search bar (6c17545)
- feat: universal search bar (46cd8ea)
- fix: task card icon aligments (23d78dd)
- remove clear completed text and replace with icon for personal tasks (c00a8f3)
- replace Set/Change text button with edit calendar icon (9b91db4)
- feat: replace Google Tasks with private Personal Task Manager (42b75a5)
- feat: add attributed quotes to Clock-In Gate rotation (dc1169e)
- feat: style the macOS DMG installer with create-dmg (c945355)
- feat: pin a sign-out-only avatar on the Clock-In Gate (662b7eb)
- fix: wrap Clock-In Gate content in Material to fix debug yellow underline (efd950c)
- feat: add editable, randomized quotes to the Clock-In Gate (77d0286)
- feat: add full-screen Clock-In Gate shown until the user clocks in (8de17f9)
- fix: format elapsed hours as "XXh YYm" instead of ambiguous "HH:MM" (a19b263)
- fix: don't show a stale clock-out when re-clocked-in after a break (a618404)
- fix: [purge stale local shift cache after dispute/consolidation corrections] (faa0b1f)
- fix: [correct attendance data corruption and centralize stats calculation] (84f9519)
- fix: [make ClickUp sync resilient to partial failures and add webhook-driven live updates] (1407911)
- [Add LAN/relay/offline presence status to chat detail header, drop raw IP] (a6a6fbd)
- [Add three-state LAN/relay/offline presence dots to Comms roster] (6391110)
- feat(chat): [Add Supabase cloud-relay fallback for off-LAN chat messages] (3d53f96)
- [Try multiple current Gemini models for release notes with fallback logging] (c76b085)

</details>

## v3.12.23 - 2026-08-04

- [Auto-close Android list-selector bottom sheet after picking a list] (baaa07f)
- [Make Team Online widget refresh live via Realtime instead of a stale one-shot fetch] (3d47986)
- fix: [release-notes generation using a shut-down Gemini model] (aaa2b9b)
- fix: [Use Flutter's reassembleApplication() for theme/accent refresh instead of manual Element walk] (b03d390)
- fix: [theme/accent refresh destroying navigation state] (1f9e11d)
- [Add ability to dismiss finished file transfers from the chat footer] (492017d)
- [Fix unreadable "NO DUE DATE" label in dark mode ClickUp task cards] (2e346bb)
- [Add responsive Appearance picker to Android Settings, collapsed behind a clickable row] (20ca50e)
- [Fix ClickUp tasks flashing then vanishing on dashboard cold start (Android)] (3afde45)
- [Move Settings off Android bottom nav into AppBar shortcut, relocate Sign Out, and replace chat status text with dots] (e94301c)
- [Fix Activity tab not scrolling to latest comment on first open] (ab782d3)
- [Show real profile pictures in Team Online widget] (f6c1c90)
- [Fix ClickUp comment image and YouTube link previews (embed attempt reverted)] (21fe2d7)
- [Open a zoomable viewer with download on ClickUp comment image tap] (15274f2)
- feat: [Render ClickUp comment image attachments via task-level attachment cross-reference] (6a2a239)
- fix: [MCP Danger Zone delete button never enabling and deploy its Edge Function] (c733852)
- [Fix MCP delete-user action popping the wrong navigator route] (9c2580b)
- feat: [Show live throughput on active P2P transfers] (b860135)
- feat: [Replace LAN chat's peer-connection debug panel with profile, tasks, and shared files] (69e2b85)
- chore: [Rename google_comms_* files/classes to comms_* now that Google Chat is gone] (c508196)
- [Sort roster alphabetically, add tap-to-chat, drop Google Chat UI] (c1bac8c)

<details><summary>Full commit list</summary>

- [Auto-close Android list-selector bottom sheet after picking a list] (baaa07f)
- [Make Team Online widget refresh live via Realtime instead of a stale one-shot fetch] (3d47986)
- fix: [release-notes generation using a shut-down Gemini model] (aaa2b9b)
- fix: [Use Flutter's reassembleApplication() for theme/accent refresh instead of manual Element walk] (b03d390)
- fix: [theme/accent refresh destroying navigation state] (1f9e11d)
- [Add ability to dismiss finished file transfers from the chat footer] (492017d)
- [Fix unreadable "NO DUE DATE" label in dark mode ClickUp task cards] (2e346bb)
- [Add responsive Appearance picker to Android Settings, collapsed behind a clickable row] (20ca50e)
- [Fix ClickUp tasks flashing then vanishing on dashboard cold start (Android)] (3afde45)
- [Move Settings off Android bottom nav into AppBar shortcut, relocate Sign Out, and replace chat status text with dots] (e94301c)
- [Fix Activity tab not scrolling to latest comment on first open] (ab782d3)
- [Show real profile pictures in Team Online widget] (f6c1c90)
- [Fix ClickUp comment image and YouTube link previews (embed attempt reverted)] (21fe2d7)
- [Open a zoomable viewer with download on ClickUp comment image tap] (15274f2)
- feat: [Render ClickUp comment image attachments via task-level attachment cross-reference] (6a2a239)
- fix: [MCP Danger Zone delete button never enabling and deploy its Edge Function] (c733852)
- [Fix MCP delete-user action popping the wrong navigator route] (9c2580b)
- feat: [Show live throughput on active P2P transfers] (b860135)
- feat: [Replace LAN chat's peer-connection debug panel with profile, tasks, and shared files] (69e2b85)
- chore: [Rename google_comms_* files/classes to comms_* now that Google Chat is gone] (c508196)
- [Sort roster alphabetically, add tap-to-chat, drop Google Chat UI] (c1bac8c)

</details>

## v3.10.15 - 2026-07-31

- [`Notify ClickUp task watchers and @mentions, not just assignees`] (8f07107)
- [Add periodic 6-hour update check for desktop platforms] (6235b08)
- [Show clock-in status immediately, add subtasks section and hide-done filter to ClickUp tasks] (5edf466)
- [Parallelize ClickUp cache reads on startup to cut Android cold-start delay] (edf6e6c)
- [Sync ClickUp tasks on Android app resume and lock app to portrait orientation] (3f8705a)
- [Add mobile task detail tabs, fix layout bugs, remove custom fields, and clean up profile/back navigation] (6a5b0f4)
- feat: new app icon for android (c8107a2)
- feat: LAN File Transfer (d6f9f4a)
- [Add bottom padding to clear floating nav pill, reorganize dashboard clock-in card, and show friendly Google Tasks network errors] (69c7fdd)
- [Add tabbed My Tasks widget to Android dashboard, fix Google auth sign-out race and token exchange bug] (038274f)
- [Add REQUEST_INSTALL_PACKAGES permission to fix silent APK install failure] (7c583c3)
- [Redesign Android login screen, add Google sign-in timeout, and fix nav pill back/chat-hide behavior] (32c385d)
- [Add focus-aware retry to startup update check instead of single silent attempt] (ac62430)

<details><summary>Full commit list</summary>

- [`Notify ClickUp task watchers and @mentions, not just assignees`] (8f07107)
- [Add periodic 6-hour update check for desktop platforms] (6235b08)
- [Show clock-in status immediately, add subtasks section and hide-done filter to ClickUp tasks] (5edf466)
- [Parallelize ClickUp cache reads on startup to cut Android cold-start delay] (edf6e6c)
- [Sync ClickUp tasks on Android app resume and lock app to portrait orientation] (3f8705a)
- [Add mobile task detail tabs, fix layout bugs, remove custom fields, and clean up profile/back navigation] (6a5b0f4)
- feat: new app icon for android (c8107a2)
- feat: LAN File Transfer (d6f9f4a)
- [Add bottom padding to clear floating nav pill, reorganize dashboard clock-in card, and show friendly Google Tasks network errors] (69c7fdd)
- [Add tabbed My Tasks widget to Android dashboard, fix Google auth sign-out race and token exchange bug] (038274f)
- [Add REQUEST_INSTALL_PACKAGES permission to fix silent APK install failure] (7c583c3)
- [Redesign Android login screen, add Google sign-in timeout, and fix nav pill back/chat-hide behavior] (32c385d)
- [Add focus-aware retry to startup update check instead of single silent attempt] (ac62430)

</details>

## v3.8.20 - 2026-07-29

- [Sign Android release APKs and publish them via the GitHub release pipeline] (ad88912)
- fix(mobile ui): [double headers, notification overflow, appbar seam, stat card sizing] (bc97424)
- [Redesign Android bottom nav as a floating glass pill with droplet-morph animation] (a40fe52)
- [Foreground desktop app and open chat on new LAN message] (d6c1598)
- fix: [LAN self-message fan-out to all online devices] (3a2d8b3)
- fix: [chat auto-scroll to latest message and integrate context-mode for the project] (ea7bc47)
- fix: [LAN self-messaging, cross-device delivery, and employee_id corruption bug] (fd6e849)
- fix: [LAN P2P self-messaging, Android back button, cleartext networking, and match mobile dashboard/calendar styling to desktop] (165095a)
- [Add Android support with LAN P2P multi-device messaging, retheme mobile screens to match desktop, and refresh docs] (55dcabf)
- style: [Redesign MCP editor into themed sub-cards with danger zone last, add table row-count storage overview] (bf0737c)
- [Add per-employee notification clear with confirmation, make MCP editor a full-screen dialog, fix clock-in notification timezone] (09d2fea)
- fix: [approveDispute failing when a day has multiple raw shift rowsleft] (1ed5560)

<details><summary>Full commit list</summary>

- [Sign Android release APKs and publish them via the GitHub release pipeline] (ad88912)
- fix(mobile ui): [double headers, notification overflow, appbar seam, stat card sizing] (bc97424)
- [Redesign Android bottom nav as a floating glass pill with droplet-morph animation] (a40fe52)
- [Foreground desktop app and open chat on new LAN message] (d6c1598)
- fix: [LAN self-message fan-out to all online devices] (3a2d8b3)
- fix: [chat auto-scroll to latest message and integrate context-mode for the project] (ea7bc47)
- fix: [LAN self-messaging, cross-device delivery, and employee_id corruption bug] (fd6e849)
- fix: [LAN P2P self-messaging, Android back button, cleartext networking, and match mobile dashboard/calendar styling to desktop] (165095a)
- [Add Android support with LAN P2P multi-device messaging, retheme mobile screens to match desktop, and refresh docs] (55dcabf)
- style: [Redesign MCP editor into themed sub-cards with danger zone last, add table row-count storage overview] (bf0737c)
- [Add per-employee notification clear with confirmation, make MCP editor a full-screen dialog, fix clock-in notification timezone] (09d2fea)
- fix: [approveDispute failing when a day has multiple raw shift rowsleft] (1ed5560)

</details>

## v3.6.1 - 2026-07-23

- [Add persistent warning dialog before entering the MCP tab] (50ad7f1)
- feat: [Add Master Control Panel: attendance export, employee edit, fleet controls, data cleanup, and destructive admin tools] (d32cbe1)
- style: [Restyle admin approval buttons and group App Sessions by app with detail view] (b5e00aa)
- [Add dispute_locked flag to prevent nightly consolidation from overwriting approved disputes] (0dcdc1f)
- fix: [Punctuality stat not refreshing after dispute approval] (2d098ff)
- add google OAuth reauth guard, google task fixes, calendar hover details, clickup webhook staleness guard (465b781)
- now hovering over calendar dates showcases the daily stats for that particular day (b7b393e)
- add notificaiton reminder for task and add ability to set date and time for tasks (31ef550)
- add richer task/creation and editing (78c835e)
- chore: auto sign out user if google scopes missing (3a764e0)
- feat: integrate google tasks (53edeb7)
- fix: changelog url (7693ec1)
- remove real-time audit toast system (aeddbc9)
- add attendance calendar overhaul, dispute pipeline fixes and daily shift consolidation (7e94599)

<details><summary>Full commit list</summary>

- [Add persistent warning dialog before entering the MCP tab] (50ad7f1)
- feat: [Add Master Control Panel: attendance export, employee edit, fleet controls, data cleanup, and destructive admin tools] (d32cbe1)
- style: [Restyle admin approval buttons and group App Sessions by app with detail view] (b5e00aa)
- [Add dispute_locked flag to prevent nightly consolidation from overwriting approved disputes] (0dcdc1f)
- fix: [Punctuality stat not refreshing after dispute approval] (2d098ff)
- add google OAuth reauth guard, google task fixes, calendar hover details, clickup webhook staleness guard (465b781)
- now hovering over calendar dates showcases the daily stats for that particular day (b7b393e)
- add notificaiton reminder for task and add ability to set date and time for tasks (31ef550)
- add richer task/creation and editing (78c835e)
- chore: auto sign out user if google scopes missing (3a764e0)
- feat: integrate google tasks (53edeb7)
- fix: changelog url (7693ec1)
- remove real-time audit toast system (aeddbc9)
- add attendance calendar overhaul, dispute pipeline fixes and daily shift consolidation (7e94599)

</details>

## v3.3.38 - 2026-07-23

- rework the calendar to handle leaves and disputes properly (05fcbdb)
- perf: explicitly use impeller renderer on mac os (4466aaa)
- fix: auto start on macos (77fb453)
- feat: now able to attach files to click up comments and shows assigned comments from clickup (fd9b080)
- fix: notifications for users if they made changes on clickup (e45689e)
- fix: notification sound on macos (5e9a171)
- optimise clickup taska layout (eda123c)
- feat: added reliable clickup notifications via webhook (f7a1985)
- rearrange the notification UI a bit (7494934)

<details><summary>Full commit list</summary>

- rework the calendar to handle leaves and disputes properly (05fcbdb)
- perf: explicitly use impeller renderer on mac os (4466aaa)
- fix: auto start on macos (77fb453)
- feat: now able to attach files to click up comments and shows assigned comments from clickup (fd9b080)
- fix: notifications for users if they made changes on clickup (e45689e)
- fix: notification sound on macos (5e9a171)
- optimise clickup taska layout (eda123c)
- feat: added reliable clickup notifications via webhook (f7a1985)
- rearrange the notification UI a bit (7494934)

</details>

## v3.3.38 - 2026-07-23

- rework the calendar to handle leaves and disputes properly (05fcbdb)
- perf: explicitly use impeller renderer on mac os (4466aaa)
- fix: auto start on macos (77fb453)
- feat: now able to attach files to click up comments and shows assigned comments from clickup (fd9b080)
- fix: notifications for users if they made changes on clickup (e45689e)
- fix: notification sound on macos (5e9a171)
- optimise clickup taska layout (eda123c)
- feat: added reliable clickup notifications via webhook (f7a1985)
- rearrange the notification UI a bit (7494934)

<details><summary>Full commit list</summary>

- rework the calendar to handle leaves and disputes properly (05fcbdb)
- perf: explicitly use impeller renderer on mac os (4466aaa)
- fix: auto start on macos (77fb453)
- feat: now able to attach files to click up comments and shows assigned comments from clickup (fd9b080)
- fix: notifications for users if they made changes on clickup (e45689e)
- fix: notification sound on macos (5e9a171)
- optimise clickup taska layout (eda123c)
- feat: added reliable clickup notifications via webhook (f7a1985)
- rearrange the notification UI a bit (7494934)

</details>

## v3.3.20 - 2026-07-22

- feat: added notification support (a57d574)
- fix logic and layout change in admin panel (1/2) and update build scripts (ac983aa)
- refactor: split DatabaseService god-class into domain repos (d711ed0)
- refactor: splitoversized files and clean up lint debt (296a59d)
- make changes to admin panel and fix security stuff (c14bb6e)
- style(clickup): rework the UI for clickup and tasks (b19deab)
- feat: show live sync/backup status in dashboard header (5855f61)
- perf: lower ClickUp sync poll interval from 30s to 15s (921b6dc)
- feat: add attachment upload UI for ClickUp tasks (9beb1bf)
- security: prevent non-admin users from self-escalating via profiles.role (36b7a29)

<details><summary>Full commit list</summary>

- feat: added notification support (a57d574)
- fix logic and layout change in admin panel (1/2) and update build scripts (ac983aa)
- refactor: split DatabaseService god-class into domain repos (d711ed0)
- refactor: splitoversized files and clean up lint debt (296a59d)
- make changes to admin panel and fix security stuff (c14bb6e)
- style(clickup): rework the UI for clickup and tasks (b19deab)
- feat: show live sync/backup status in dashboard header (5855f61)
- perf: lower ClickUp sync poll interval from 30s to 15s (921b6dc)
- feat: add attachment upload UI for ClickUp tasks (9beb1bf)
- security: prevent non-admin users from self-escalating via profiles.role (36b7a29)

</details>

## v3.1.41 - 2026-07-20

- fix: app not drawing due to db migration (423a01d)
- fix: make column-add migrations tolerate already-existing columns (c793468)
- chore: bump version to 3.1.40 (43795dc)
- fix: don't let notification-permission init block app startup (d83e055)
- ci: drop Android from tag-triggered release pipeline (aa1a783)
- fix: remove unused _showTotalHoursDialog to unblock CI analyze gate (247cbad)
- Huge amount of changes overall, theme, clickup, security etc. (44e7dd6)
- ci: automate changelog on release, rotate Google client ID, fix RLS script (a4ef526)
- fix: fix login via new sdk (a77afcf)
- ci: add signed/checked release pipeline, fix CI-blocking gaps (b54397a)
- security: remediate audit findings — secrets, RLS, updater integrity, P2P auth (8ad2235)
- ci: Add GitHub Actions workflow for on-demand release builds (Android arm64-v8a APK, macOS DMG, Windows Inno Setup EXE) (0bc3155)
- clickup list persistence over users (f077daf)
- feat: Add force global update trigger and first launch markdown release notes dialog (967bd04)
- add afk and a few fixes on macos (526f973)
- add scroll feature to aw (59d6e2b)
- docs(context-mode): update GEMINI.md, agents.md, contexts.md for v2.98 feature set (7c46514)
- rework aw interface (a5fae83)
- added support for release notes on new installs (7657236)
- Add backup to google drive feature (2af62af)

<details><summary>Full commit list</summary>

- fix: app not drawing due to db migration (423a01d)
- fix: make column-add migrations tolerate already-existing columns (c793468)
- chore: bump version to 3.1.40 (43795dc)
- fix: don't let notification-permission init block app startup (d83e055)
- ci: drop Android from tag-triggered release pipeline (aa1a783)
- fix: remove unused _showTotalHoursDialog to unblock CI analyze gate (247cbad)
- Huge amount of changes overall, theme, clickup, security etc. (44e7dd6)
- ci: automate changelog on release, rotate Google client ID, fix RLS script (a4ef526)
- fix: fix login via new sdk (a77afcf)
- ci: add signed/checked release pipeline, fix CI-blocking gaps (b54397a)
- security: remediate audit findings — secrets, RLS, updater integrity, P2P auth (8ad2235)
- ci: Add GitHub Actions workflow for on-demand release builds (Android arm64-v8a APK, macOS DMG, Windows Inno Setup EXE) (0bc3155)
- clickup list persistence over users (f077daf)
- feat: Add force global update trigger and first launch markdown release notes dialog (967bd04)
- add afk and a few fixes on macos (526f973)
- add scroll feature to aw (59d6e2b)
- docs(context-mode): update GEMINI.md, agents.md, contexts.md for v2.98 feature set (7c46514)
- rework aw interface (a5fae83)
- added support for release notes on new installs (7657236)
- Add backup to google drive feature (2af62af)

</details>

## v3.1.40 - 2026-07-20

- chore: bump version to 3.1.40 (43795dc)
- fix: don't let notification-permission init block app startup (d83e055)
- ci: drop Android from tag-triggered release pipeline (aa1a783)
- fix: remove unused _showTotalHoursDialog to unblock CI analyze gate (247cbad)
- Huge amount of changes overall, theme, clickup, security etc. (44e7dd6)
- ci: automate changelog on release, rotate Google client ID, fix RLS script (a4ef526)
- fix: fix login via new sdk (a77afcf)
- ci: add signed/checked release pipeline, fix CI-blocking gaps (b54397a)
- security: remediate audit findings — secrets, RLS, updater integrity, P2P auth (8ad2235)
- ci: Add GitHub Actions workflow for on-demand release builds (Android arm64-v8a APK, macOS DMG, Windows Inno Setup EXE) (0bc3155)
- clickup list persistence over users (f077daf)
- feat: Add force global update trigger and first launch markdown release notes dialog (967bd04)
- add afk and a few fixes on macos (526f973)
- add scroll feature to aw (59d6e2b)
- docs(context-mode): update GEMINI.md, agents.md, contexts.md for v2.98 feature set (7c46514)
- rework aw interface (a5fae83)
- added support for release notes on new installs (7657236)
- Add backup to google drive feature (2af62af)
- Chat fixes, more glassy & android build fixes (164e214)
- fix incoming notification & unknown user naming issue in spaces (6ea558c)

<details><summary>Full commit list</summary>

- chore: bump version to 3.1.40 (43795dc)
- fix: don't let notification-permission init block app startup (d83e055)
- ci: drop Android from tag-triggered release pipeline (aa1a783)
- fix: remove unused _showTotalHoursDialog to unblock CI analyze gate (247cbad)
- Huge amount of changes overall, theme, clickup, security etc. (44e7dd6)
- ci: automate changelog on release, rotate Google client ID, fix RLS script (a4ef526)
- fix: fix login via new sdk (a77afcf)
- ci: add signed/checked release pipeline, fix CI-blocking gaps (b54397a)
- security: remediate audit findings — secrets, RLS, updater integrity, P2P auth (8ad2235)
- ci: Add GitHub Actions workflow for on-demand release builds (Android arm64-v8a APK, macOS DMG, Windows Inno Setup EXE) (0bc3155)
- clickup list persistence over users (f077daf)
- feat: Add force global update trigger and first launch markdown release notes dialog (967bd04)
- add afk and a few fixes on macos (526f973)
- add scroll feature to aw (59d6e2b)
- docs(context-mode): update GEMINI.md, agents.md, contexts.md for v2.98 feature set (7c46514)
- rework aw interface (a5fae83)
- added support for release notes on new installs (7657236)
- Add backup to google drive feature (2af62af)
- Chat fixes, more glassy & android build fixes (164e214)
- fix incoming notification & unknown user naming issue in spaces (6ea558c)

</details>

## v3.1.39 - 2026-07-20

- ci: drop Android from tag-triggered release pipeline (aa1a783)
- fix: remove unused _showTotalHoursDialog to unblock CI analyze gate (247cbad)
- Huge amount of changes overall, theme, clickup, security etc. (44e7dd6)
- ci: automate changelog on release, rotate Google client ID, fix RLS script (a4ef526)
- fix: fix login via new sdk (a77afcf)
- ci: add signed/checked release pipeline, fix CI-blocking gaps (b54397a)
- security: remediate audit findings — secrets, RLS, updater integrity, P2P auth (8ad2235)
- ci: Add GitHub Actions workflow for on-demand release builds (Android arm64-v8a APK, macOS DMG, Windows Inno Setup EXE) (0bc3155)
- clickup list persistence over users (f077daf)
- feat: Add force global update trigger and first launch markdown release notes dialog (967bd04)
- add afk and a few fixes on macos (526f973)
- add scroll feature to aw (59d6e2b)
- docs(context-mode): update GEMINI.md, agents.md, contexts.md for v2.98 feature set (7c46514)
- rework aw interface (a5fae83)
- added support for release notes on new installs (7657236)
- Add backup to google drive feature (2af62af)
- Chat fixes, more glassy & android build fixes (164e214)
- fix incoming notification & unknown user naming issue in spaces (6ea558c)
- add notification service for Google Chat messages (5faa040)
- fix login into android app (6b5b72f)

<details><summary>Full commit list</summary>

- ci: drop Android from tag-triggered release pipeline (aa1a783)
- fix: remove unused _showTotalHoursDialog to unblock CI analyze gate (247cbad)
- Huge amount of changes overall, theme, clickup, security etc. (44e7dd6)
- ci: automate changelog on release, rotate Google client ID, fix RLS script (a4ef526)
- fix: fix login via new sdk (a77afcf)
- ci: add signed/checked release pipeline, fix CI-blocking gaps (b54397a)
- security: remediate audit findings — secrets, RLS, updater integrity, P2P auth (8ad2235)
- ci: Add GitHub Actions workflow for on-demand release builds (Android arm64-v8a APK, macOS DMG, Windows Inno Setup EXE) (0bc3155)
- clickup list persistence over users (f077daf)
- feat: Add force global update trigger and first launch markdown release notes dialog (967bd04)
- add afk and a few fixes on macos (526f973)
- add scroll feature to aw (59d6e2b)
- docs(context-mode): update GEMINI.md, agents.md, contexts.md for v2.98 feature set (7c46514)
- rework aw interface (a5fae83)
- added support for release notes on new installs (7657236)
- Add backup to google drive feature (2af62af)
- Chat fixes, more glassy & android build fixes (164e214)
- fix incoming notification & unknown user naming issue in spaces (6ea558c)
- add notification service for Google Chat messages (5faa040)
- fix login into android app (6b5b72f)

## v0.3.6 — Chat & File Transfer Overhaul
- Chat System — Ground-Up Rewrite
- Replaced the monolithic chat system with a clean, modular architecture across 11 focused modules
- LAN-first delivery: messages and files route over the local network when peers are on the same Wi-Fi/LAN, falling back to Supabase only when off-network
- IPMessenger-style file transfers: fast direct HTTP transfers over LAN with no cloud relay
- Parallel uploads: up to 4 files transfer simultaneously during folder sends
- Resume on failure: interrupted transfers pick up from where they left off using byte-range tracking
- Real-time transfer speed & ETA: 2-second sliding window speed meter shows live MB/s and time remaining
- Hard stall timeout: transfers that stall for 30 seconds are automatically aborted and flagged
- Accept / Decline UI for incoming file transfers with progress bar, speed display, and open-folder button on completion
- LAN peers shown with green "LAN" badge and sorted to top of the user list
- Typing indicators, unread message badges, and per-thread message history

### Reliability & Performance
- Fixed file write corruption on resume — switched from File::create (truncates) to OpenOptions with seek, preserving already-received bytes
- Increased upload read buffer from 64 KB → 256 KB for better throughput
- Progress events now fire every 150 ms (was 200 ms) for smoother UI updates
- Added /transfer/state endpoint for querying per-file resume offsets before each upload

### Supabase Free Tier — Usage Reduction
- Reduced Realtime message volume by ~75% by slowing down polling intervals:
- Presence pulse: 8 s → 30 s
- Presence repair: 20 s → 60 s
- Signal repair: 10 s → 30 s
- Directory refresh: 30 s → 2 min
- Activity sync: 15 s → 60 s
- Online probe: 30 s → 2 min
- Announcements poll: 30 s → 5 min

### Weather & Location
- Fixed broken geolocation service chain — replaced rate-limited and auth-blocked services
- Added ip-api.com as primary IP geolocation source (reliable, no API key required)
- Added ipinfo.io as secondary fallback for both coordinates and city name
- Replaced geocode.maps.co (now requires paid API key) with Nominatim / OpenStreetMap for reverse geocoding
- Reverse geocode chain now: Nominatim → BigDataCloud → Open-Meteo (all free, no keys)
## 
### v0.3.5
- Chat reliability: added automatic signaling channel self-repair to recover from stale "Waiting for signaling channel" state after inactivity.
- Chat presence: improved LAN-first presence handling to reduce LAN/Supabase source flipping when apps are backgrounded.
- Transfers: reverted to WebRTC-only transfer path (removed hybrid local HTTP path from runtime transfer flow).
- Transfers: added and tuned transfer stall watchdog logic for both outgoing and incoming pipelines.
- Transfers: improved WebRTC transfer throughput profile (adaptive flow control, 2 MB chunk default/max, and 24 MB/64 MB channel buffer thresholds).
- Transfers: improved progress/speed reporting stability and consistency between sender/receiver views.
- Transfers UX: completed incoming transfer messages are clickable to open destination folder; destination path is persisted for access after app restart.
- Chat UI: removed diagnostics panel and message delete control from chat bubble actions.
- Chat UI: reduced chat typography scale and redesigned composer layout for denser history view (compact send button + split icon-only file/folder attach controls).
- Chat UI: added active user avatar in chat header with a visual separator above message log.
- Build/Version: version updated globally to 0.3.5 in desktop and Tauri metadata
##
### v0.3.0
- UI: refreshed modal/notification close icon styling.
- Chat: LAN-first messaging matured with stronger connection handling, clearer connection state labels, and color-coded status (LAN direct/relay/connecting).
- Chat: crew panel now shows Online + All crew (including offline users) with avatars, unread badges, and tighter stacked cards.
- Chat: profiles show name + first clock-in time on cards.
- Chat: realtime updates while the modal is open with auto-scroll to latest.
- Chat: message reactions (👍🔥😂), read receipts, edit/delete, and typing indicator.
- Chat: improved file transfer UX (inline history, proper Sent/Received labels, dynamic progress).
- Chat: per-platform notification handling and ability to foreground chat on new messages.
- Stability: reduced freezes during clock in/out and multi-chat focus handling.
- Platform: geolocation plugin enabled and reverse-geocode refresh behavior improved. Windows is still a little buggy and needs to manually fetch location.
- Packaging: build and dependency fixes, Windows build attempts, TCU-AW renamed in resources, app version bumped to v0.2.2 along the way.
##
### v0.2.0 PUBLIC BETA RELEASE | Wohoo! Got it to work for Mac OS!
- UI: custom glass titlebar with Minimize/Power Off controls and sticky header behavior.
- UI: Liquid Carbon refinements (background gradient, scrollbars, softer hover lighting, darker manage-day popover).
- UI: clock widget now compact with time-of-day visuals driven by local sunrise/sunset.
- UI: weather + city line added to the clock widget, with location-use prompt.
- UI: user attendance analytics panel with weekly/monthly breakdown modal.
- Settings: 12/24-hour clock toggle.
- Settings: in-app changelog viewer.
- Tray: quick tray menu actions for dashboard/admin/settings/manage leaves/clock in/out + quit; focus main window on tray actions.
- Admin: new sub-tabs (Quick Access/Employee/Leave Approvals) with employee snapshot + attendance insights panel.
- Admin: attendance insights include monthly range controls and metrics (days present/absent, avg clock-in, avg hours, totals, late count).
- Notifications: leave request/approval updates now notify both user and admin (realtime + polling fallback).
- Auth: macOS OAuth uses system browser with deep-link return support.
- Attendance: auto-checkout on next launch using heartbeat timestamp after force-quit/shutdown.
- Attendance: weekly totals and clock-in averages for user/admin views.
- Updates: macOS updater artifacts supported (app tarball + signature).
- macOS: location permission prompt + IP-based geolocation fallbacks for weather.
- macOS: app icon padded to better fill the dock mask.
##
### v0.1.83 Wohoo! We have an app for Mac as well!
- Overall Major UI changes
- Major UI Overhaul again - Refined Liquid Carbon Design System
- Major changes ahead
- Weather is broken for Mac
##
### v0.1.82
- Installer: NSIS preinstall now closes TCU Crew and AW processes.
- UI: version pill now always reflects the build version.
##
### v0.1.71
- Build: bumped app version to v0.1.71 and enabled updater artifacts for signed releases.
- Updates: settings now supports manual update checks with clearer messaging.
- Settings: added "Submit bug report" workflow that prepares logs and opens a draft email (broken)
##
### v0.1.5
- Major updates all over the place
- Now the entire app is dark and has a brand new UI
- Implement and tweak Liquid Carbon Design System (Mostly will call it TCU Glass Later)
##
### v0.1.4
- Improved calendar UI & Logic
- Leave Requests with Approvals Feature added
##
### v0.1.3-testing
- Auth: release OAuth uses in-app auth window with implicit flow for Tauri.
- Auth: deep-link handling via single-instance + custom scheme tcu-crew://auth/callback.
- Auth: automatic app restart after token restore to complete login.
- Build: binary renamed to tcu-crew.exe and identifier set to com.tcu.tcucrew.
- Build: NSIS-only bundle with per-machine install + installer icon.
- Logging: tauri-plugin-log enabled with log files in app log dir.
- UI: login-only view when signed out; main dashboard appears after sign-in.
- App: close guard blocks exit while checked in.
##
### v0.1.2
- Google-only login via Supabase Auth, with Tauri deep-link OAuth handling and session restore/restart flow.
- Attendance check-in/out with IST timestamps, shift duration calculation, and today’s hours summary.
- Local SQLite storage with sync queue + cloud sync status indicator.
- Admin dashboard: team summary, per-employee filter, monthly stats, attendance table, and live status/hours in summary rows.
- Monthly calendar view with present/absent markers and working-days stats.
- Announcements feed with unread badge, read receipts, realtime channel + polling, and clear/first-login cutoffs.
- In-app notifications/dialogs for check-in/out and announcements.
- Close guard prevents exiting while checked in.
- Autostart on launch (Tauri plugin) and window focus on auth callback.
- Tauri desktop bundle config (NSIS, custom icon, per-machine install).
- App logging to file via tauri-plugin-log.
- Version pill shown in UI (wired to app version).
##
### v0.1.1
- UI: aligned main row panels to a fixed height with scrollable lists.
- Updates: announcement dialog widened and scrolls long text.
- Updates: persistent "Clear" behavior stored in localStorage.
- Updates: new users only see announcements created after their first login.
- Updates: unread badge remains while "Clear" hides existing announcements.
- Fix: improved announcement card layout and truncation.
- Auth: Google OAuth in Tauri webview.
- App rename: "TCU Crew Command Center" branding and window title.
- Supabase: direct attendance writes/reads with RLS policies.
- Attendance: check-in/out buttons with disable/enable rules.
- Attendance: IST timestamps and day/shift duration calculation.
- Attendance: days-present count and monthly calendar view.
- UI: simplified login screen, removed offline-first copy.
- Admin: dashboard added with team summary and per-employee table.
- Admin: month filter and working-days stats.
- Updates: announcements feed + read receipts + realtime + polling.
- Notifications: in-app dialog for check-in/out and announcements.
- Config: app window width set to 1280.
- Assets: app icon set generated from SVG.
##
### v0.1.0
- Project docs and schema drafts created.
- Supabase project created and configured.
- Rust toolchain installed.
- Tauri app scaffolded at apps/desktop (vanilla-ts template).
- Initial desktop UI wired to local SQLite attendance (offline-first).
- Supabase client wiring placeholders added.

</details>

