# Personal Cloud — Implementation Plan

**Project repository:** `UnpainLlama/coda`  
**Document status:** Approved planning baseline  
**Plan version:** 1.0  
**Platforms:** Android and Web  
**Primary design reference:** [PrismGallery](https://github.com/UnpainLlama/PrismGallery)

---

## 1. Project goal

Build a private, single-owner cloud-storage application with a gallery-first experience. The Android application will preserve and extend the PrismGallery user interface and media-browsing experience. A responsive web application will provide the same product structure and visual language.

Both clients will use one backend and one owner account. The application will distinguish cloud files from files that remain on the local device.

### Product principles

1. **Cloud-first home:** the default authenticated screen is a cloud-storage dashboard.
2. **Local and cloud remain distinct:** local media is not represented as cloud content until upload succeeds.
3. **One owner:** no public registration or multi-user sharing features in the initial release.
4. **Consistent design:** retain all four PrismGallery design styles across Android and Web.
5. **Secure by default:** private storage, authenticated requests, least-privilege permissions and encrypted storage.
6. **No false status:** storage totals and transfer progress must come from measured or authoritative data.

## 2. Locked product decisions

| Area | Decision |
|---|---|
| Android foundation | Kotlin + Jetpack Compose, based on a fork of PrismGallery |
| Web application | Next.js + React + TypeScript |
| Backend | Appwrite Cloud |
| Authentication | Appwrite email/password session; one pre-provisioned owner |
| File storage | Private Appwrite Storage bucket |
| At-rest encryption | Appwrite-managed server-side encryption, after verifying the selected plan/configuration |
| Metadata | Appwrite TablesDB |
| Main navigation | Home, Files, Gallery, Settings |
| Home screen | Cloud dashboard and storage overview |
| Gallery | Segmented Local / Cloud view |
| Storage settings | Separate Cloud Storage, Local Storage and App Storage pages |
| Themes | All four PrismGallery design styles, plus supported light/dark and accent options |
| Web hosting | Static/managed web hosting compatible with Next.js deployment requirements |
| Repository | This repository, `UnpainLlama/coda` |

### Architecture clarification

PrismGallery is an Android-native Kotlin/Compose project, not a Flutter project. Keep its Android implementation native. Build the Web client separately in Next.js and reproduce the shared design system and product behaviour. Do not attempt to run Compose UI directly in the browser.

The repository was empty when this plan was prepared. Establish the project structure in this repository before implementation.

## 3. Scope

### Version 1.0 — required

- Owner login, logout and session restoration.
- Cloud dashboard with actual storage usage and recent cloud files.
- Cloud file browser with folders and file details.
- Upload, download, rename, move and delete operations.
- Cloud gallery for uploaded photos and videos.
- Local gallery for device media on Android.
- Explicit Local / Cloud gallery switch.
- Upload local media to cloud.
- Media viewer for supported image and video formats.
- Upload/download queue with progress, failure and retry states.
- Separate Cloud, Local and App Storage settings.
- Four selectable design styles on Android and matching Web styles.
- Private owner-only access enforced by backend permissions.
- Basic security settings and Android biometric app lock.
- Responsive Web client with the same navigation and core workflows.

### Deferred until after V1

- Automatic background camera backup and advanced sync scheduling.
- Conflict resolution for simultaneous edits.
- Multi-user accounts, public links and collaboration.
- End-to-end/zero-knowledge encryption.
- Desktop sync client.
- Advanced media editing and AI categorisation.

## 4. Screen map

### Authentication

- Splash / initial loading
- Login
- Session restoration
- Optional biometric unlock after an authenticated session exists

No public registration screen. Provision the owner account through the Appwrite Console or a trusted administrative process. Never embed an Appwrite server API key in either client.

### Main navigation

1. **Home**
   - Cloud storage capacity, used and available space
   - Storage breakdown by file category
   - Quick access to Photos, Videos, Documents and Other
   - Recent uploads
   - Upload action
2. **Files**
   - All files and folders
   - Breadcrumb navigation
   - Search, sort, filter and grid/list modes
   - File details and file operations
3. **Gallery**
   - Local / Cloud segmented selector
   - Photos, videos, albums and favourites
   - Trash where applicable
   - Media viewer
   - Local-to-cloud upload action
4. **Settings**
   - Cloud Storage
   - Local Storage
   - App Storage
   - Sync & Backup
   - Security
   - Appearance
   - About

### Storage pages

**Cloud Storage**
- Capacity, used and available space
- Usage breakdown by file type
- Largest files and recent uploads
- Cloud trash usage where available
- Refresh/reload status

**Local Storage (Android)**
- Internal storage
- SD card and supported external volumes
- Device free/used space
- Accessible media and file categories

**Local Storage (Web)**
- Only browser-granted or user-selected files/folders
- Do not claim to inspect the entire computer disk

**App Storage**
- Cache
- Thumbnails
- Offline downloads
- Pending upload data
- Temporary processing files
- Safe cleanup actions with confirmation

For Web, App Storage means this application's browser-origin storage (for example IndexedDB and Cache Storage), not total computer storage.

## 5. Target architecture

```text
Android app (Kotlin / Compose)       Web app (Next.js / React)
             |                                  |
             +---------- HTTPS / SDK -----------+
                              |
                       Appwrite Cloud
                 +------------+-------------+
                 |            |             |
              Auth        Storage       TablesDB
                 |            |             |
             Owner       Private files   File metadata
                         encrypted at rest
```

### Backend responsibilities

- Authenticate the owner and maintain sessions.
- Enforce owner-only permissions for every private resource.
- Store file bytes in a private bucket.
- Apply server-side encryption at rest where supported and enabled.
- Store application-specific metadata such as favourites, descriptions and trash state.
- Return authoritative file and storage information.

### Security requirements

- Disable public bucket access.
- Use owner-specific permissions; never use public read permissions.
- Validate the authenticated account ID before showing protected app screens.
- Enforce permissions on the backend; client-side checks are not a security boundary.
- Do not include administrative API keys or server secrets in Android or Web bundles.
- Enable MFA where supported and use a strong unique account password.
- Use HTTPS only.
- Verify Appwrite encryption behaviour, key management, limits and plan availability before production.
- Keep independent backups of file objects and metadata; a database backup alone is not a file backup.
- Do not describe server-side encryption as end-to-end or zero-knowledge encryption.

## 6. Data model

Use Appwrite Storage for file bytes and TablesDB for application metadata. Do not store file contents in TablesDB.

### Storage bucket

Suggested bucket ID: `personal-vault`

Required configuration:
- Private bucket
- File-level security enabled
- Owner-only create/read/update/delete permissions
- Maximum file size and allowed file types set deliberately
- Server-side encryption enabled and verified

Use Storage's file and folder capabilities for cloud file organisation. Confirm the selected Appwrite SDK's folder/path support before finalising the implementation.

### Metadata table

Suggested database: `personal-cloud`  
Suggested table: `file_metadata`

| Column | Type | Notes |
|---|---|---|
| `fileId` | String | Storage file ID; unique |
| `isFavorite` | Boolean | Defaults to false |
| `isTrashed` | Boolean | Defaults to false |
| `description` | String / text | Optional |
| `createdAt` | DateTime | Application metadata creation time |
| `updatedAt` | DateTime | Application metadata update time |

Use system IDs and timestamps where available. Add indexes for `fileId`, `isFavorite` and `isTrashed` as supported by the selected TablesDB schema. Metadata permissions must be owner-only.

Do not duplicate authoritative file name, MIME type or byte size unless a documented performance requirement justifies a cached copy. If cached, reconcile it with Storage.

## 7. Repository structure

Use a monorepo with separate platform clients and shared documentation:

```text
coda/
├── android/                 # PrismGallery-derived Kotlin application
│   ├── app/
│   └── gradle/
├── web/                     # Next.js + React + TypeScript
│   ├── app/
│   ├── components/
│   ├── features/
│   └── public/
├── shared/
│   └── design-tokens/       # Theme names, colour/spacing references
├── docs/
│   ├── IMPLEMENTATION_PLAN.md
│   ├── UI_SPECIFICATION.md
│   ├── ARCHITECTURE.md
│   ├── SECURITY.md
│   └── OPERATIONS.md
├── .github/
│   └── workflows/
└── README.md
```

The exact Android source layout should follow the existing PrismGallery project until its modules and package structure have been inspected. Avoid a large-scale package refactor during the initial fork.

## 8. Implementation phases

### Phase 0 — Repository and source audit

**Tasks**
- Confirm the target repository and default branch.
- Import/fork PrismGallery source into the Android project area.
- Record upstream commit, licence and copyright notices.
- Inspect Gradle, Kotlin, Compose, navigation, theme, media repository and settings modules.
- Identify existing gallery features to preserve.
- Document upstream-specific build and permission requirements.

**Exit criteria**
- Android project builds without product changes.
- Existing gallery screens and all four design styles are identified.
- GPL-3.0 obligations and source attribution are documented.

### Phase 1 — Product shell and design system

**Tasks**
- Establish the monorepo structure.
- Preserve the four PrismGallery design systems.
- Define common navigation, typography, spacing, colours, icons and component states.
- Replace the Android post-login landing destination with the Cloud Dashboard shell.
- Create the matching Web shell and responsive navigation.
- Add design previews and screenshots for each theme.

**Exit criteria**
- Android and Web can navigate Home, Files, Gallery and Settings.
- Each of the four design styles is selectable.
- No backend integration is required for static UI previews.

### Phase 2 — Appwrite foundation and authentication

**Tasks**
- Create the Appwrite project and register Android/Web platforms.
- Configure the owner account and session lifecycle.
- Create the private storage bucket and metadata table.
- Apply owner-only permissions and verify them with a second test identity.
- Add typed backend service/repository boundaries to both clients.
- Add loading, unauthenticated, expired-session and network-error states.

**Exit criteria**
- Owner can sign in and out on both clients.
- Sessions restore safely.
- A non-owner cannot read or modify private files or metadata.
- No server secrets are present in client code.

### Phase 3 — Cloud Files

**Tasks**
- Implement cloud file listing and folder navigation.
- Add upload and download.
- Add rename, move and delete where supported by Storage APIs.
- Add file details, sorting, search and filtering.
- Add metadata for favourites, descriptions and trash state.
- Add progress, cancellation where supported, retry and error handling.
- Test large files and interrupted transfers.

**Exit criteria**
- A file uploaded from Android is visible and downloadable on Web, and vice versa.
- File operations respect owner-only permissions.
- UI reflects confirmed server state rather than optimistic success.

### Phase 4 — Cloud Dashboard and Cloud Gallery

**Tasks**
- Build the cloud storage overview using authoritative capacity/usage data.
- Add category summaries and recent uploads.
- Build Cloud Gallery for cloud photos and videos.
- Add thumbnails, albums/favourites as defined by the data model, and media viewer.
- Add empty, loading, offline and error states.

**Exit criteria**
- Dashboard values are sourced from real backend data or clearly labelled configured quota.
- Cloud Gallery contains only successfully uploaded cloud media.
- Media viewer works for supported formats.

### Phase 5 — Local Gallery and Local Storage

**Tasks**
- Preserve PrismGallery's Android local media browsing.
- Add the Local / Cloud selector and remember the last selection.
- Keep local and cloud repositories separate.
- Add Upload to Cloud for local media.
- Implement Android internal/external storage overview using permitted platform APIs.
- Implement Web user-selected file/folder access only; clearly explain browser restrictions.
- Handle media permissions being denied or revoked.

**Exit criteria**
- Switching Local / Cloud never mixes the underlying data sources.
- Local items are not marked as cloud items before upload completion.
- Local browsing works with least-privilege permissions.
- Web never claims unrestricted access to the computer's disk.

### Phase 6 — App Storage, transfer manager and settings

**Tasks**
- Measure app cache, thumbnails, offline downloads and pending uploads.
- Add safe cleanup actions with confirmation.
- Build upload/download queue and transfer history.
- Add Sync & Backup settings without promising background sync until implemented and tested.
- Add Security and Appearance settings.
- Add Android biometric app lock.

**Exit criteria**
- Cleanup does not delete cloud originals.
- Pending uploads are not silently discarded.
- Transfer states are accurate and recoverable.
- Theme preference persists on each client.

### Phase 7 — Web parity, deployment and release hardening

**Tasks**
- Complete responsive Web layouts and theme parity.
- Configure production environment variables and hosting.
- Configure domain and HTTPS.
- Add error monitoring and non-sensitive operational logging.
- Test access control, session expiry, upload limits and recovery.
- Configure independent file and metadata backups.
- Perform a restore drill.
- Prepare Android signed release and Web production deployment.

**Exit criteria**
- V1 acceptance tests pass on Android and Web.
- Backup restoration is demonstrated.
- Production secrets are not committed.
- GPL-3.0 notices and corresponding source obligations are satisfied.

## 9. Cross-platform behaviour rules

| Feature | Android | Web |
|---|---|---|
| Cloud files | Appwrite Storage | Appwrite Storage |
| Cloud gallery | Remote media | Remote media |
| Local gallery | Device media APIs | User-selected/granted files |
| Local storage stats | Device storage APIs | Browser-origin quota only |
| App storage | Cache/offline/app files | IndexedDB/Cache Storage |
| Biometric lock | Android BiometricPrompt | Not assumed; use browser/platform capabilities only if deliberately implemented |
| Background upload | Platform-supported worker/service, after testing | Limited by browser lifecycle; foreground/retry strategy first |
| Theme preference | Persistent local setting | Persistent browser setting |

## 10. Testing strategy

### Functional tests
- Owner login, logout and session expiry.
- Upload/download across both clients.
- Rename, move, favourite and delete.
- Local/Cloud switching.
- Media viewer and file previews.
- Storage totals and category calculations.
- Cache cleanup and offline-file removal.

### Security tests
- Unauthenticated file access is denied.
- Second account cannot list, read, update or delete owner files.
- Direct file URLs do not bypass permissions.
- No public bucket or public file permissions.
- No API secrets in client bundles or repository history.
- Session expiry and revoked access are handled.
- At-rest encryption is verified using the actual deployed bucket and provider configuration.

### Reliability tests
- Interrupted upload and retry.
- Network loss during browsing and download.
- Large-file handling.
- Duplicate upload behaviour.
- App restart with pending transfers.
- Backup and restore of both objects and metadata.

## 11. Risks and decisions to validate early

| Risk | Mitigation / validation |
|---|---|
| PrismGallery is GPL-3.0 | Preserve licence notices; meet source distribution obligations for distributed derivatives |
| Android and Web use different UI stacks | Share design tokens/specifications, not platform-specific UI code |
| Appwrite quota/usage APIs may differ by plan | Verify authoritative metrics and plan limits before designing final usage calculations |
| Storage encryption/key management may be plan-dependent | Validate exact Appwrite configuration and documentation before production |
| Large files and browser uploads | Test limits, chunking, retries and SDK behaviour early |
| Background sync restrictions | Defer automatic sync until Android and browser lifecycle behaviour is proven |
| Local file access differs by platform | Keep Local Storage implementations platform-specific |
| Provider backups may not include file objects | Maintain independent object backups and test restoration |

## 12. Definition of Done for V1

V1 is ready only when:

- [ ] Android and Web clients authenticate the same owner account.
- [ ] Four PrismGallery design styles are available on both clients.
- [ ] Cloud Dashboard is the default authenticated screen.
- [ ] Files and Gallery are separate navigation destinations.
- [ ] Gallery switches between Local and Cloud.
- [ ] Local and cloud content remain clearly distinguished.
- [ ] Cloud, Local and App Storage have separate settings pages.
- [ ] Upload and download work in both directions across platforms.
- [ ] Transfer status and errors are accurate.
- [ ] Private storage and metadata are owner-only.
- [ ] At-rest encryption is verified in the deployed configuration.
- [ ] No administrative secrets are shipped in either client.
- [ ] Independent backup and restore have been tested.
- [ ] Android release and Web deployment have been smoke-tested.
- [ ] Licensing and source-distribution obligations are met.

---

## 13. Immediate next actions

1. Create the initial project documentation and repository structure in `UnpainLlama/coda`.
2. Import PrismGallery into `android/` while preserving its licence and upstream attribution.
3. Audit the imported Android project and record its current build status.
4. Create `UI_SPECIFICATION.md` from the approved screen map and theme decisions.
5. Build static Android UI previews for the dashboard, storage pages and Local/Cloud gallery switch before connecting Appwrite.
6. Create the Web shell after the shared visual tokens and navigation are established.

**Implementation rule:** work phase by phase. Do not begin backend integration until the navigation, theme system and principal screen layouts have been reviewed. Do not begin production deployment until permissions, encryption and backup restoration have been verified.
