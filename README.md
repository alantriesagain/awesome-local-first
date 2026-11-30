# Awesome Local-First [![Awesome](https://cdn.rawgit.com/sindresorhus/awesome/d7305f38d29fed78fa85652e3a63e154dd8e8829/media/badge.svg)](https://github.com/sindresorhus/awesome) [![Contributor Covenant](https://img.shields.io/badge/Contributor%20Covenant-2.1-4baaaa.svg)](CODE_OF_CONDUCT.md)

> A curated collection of local-first projects, tools, and resources for building offline-capable, privacy-focused, and collaborative applications on the web.

## Contents

- [What is Local-First?](#what-is-local-first)
- [Applications](#applications)
- [Frameworks & Platforms](#frameworks--platforms)
- [CRDT Libraries](#crdt-libraries)
- [Database Solutions](#database-solutions)
- [Sync & Networking](#sync--networking)
- [Authentication & Authorization](#authentication--authorization)
- [File Systems & Storage](#file-systems--storage)
- [Developer Tools](#developer-tools)
- [Educational Resources](#educational-resources)
- [Related Projects](#related-projects)

## What is Local-First?

Local-first software prioritizes local data storage and processing while enabling seamless sync and collaboration when online.

### Core Reading

- 📄 [Local-first software - You own your data, in spite of the cloud](https://www.inkandswitch.com/local-first/) - The seminal Ink & Switch essay | [PDF](https://martin.kleppmann.com/papers/local-first.pdf)
- 📄 [Local-First Web Development](https://localfirstweb.dev/) - Comprehensive guide to local-first principles on the web
- 📄 [Building Local-First Software](https://joelhooks.com/local-first-software) - Practical perspectives on implementation

### Videos

- 🎥 [Automerge: Making servers optional for real-time collaboration](https://www.youtube.com/watch?v=PHz17gwiOc8) - Martin Kleppmann
- 🎥 [CRDTs for Mortals](https://www.youtube.com/watch?v=DEcwa68f-jY) - James Long
- 🎥 [Local-First Software: The Future of App Development](https://www.youtube.com/watch?v=KrPsyr8Ig6M) - Johannes Schickling

### Research Papers

- [Verifying strong eventual consistency in distributed systems](https://dl.acm.org/doi/10.1145/3133933) - Victor B. F. Gomes, et al.
- [Automerge: Real-time data sync between edge devices](https://arxiv.org/abs/1608.03960) - Martin Kleppmann, et al.

## Applications

### Productivity & Knowledge Management

- [**ImgFlow**](https://imgflow.taoliapp.com/en/) - Free browser-local image compressor and converter (PNG/JPG/HEIC/WebP/AVIF, target-size compress). Files never leave the device; no account required. (proprietary)
- [Persona](https://github.com/jayamitkatariya/personacli) - Local-first personal workspace: notes, tasks and AI chat. Plain markdown files, no accounts, no cloud. MIT.
- [**Skykeep**](https://github.com/YashwanthKamireddi/Skykeep) - Desktop apps for iCloud Notes, Reminders, Calendar, Contacts, Drive and Photos on Linux and Windows. The whole library lives on the device and edits made offline sync later. GPL-3.0.
- [Tiny Day](https://github.com/royalpinto007/Tiny-Day) - Offline-first daily planner for Android (React Native/Expo): no accounts, no cloud, no analytics. Plain-language planning, gentle timeline, focus timer, one-tap replanning. MIT.
- [Helicon](https://apps.apple.com/app/id6811677202?pt=125973633&ct=gh-localfirst) - PDF and EPUB reader for iPad and iPhone with notes pinned beside the line. Books and notes stay on the device and in your own iCloud: no account, no server. Proprietary, free.

- [**Actual**](https://github.com/actualbudget/actual) - Privacy-focused personal finance management
- [**AFFiNE**](https://github.com/toeverything/AFFiNE) - Next-gen knowledge base combining planning, sorting, and creating. Open-source Notion alternative
- [**Anytype**](https://github.com/anyproto/anytype-ts) - Local-first, P2P knowledge management and collaboration tool
- [**Bangle.io**](https://github.com/bangle-io/bangle-io) - Web-native markdown note-taking app with local storage
- [**BaseHalf**](https://github.com/Pointa-Labs/basehalf) - Opens a folder as a canvas where every file is a card, with AI agents working beside it on the same files. The folder is the only storage: connections are lines of text in Markdown notes, with no account and no server. macOS. Open source (Apache-2.0).
- [**Clippy Vision**](https://github.com/protocorn/clippy-vision) - Local screen-memory assistant that watches your windows, clipboard, and screenshots to answer questions about your own activity history. 100% local, no cloud.
- [**Cozy**](https://cozyjournal.app/) - Journal for Mac, Windows and iPhone that keeps every entry as a Markdown file with YAML frontmatter on your own disk. No account and no AI; it works offline, and syncing is any folder you already use, such as iCloud Drive or Dropbox (commercial, pay once).
- [**DeepOwn**](https://deepown.app) - Local-first encrypted data vault for personal and work data, with direct device-to-device sync over a local network across iOS, iPadOS, macOS, Android, Windows, and Linux. No central cloud server or account required. (proprietary, freemium).
- [**dohc**](https://github.com/dohchq/dohc) - Desktop app for managing and sharing personal apps. Your apps, data and documents are stored on your computer, and you can share them through a server. Free and no account needed. Early alpha (AGPL-3.0).
- [**EchoTalk**](https://alisolphp.github.io/EchoTalk/) - Privacy-first offline shadowing practice PWA. All recordings stored locally, AI pronunciation feedback.
- [**Exhibit**](https://chatexhibit.me/) - Mac app that turns iMessage, SMS, WhatsApp, Signal and Telegram conversations into one dated, page-numbered PDF for court. It reads the messages on the Mac with no account and no upload, and works offline after license activation (commercial, pay once).
- [**FileOnTap**](https://fileontap.com/) - Browser-local image and PDF conversion; supported files stay on-device and no account is required.
- [**Focus Flow**](https://github.com/w3ziqv/focus-flow) - Local-first Pomodoro timer with procedural ambient soundscapes, session goals, and offline data export. All data stays in localStorage/IndexedDB with zero network requests. PWA with WCAG AAA themes.
- [**GoalTracker Online**](https://goaltracker.online/?ref=awesome-local-first) - Free goal tracker that keeps goals in your browser's local storage, with JSON backup and no account. (proprietary)
- [**KeepFirst: Photo Cleaner**](https://keepfirst.app) - Photo and video cleanup app for iOS: you choose what to keep, and the rest moves to an in-app Review Bin until you confirm the deletion. Processing and app state stay on the device, with no account or cloud upload. (proprietary, freemium)
- [**KeepThread**](https://keepthread.jianlanzhiwei.com) - Browser-local Chrome and Edge extension that syncs ChatGPT, Claude, Gemini, Perplexity, DeepSeek, Grok, Kimi, and GLM chats directly into a local Obsidian Vault or Markdown folder via the File System Access API. Merges continued threads in-place without overwriting handwritten notes, custom YAML, or backlinks, with local IndexedDB search and no cloud backend or account. (proprietary, freemium)
- [**Knovum**](https://github.com/madebyzan/knovum) - Desktop knowledge workspace where notes, PDFs, recordings and clipped pages sit on one infinite canvas as linked, typed objects, so a quote stays attached to the exact version of the source it came from. The library is a SQLite file plus your own assets on disk with nothing on a server, and transcription, OCR and vector search run on the machine, so it works fully offline. macOS and Windows, built with Tauri 2 and Rust. Open source (MIT).
- [**Koru**](https://github.com/koruworks/mono) - Native desktop workspace for notes, docs and files that keeps data on your device and needs no account. Windows and macOS, built in Rust. Open source (MPL-2.0).
- [**Kuku**](https://kuku.mom) - Open-source local-first Markdown workspace with AI-assisted edits, backlinks, graph navigation, and optional encrypted sync
- [**Lixity**](https://lixity.de/) - Local manuscript workspace for writers and editors; compare chapter rhythm and keep research dossiers beside the draft. Offline, open source (AGPL-3.0).
- [**Logseq**](https://github.com/logseq/logseq) - Privacy-first, open-source knowledge base with bidirectional linking
- [**Nostos**](https://github.com/Christian-Gennari/Nostos) - Local-first reading environment and digital study bridging EPUB/PDF reading, marginalia, audiobooks, and connected notes. SQLite storage, no accounts, no telemetry (GPL-3.0)
- [**Nyxiontech PDF Tools**](https://tools.nyxiontech.com) - Browser PDF and image tools (merge, split, compress, sign, fill forms, redact, convert, OCR in English and Polish) with no backend, so files are never uploaded and no account is needed. A Windows build runs the same tools with no network at all. Open source (AGPL-3.0).
- [**Obsidian**](https://obsidian.md/) - Powerful knowledge base on top of local markdown files
- [**Off Grid AI Desktop**](https://github.com/off-grid-ai/OGAD) - Private AI assistant for macOS, Windows and Linux that runs models on your own computer: chat, image and video generation, file search, voice dictation and meeting notes. No account and no cloud; works offline once models are downloaded. Open source (AGPL-3.0), with an optional Pro upgrade (commercial, pay once).
- [**PDF Guard**](https://getpdfguard.com) - Browser-based PDF editor: edit text, sign, merge and redact PDFs with all processing and storage on the device. Works offline, no account. Proprietary, freemium.
- [**Offline.Ltd**](https://offline.ltd/) - Personalized single-file HTML tools forged to your life. One purchase, one HTML file you own and run fully offline forever; no account, no cloud, no phone-home. (commercial, pay once)
- [**Open POS**](https://github.com/onepiece92/openPOS) - Point-of-sale app and cash register for small shops, cafes and food trucks on Android and iOS. Sales, products and customers are stored on the device, it runs without internet, and it has no account, subscription or ads. Open source (MIT).
- [**PDF Metadata Remover**](https://pdfmetadataremover.com/) - Browser-local tools for inspecting and removing common PDF metadata and cleaning supported image EXIF without uploading selected files. (proprietary)
- [**PDFNova**](https://pdfnova-desk.pages.dev/) - Browser PDF tools (merge, split, compress, rotate, crop, delete pages, sign, watermark, PDF to image or text) in English and Arabic. Files are read by the page and never uploaded, no account is needed, and a service worker keeps tools you have opened working offline. (proprietary, free)
- [**Remio**](https://remio.ai/) - Local-first AI memory and knowledge base desktop app that parses files, webpages, recordings, emails, messages, images, and notes into local indexes and vectors for faster personal context retrieval.
- [**Ripple**](https://ripplefocus.github.io/en/) - Local-only focus and parental control for Android and iOS 16+. Blocks short-video feeds while keeping chat. Parent unlock codes and anti-uninstall. No account, no cloud. Free APK/IPA.
- [**Orkas**](https://github.com/Orkas-AI/Orkas) - Open-source desktop AI workforce where a Commander coordinates specialist agents through one chat while conversations, files, agent configuration, and model keys stay on-device
- [**ResumeForge**](https://github.com/magicapple123/ResumeForge) - Local-first AI job-hunting suite: resume generation, job/application tracking, and interview prep. SQLite storage, no cloud, no account (MIT)
- [**Notesnook**](https://github.com/streetwriters/notesnook) - Privacy-focused, end-to-end encrypted note-taking app
- [**ScopeLens**](https://github.com/livastic-vm1-primary/scope-lens) - Free MIT-licensed English/Korean browser tool for reviewing freelancer project briefs against eight scope topics and exporting on-device Markdown checklists. No account or hosted AI inference required.
- [**Screenpipe**](https://github.com/screenpipe/screenpipe) - Local-first screen and audio history searchable through a timeline, local API, and MCP; source-available under the Screenpipe Commercial License. Raw history stays on-device by default; configured cloud AI, transcription, sync, and integrations can transmit context off-device.
- [**Shared Tasks**](https://github.com/openlfcp/obsidian) - Obsidian plugin that shares one section of a note with another person's vault; ticks and edits sync both ways, including after offline edits. The rest of the vault stays local, and shared changes are end-to-end encrypted. Beta, desktop first. Apache-2.0.
- [**Sponge**](https://sponge.computer) - Read-later library for articles and PDFs. A Mac or Linux computer you control captures a readable copy into a local SQLite library with offline search, highlights and notes, and optional sync is end-to-end encrypted for new libraries. Proprietary, free locally.
- [**TidGi**](https://github.com/tiddly-gittly/TidGi-Desktop) - Personal knowledge base with Git backup
- [**TiddlyWiki**](https://github.com/Jermolene/TiddlyWiki5) - Self-contained JavaScript wiki
- [**Volon**](https://github.com/danielgolden/volon) - Plain text, markdown-focused notes app
- [**Weft**](https://wefthours.com) - Time tracker and invoicing app for freelancers who bill by the hour. Entries, clients and invoices are stored in the browser on your own device, it works offline as an installable web app, and there is no account or server for your data. (commercial, pay once; time tracking is free)
- [**Yellow Tomato**](https://yellowtomato.app) - Pomodoro timer and distraction blocker for Chrome, iPhone and iPad. Sessions, tasks, streaks and stats are stored on the device, with no account and no server. (proprietary)
- [**OATS**](https://github.com/ariso-ai/oats) - Open-source macOS meeting-notes app with live transcription, speaker labels, AI summaries, and optional fully offline on-device mode
- [**VeilPress**](https://lukaslabs.top/veilpress) - Browser-local forensic PDF & scanned-document OCR redactor, Auto-PII scanner, and Bates exhibit studio. Files stay in browser RAM using self-hosted WebAssembly (pdf.js, Tesseract.js WASM OCR), works offline as an installable PWA, zero uploads and no account. (freemium, proprietary; free up to 5 pages/PDF)

### Design & Creative

- [**Pic2Vector**](https://pic2vector.com/) - Free browser-local PNG/JPG/WebP→layered SVG converter. Tracing runs on-device with WebAssembly (vtracer); images never uploaded; no account. (proprietary)
- [**BoardEject**](https://github.com/royalpinto007/boardeject) - Local-first open-source Apple Freeform export and archival tool. Board data and assets remain on the user's Mac, with no account or cloud processing required.
- [**DESIGN:OS Studio**](https://github.com/jangtrinh/design-os-studio) - Native desktop design editor that opens and saves .fig files on your device with no account or cloud, and a local MCP server so a coding agent can edit the open file. No telemetry. Free, source-available (PolyForm Shield 1.0.0).
- [**Galta**](https://github.com/aha-labs-hq/galta) - AI canvas in a Chrome or Dia side panel for collecting web references with their sources; canvases, versions and conversations stay on the user's computer and work offline, and an agent (ChatGPT through Codex, or Claude Code) is optional. Open source (AGPL-3.0).
- [**LocalFileKit**](https://www.getlocalfilekit.com/) - Browser-based image, audio/video and PDF tools (compress, resize and convert JPG, PNG, WebP and AVIF; MP4 to MP3, video compression and video to GIF; merge, split and rotate PDFs). Files are processed on the device and never uploaded, and no account is needed. Installable as a PWA, and pages already opened keep working offline. Free, ad-supported (proprietary).
- [**LocalSR**](https://github.com/HerRei/local-upscale) - Desktop and phone app that upscales and restores photos and videos with AI models running on the device. Files are never uploaded and there is no account; models download once, then it works offline. MIT
- [**Penpot**](https://github.com/penpot/penpot) - Open-source design and prototyping platform (local-first capable)
- [**Quick Image Kit**](https://quickimagekit.com/) - Browser-local image compressor, resizer, converter, cropper and favicon generator, with exact-KB presets and exam photo/signature workflows. Files never leave the device and no account is required. (proprietary)
- [**Stayput**](https://stayput.dev/) - Image, PDF, audio and video tools (convert, compress, trim, remove backgrounds) that run in the browser, so files stay on the device and are not uploaded. Works offline after one visit (AI-model tools need one online run first), with no account and a self-hosted, cookie-free usage counter. Open source (MIT).
- [**Story Loom**](https://hannes-software.com/story-loom/) - Offline Fountain and Final Draft (.fdx) screenplay editor with bundled local multi-character stereo table reads and formatted PDF export.
- [**tldraw**](https://github.com/tldraw/tldraw) - Infinite canvas SDK with local-first multiplayer
- [**ToHD**](https://tohd.video/) - Browser-local AI video upscaler that turns 360p and 480p clips into 720p or 1080p with Real-ESRGAN on the user's own GPU through WebGPU; the video stays on the device and no account is needed. The in-browser engine is open source (MIT), optional cloud processing is paid. (proprietary, free in the browser)

### Development Tools

- [**Linear**](https://linear.app/) - Issue tracking with exceptional offline support (proprietary)
- [**Claw Task Hub**](https://github.com/Catfish-75/claw-task-hub) - Local-first, SQLite-backed task hub for AI agents and agentic harness workflows
- [**Chat Export**](https://github.com/svergio/chat-export-server) - Local-first MCP + Chrome extension for exporting and driving logged-in LLM chats on 127.0.0.1 with no vendor API cloud (MIT)
- [**Tree Ring Memory**](https://github.com/TerminallyLazy/Tree-Ring-Memory) - Local-first, SQLite/FTS-backed memory lifecycle CLI/TUI for AI agents with explicit recall, redaction, deletion, audit, consolidation, and JSON export.
- [**kgai**](https://github.com/kgaidev/kgai) - Local-first, append-only decision memory for AI dev teams; Claude Code plugin plus kg CLI, syncs through your own S3 bucket (MIT)
- [**CompozyOS**](https://github.com/compozy/compozy) - Local-first agent operating system with loops, schedules, shared memory and approvals (MIT)
- [**YYLO**](https://github.com/yylo-dev/yylo) - Local-first, git-native orchestrator for AI coding agents: Kanban, tasks and receipt-backed evidence stored in the repo, typed merges across agent worktrees, no cloud (MIT)
- [**Radicle**](https://github.com/radicle-dev/radicle-interface) - P2P code collaboration built on Git
- [**Seqora**](https://seqora.dev/) - Desktop client for PostgreSQL, MySQL, MariaDB and SQLite. Connections and query history stay in an encrypted store on your disk, with no account and no cloud sync (proprietary, free plan with paid Pro)
- [**sqlite-graph-memory**](https://github.com/tonydzi/sqlite-graph-memory) - Agent memory over your own markdown or Obsidian notes, kept in one local SQLite file with wikilinks as the graph; serves Claude Code, Cursor and Codex over MCP. MIT.
- [**Wayfarer**](https://wayfarer.ashwinsathian.com) - API client that opens in a browser tab. Collections, history and an encrypted secrets vault stay in IndexedDB, it loads offline after one visit, and there is no account or backend (MIT)

### Communication

- [**Secure Scuttlebutt**](https://github.com/ssbc/ssb-server) - P2P communication protocol and social network
- [**Berty**](https://github.com/berty/berty) - Privacy-first messaging app with offline-first capabilities

### Health & Fitness

- [**Biomarker Tracker**](https://github.com/ai-2070/biomarker-tracker) - Desktop app for tracking blood tests and body measurements over the years. Each person is a folder on your computer, with no account or cloud backend (MIT)
- [**CuidaLocal**](https://github.com/marcosmmjr2023/kit-organizacao-cuidados) - Offline PWA for family care coordination. Appointments, medications, contacts, and notes stay in browser local storage, with no account or backend
- [**nobro.app**](https://nobro.app/) - Minimalist offline-first workout program tracker. State and editable program live in localStorage, no backend. PWA, 11 locales
- [**OpenMat Live**](https://openmatlive.com/) - Offline-first US high school folkstyle wrestling tournament platform (live brackets, matside scorekeeping, and HDMI TV scoreboards) storing signed tournament snapshots in browser DuckDB-Wasm OPFS and syncing over LAN/WebRTC when gym Wi-Fi drops. No spectator accounts required.

### Games & Tabletop

- [**Gnasher's Grimoire**](https://longislanddungeonmaster.com/grimoire) - Dungeon Master's screen for tabletop D&D in a single HTML file that runs offline with no server and no account; bundles the SRD 5.2.1, a combat tracker and a battle map with fog, and imports PDFs, Markdown and Obsidian vaults (free, proprietary)
- [**Parlour**](https://github.com/braedonsaunders/parlour) - Card table with nineteen games that runs in the browser or as a Tauri desktop app with no backend and no account; solo play against bots works fully offline, friend rooms connect peer-to-peer over end-to-end encrypted WebRTC, and profile, stats and rivalries stay on the device (MIT)
- [Dental Ark](https://hannes-software.com/dental-ark/) - Local-first offline dental clinic management desktop application (patients, appointments, FDI tooth charting, billing, and local backups with zero cloud subscription; Windows & Linux, free Community Edition).

## Frameworks & Platforms

### Full-Stack Frameworks

- [**ElectricSQL**](https://github.com/electric-sql/electric) - Local-first sync layer for Postgres with React hooks
- [**Jazz**](https://github.com/gardencmp/jazz) - Instant sync with collaborative values as the core primitive
- [**Replicache**](https://github.com/rocicorp/replicache) - Fast, easy local-first with optimistic UI
- [**PowerSync**](https://github.com/powersync-ja/powersync-js) - Real-time sync layer for SQLite on edge/mobile
- [**Triplit**](https://github.com/aspen-cloud/triplit) - Full-stack database with built-in sync and optimistic updates
- [**Verdant**](https://github.com/a-type/verdant) - Framework for local-first React applications
- [**VLCN (cr-sqlite)**](https://github.com/vlcn-io/cr-sqlite) - Convergent, replicated SQLite for distributed apps
- [**Zero**](https://github.com/rocicorp/zero) - Local-first, reactive database sync for TypeScript
- [**Pulsify**](https://pulsify.cloud) - Typed CRDT documents for TypeScript, with local persistence (IndexedDB, Electron, Tauri) and sync through a self-hosted server (PostgreSQL, SQLite, RocksDB) or the managed Pulsify Cloud. Apache-2.0 ([repo](https://github.com/Gin-Quin/pulsify))
- [**Ditto**](https://github.com/getditto/ditto) - P2P database for edge and mobile (commercial)

### Starter Kits & Boilerplates

- [**DIPLOMATIC**](https://github.com/diplomatic-app/diplomatic) - Zero-to-lofi starter with auth and sync
- [**Socket Supply**](https://github.com/socketsupply/socket) - Framework for local-first P2P applications
- [**Instant**](https://github.com/instantdb/instant) - Client-side database with zero-latency writes

## CRDT Libraries

### Production-Ready

- [**Automerge**](https://github.com/automerge/automerge) - JSON-like CRDT for concurrent editing
- [**Yjs**](https://github.com/yjs/yjs) - High-performance CRDT for shared editing
- [**Loro**](https://github.com/loro-dev/loro) - Reimagined CRDT framework with time-travel and rich-text
- [**diamond-types**](https://github.com/josephg/diamond-types) - Experimental high-performance CRDT

### Specialized

- [**Automerge-Repo**](https://github.com/automerge/automerge-repo) - Batteries-included Automerge with networking
- [**y-crdt**](https://github.com/y-crdt/y-crdt) - Rust port of Yjs
- [**y-sweet**](https://github.com/drifting-in-space/y-sweet) - Yjs sync backend as a service
- [**SyncedStore**](https://github.com/YousefED/SyncedStore) - Yjs with an easy state-based API

## Database Solutions

### Embedded Databases

- [**RxDB**](https://github.com/pubkey/rxdb) - Reactive, offline-first database for JavaScript
- [**PGlite**](https://github.com/electric-sql/pglite) - Lightweight Postgres in WASM for the browser
- [**SQLite WASM**](https://github.com/sqlite/sqlite-wasm) - Official SQLite compiled to WebAssembly
- [**WatermelonDB**](https://github.com/Nozbe/WatermelonDB) - Reactive database for powerful React/React Native apps
- [**absurd-sql**](https://github.com/jlongster/absurd-sql) - SQLite for the web with IndexedDB backend
- [**DuckDB-WASM**](https://github.com/duckdb/duckdb-wasm) - Analytical database in the browser

### Graph & Document Databases

- [**Gun**](https://github.com/amark/gun) - Decentralized graph database
- [**OrbitDB**](https://github.com/orbitdb/orbit-db) - P2P database on IPFS
- [**Fireproof**](https://github.com/fireproof-storage/fireproof) - Embeddable CRDT database with verifiable storage

## Sync & Networking

### Sync Engines

- [**Automerge-Repo**](https://github.com/automerge/automerge-repo) - Complete sync solution for Automerge
- [**Partykit**](https://github.com/partykit/partykit) - Multiplayer infrastructure with local-first patterns
- [**Liveblocks**](https://github.com/liveblocks/liveblocks) - Real-time collaboration infrastructure
- [**Evolu**](https://github.com/evoluhq/evolu) - Local-first platform with E2E encryption
- [**ZamSync**](https://github.com/Etoile-Bleu/ZamSync) - Offline-first WAL sync engine in Rust for unreliable networks. HLC ordering, Version Vector deduplication, mTLS, ChaCha20-Poly1305 encryption at rest, static binary for ARM/IoT.
- [**Offline-first Cache Sync**](https://github.com/cherrypick-agency/synchronize_cache) - Offline-first Flutter/Drift sync engine using an outbox, push/pull, and configurable conflict resolution.
- [**OpenLFCP**](https://openlfcp.org) - Open protocol for local-first sharing of a piece of a document between apps: changes are end-to-end encrypted and signed on the device, and the relay server stores only ciphertext. TypeScript and Rust SDKs over Automerge, self-hostable server. Apache-2.0.
- [**HoldSend**](https://github.com/zyakuhq/holdsend) - Outbox library that keeps what a person writes on the device while offline and publishes each item exactly once when the connection returns, with one idempotency key per item. Web (IndexedDB) and React Native stores, early (0.2), Apache-2.0.

### P2P Protocols

- [**Hypercore Protocol**](https://github.com/hypercore-protocol/hypercore) - Distributed append-only log
- [**IPFS**](https://github.com/ipfs/ipfs) - P2P hypermedia protocol
- [**libp2p**](https://github.com/libp2p/js-libp2p) - Modular P2P networking stack
- [**NET**](https://github.com/ai-2070/net) - End-to-end encrypted mesh where every device is an equal peer, with no server or coordinator. Nodes discover each other by capability and exchange events, typed RPC and durable logs, including from a browser tab over WebRTC (MIT OR Apache-2.0)
- [**WebRTC**](https://webrtc.org/) - Direct peer-to-peer communication in browsers
- [**Hyperswarm**](https://github.com/hyperswarm/hyperswarm) - P2P networking stack

## Authentication & Authorization

- [**Lucia**](https://github.com/lucia-auth/lucia) - Simple, flexible auth for TypeScript
- [**NextAuth.js**](https://github.com/nextauthjs/next-auth) - Authentication for Next.js with offline support
- [**Clerk**](https://clerk.com/) - Modern auth with offline-first capabilities
- [**Amplify Auth**](https://github.com/aws-amplify/amplify-js) - AWS authentication with offline support

## File Systems & Storage

### Virtual File Systems

- [**BrowserFS**](https://github.com/jvilk/BrowserFS) - Unix-like file system for the browser
- [**Filer**](https://github.com/filerjs/filer) - POSIX-like file system for browsers
- [**LightningFS**](https://github.com/isomorphic-git/lightning-fs) - Simple file system for isomorphic-git

### Storage Abstractions

- [**localforage**](https://github.com/localForage/localForage) - Offline storage with simple localStorage API
- [**idb**](https://github.com/jakearchibald/idb) - IndexedDB wrapper with promises
- [**Dexie.js**](https://github.com/dexie/Dexie.js) - Minimalistic IndexedDB wrapper
- [**IndexedDB API**](https://developer.mozilla.org/en-US/docs/Web/API/IndexedDB_API) - Native browser storage

## Developer Tools

### Debugging & Monitoring

- [**Automerge DevTools**](https://github.com/automerge/automerge-devtools) - Chrome extension for Automerge
- [**Y-WebRTC Monitor**](https://github.com/yjs/y-webrtc) - Network monitor for Yjs

### Testing

- [**fake-indexeddb**](https://github.com/dumbmatter/fakeIndexedDB) - IndexedDB implementation for testing
- [**MSW**](https://github.com/mswjs/msw) - API mocking for offline scenarios

### CLI Tools

- [**isomorphic-git**](https://github.com/isomorphic-git/isomorphic-git) - Pure JavaScript Git implementation
- [**sql.js**](https://github.com/sql-js/sql.js) - SQLite compiled to JavaScript

## Educational Resources

### Tutorials & Guides

- [**localfirstweb.dev**](https://localfirstweb.dev/) - Comprehensive local-first web guide
- [**CRDT.tech**](https://crdt.tech/) - Educational resource on CRDTs
- [**Automerge Tutorial**](https://automerge.org/docs/tutorial/) - Official Automerge guide

### Community

- [**Local-First Web Discord**](https://discord.gg/localfirst) - Active community discussions
- [**lofi.so**](https://lofi.so/) - Links and resources for local-first software

### Example Apps

- [**Automerge Examples**](https://github.com/automerge/automerge/tree/main/examples) - Official examples
- [**Yjs Demos**](https://github.com/yjs/yjs-demos) - Various Yjs implementations
- [**Jazz Examples**](https://github.com/gardencmp/jazz/tree/main/examples) - Jazz framework demos

## Related Projects

### Curated Lists

- [**schickling/awesome-local-first**](https://github.com/schickling/awesome-local-first) - Another awesome list
- [**zhongkechen/awesome-local-first**](https://github.com/zhongkechen/awesome-local-first) - Additional resources
- [**radical-data/awesome-local-first**](https://github.com/radical-data/awesome-local-first) - Focus on data sovereignty

### Research Groups

- [**Ink & Switch**](https://www.inkandswitch.com/) - Research lab exploring local-first concepts
- [**Martin Kleppmann**](https://martin.kleppmann.com/) - Academic research on CRDTs and distributed systems

---

## Contributing

Contributions welcome! Star the repo, then read the [contribution guidelines](CONTRIBUTING.md) before opening a pull request. All participants are expected to follow the [Code of Conduct](CODE_OF_CONDUCT.md).

## License

[![CC0](https://mirrors.creativecommons.org/presskit/buttons/88x31/svg/cc-zero.svg)](https://creativecommons.org/publicdomain/zero/1.0/)

To the extent possible under law, the contributors have waived all copyright and related rights to this work.
# Awesome Local-First [![Awesome](https://cdn.rawgit.com/sindresorhus/awesome/d7305f38d29fed78fa85652e3a63e154dd8e8829/media/badge.svg)](https://github.com/sindresorhus/awesome) [![Contributor Covenant](https://img.shields.io/badge/Contributor%20Covenant-2.1-4baaaa.svg)](CODE_OF_CONDUCT.md)

> A curated collection of local-first projects, tools, and resources for building offline-capable, privacy-focused, and collaborative applications on the web.

## Contents

- [What is Local-First?](#what-is-local-first)
- [Applications](#applications)
- [Frameworks & Platforms](#frameworks--platforms)
- [CRDT Libraries](#crdt-libraries)
- [Database Solutions](#database-solutions)
- [Sync & Networking](#sync--networking)
- [Authentication & Authorization](#authentication--authorization)
- [File Systems & Storage](#file-systems--storage)
- [Developer Tools](#developer-tools)
- [Educational Resources](#educational-resources)
- [Related Projects](#related-projects)

## What is Local-First?

Local-first software prioritizes local data storage and processing while enabling seamless sync and collaboration when online.

### Core Reading

- 📄 [Local-first software - You own your data, in spite of the cloud](https://www.inkandswitch.com/local-first/) - The seminal Ink & Switch essay | [PDF](https://martin.kleppmann.com/papers/local-first.pdf)
- 📄 [Local-First Web Development](https://localfirstweb.dev/) - Comprehensive guide to local-first principles on the web
- 📄 [Building Local-First Software](https://joelhooks.com/local-first-software) - Practical perspectives on implementation

### Videos

- 🎥 [Automerge: Making servers optional for real-time collaboration](https://www.youtube.com/watch?v=PHz17gwiOc8) - Martin Kleppmann
- 🎥 [CRDTs for Mortals](https://www.youtube.com/watch?v=DEcwa68f-jY) - James Long
- 🎥 [Local-First Software: The Future of App Development](https://www.youtube.com/watch?v=KrPsyr8Ig6M) - Johannes Schickling

### Research Papers

- [Verifying strong eventual consistency in distributed systems](https://dl.acm.org/doi/10.1145/3133933) - Victor B. F. Gomes, et al.
- [Automerge: Real-time data sync between edge devices](https://arxiv.org/abs/1608.03960) - Martin Kleppmann, et al.

## Applications

### Productivity & Knowledge Management

- [**ImgFlow**](https://imgflow.taoliapp.com/en/) - Free browser-local image compressor and converter (PNG/JPG/HEIC/WebP/AVIF, target-size compress). Files never leave the device; no account required. (proprietary)
- [Persona](https://github.com/jayamitkatariya/personacli) - Local-first personal workspace: notes, tasks and AI chat. Plain markdown files, no accounts, no cloud. MIT.
- [**Skykeep**](https://github.com/YashwanthKamireddi/Skykeep) - Desktop apps for iCloud Notes, Reminders, Calendar, Contacts, Drive and Photos on Linux and Windows. The whole library lives on the device and edits made offline sync later. GPL-3.0.
- [Tiny Day](https://github.com/royalpinto007/Tiny-Day) - Offline-first daily planner for Android (React Native/Expo): no accounts, no cloud, no analytics. Plain-language planning, gentle timeline, focus timer, one-tap replanning. MIT.
- [Helicon](https://apps.apple.com/app/id6811677202?pt=125973633&ct=gh-localfirst) - PDF and EPUB reader for iPad and iPhone with notes pinned beside the line. Books and notes stay on the device and in your own iCloud: no account, no server. Proprietary, free.

- [**Actual**](https://github.com/actualbudget/actual) - Privacy-focused personal finance management
- [**AFFiNE**](https://github.com/toeverything/AFFiNE) - Next-gen knowledge base combining planning, sorting, and creating. Open-source Notion alternative
- [**Anytype**](https://github.com/anyproto/anytype-ts) - Local-first, P2P knowledge management and collaboration tool
- [**Bangle.io**](https://github.com/bangle-io/bangle-io) - Web-native markdown note-taking app with local storage
- [**BaseHalf**](https://github.com/Pointa-Labs/basehalf) - Opens a folder as a canvas where every file is a card, with AI agents working beside it on the same files. The folder is the only storage: connections are lines of text in Markdown notes, with no account and no server. macOS. Open source (Apache-2.0).
- [**Clippy Vision**](https://github.com/protocorn/clippy-vision) - Local screen-memory assistant that watches your windows, clipboard, and screenshots to answer questions about your own activity history. 100% local, no cloud.
- [**Cozy**](https://cozyjournal.app/) - Journal for Mac, Windows and iPhone that keeps every entry as a Markdown file with YAML frontmatter on your own disk. No account and no AI; it works offline, and syncing is any folder you already use, such as iCloud Drive or Dropbox (commercial, pay once).
- [**DeepOwn**](https://deepown.app) - Local-first encrypted data vault for personal and work data, with direct device-to-device sync over a local network across iOS, iPadOS, macOS, Android, Windows, and Linux. No central cloud server or account required. (proprietary, freemium).
- [**dohc**](https://github.com/dohchq/dohc) - Desktop app for managing and sharing personal apps. Your apps, data and documents are stored on your computer, and you can share them through a server. Free and no account needed. Early alpha (AGPL-3.0).
- [**EchoTalk**](https://alisolphp.github.io/EchoTalk/) - Privacy-first offline shadowing practice PWA. All recordings stored locally, AI pronunciation feedback.
- [**Exhibit**](https://chatexhibit.me/) - Mac app that turns iMessage, SMS, WhatsApp, Signal and Telegram conversations into one dated, page-numbered PDF for court. It reads the messages on the Mac with no account and no upload, and works offline after license activation (commercial, pay once).
- [**FileOnTap**](https://fileontap.com/) - Browser-local image and PDF conversion; supported files stay on-device and no account is required.
- [**Focus Flow**](https://github.com/w3ziqv/focus-flow) - Local-first Pomodoro timer with procedural ambient soundscapes, session goals, and offline data export. All data stays in localStorage/IndexedDB with zero network requests. PWA with WCAG AAA themes.
- [**GoalTracker Online**](https://goaltracker.online/?ref=awesome-local-first) - Free goal tracker that keeps goals in your browser's local storage, with JSON backup and no account. (proprietary)
- [**KeepFirst: Photo Cleaner**](https://keepfirst.app) - Photo and video cleanup app for iOS: you choose what to keep, and the rest moves to an in-app Review Bin until you confirm the deletion. Processing and app state stay on the device, with no account or cloud upload. (proprietary, freemium)
- [**KeepThread**](https://keepthread.jianlanzhiwei.com) - Browser-local Chrome and Edge extension that syncs ChatGPT, Claude, Gemini, Perplexity, DeepSeek, Grok, Kimi, and GLM chats directly into a local Obsidian Vault or Markdown folder via the File System Access API. Merges continued threads in-place without overwriting handwritten notes, custom YAML, or backlinks, with local IndexedDB search and no cloud backend or account. (proprietary, freemium)
- [**Knovum**](https://github.com/madebyzan/knovum) - Desktop knowledge workspace where notes, PDFs, recordings and clipped pages sit on one infinite canvas as linked, typed objects, so a quote stays attached to the exact version of the source it came from. The library is a SQLite file plus your own assets on disk with nothing on a server, and transcription, OCR and vector search run on the machine, so it works fully offline. macOS and Windows, built with Tauri 2 and Rust. Open source (MIT).
- [**Koru**](https://github.com/koruworks/mono) - Native desktop workspace for notes, docs and files that keeps data on your device and needs no account. Windows and macOS, built in Rust. Open source (MPL-2.0).
- [**Kuku**](https://kuku.mom) - Open-source local-first Markdown workspace with AI-assisted edits, backlinks, graph navigation, and optional encrypted sync
- [**Lixity**](https://lixity.de/) - Local manuscript workspace for writers and editors; compare chapter rhythm and keep research dossiers beside the draft. Offline, open source (AGPL-3.0).
- [**Logseq**](https://github.com/logseq/logseq) - Privacy-first, open-source knowledge base with bidirectional linking
- [**Nostos**](https://github.com/Christian-Gennari/Nostos) - Local-first reading environment and digital study bridging EPUB/PDF reading, marginalia, audiobooks, and connected notes. SQLite storage, no accounts, no telemetry (GPL-3.0)
- [**Nyxiontech PDF Tools**](https://tools.nyxiontech.com) - Browser PDF and image tools (merge, split, compress, sign, fill forms, redact, convert, OCR in English and Polish) with no backend, so files are never uploaded and no account is needed. A Windows build runs the same tools with no network at all. Open source (AGPL-3.0).
- [**Obsidian**](https://obsidian.md/) - Powerful knowledge base on top of local markdown files
- [**Off Grid AI Desktop**](https://github.com/off-grid-ai/OGAD) - Private AI assistant for macOS, Windows and Linux that runs models on your own computer: chat, image and video generation, file search, voice dictation and meeting notes. No account and no cloud; works offline once models are downloaded. Open source (AGPL-3.0), with an optional Pro upgrade (commercial, pay once).
- [**PDF Guard**](https://getpdfguard.com) - Browser-based PDF editor: edit text, sign, merge and redact PDFs with all processing and storage on the device. Works offline, no account. Proprietary, freemium.
- [**Offline.Ltd**](https://offline.ltd/) - Personalized single-file HTML tools forged to your life. One purchase, one HTML file you own and run fully offline forever; no account, no cloud, no phone-home. (commercial, pay once)
- [**Open POS**](https://github.com/onepiece92/openPOS) - Point-of-sale app and cash register for small shops, cafes and food trucks on Android and iOS. Sales, products and customers are stored on the device, it runs without internet, and it has no account, subscription or ads. Open source (MIT).
- [**PDF Metadata Remover**](https://pdfmetadataremover.com/) - Browser-local tools for inspecting and removing common PDF metadata and cleaning supported image EXIF without uploading selected files. (proprietary)
- [**PDFNova**](https://pdfnova-desk.pages.dev/) - Browser PDF tools (merge, split, compress, rotate, crop, delete pages, sign, watermark, PDF to image or text) in English and Arabic. Files are read by the page and never uploaded, no account is needed, and a service worker keeps tools you have opened working offline. (proprietary, free)
- [**Remio**](https://remio.ai/) - Local-first AI memory and knowledge base desktop app that parses files, webpages, recordings, emails, messages, images, and notes into local indexes and vectors for faster personal context retrieval.
- [**Ripple**](https://ripplefocus.github.io/en/) - Local-only focus and parental control for Android and iOS 16+. Blocks short-video feeds while keeping chat. Parent unlock codes and anti-uninstall. No account, no cloud. Free APK/IPA.
- [**Orkas**](https://github.com/Orkas-AI/Orkas) - Open-source desktop AI workforce where a Commander coordinates specialist agents through one chat while conversations, files, agent configuration, and model keys stay on-device
- [**ResumeForge**](https://github.com/magicapple123/ResumeForge) - Local-first AI job-hunting suite: resume generation, job/application tracking, and interview prep. SQLite storage, no cloud, no account (MIT)
- [**Notesnook**](https://github.com/streetwriters/notesnook) - Privacy-focused, end-to-end encrypted note-taking app
- [**ScopeLens**](https://github.com/livastic-vm1-primary/scope-lens) - Free MIT-licensed English/Korean browser tool for reviewing freelancer project briefs against eight scope topics and exporting on-device Markdown checklists. No account or hosted AI inference required.
- [**Screenpipe**](https://github.com/screenpipe/screenpipe) - Local-first screen and audio history searchable through a timeline, local API, and MCP; source-available under the Screenpipe Commercial License. Raw history stays on-device by default; configured cloud AI, transcription, sync, and integrations can transmit context off-device.
- [**Shared Tasks**](https://github.com/openlfcp/obsidian) - Obsidian plugin that shares one section of a note with another person's vault; ticks and edits sync both ways, including after offline edits. The rest of the vault stays local, and shared changes are end-to-end encrypted. Beta, desktop first. Apache-2.0.
- [**Sponge**](https://sponge.computer) - Read-later library for articles and PDFs. A Mac or Linux computer you control captures a readable copy into a local SQLite library with offline search, highlights and notes, and optional sync is end-to-end encrypted for new libraries. Proprietary, free locally.
- [**TidGi**](https://github.com/tiddly-gittly/TidGi-Desktop) - Personal knowledge base with Git backup
- [**TiddlyWiki**](https://github.com/Jermolene/TiddlyWiki5) - Self-contained JavaScript wiki
- [**Volon**](https://github.com/danielgolden/volon) - Plain text, markdown-focused notes app
- [**Weft**](https://wefthours.com) - Time tracker and invoicing app for freelancers who bill by the hour. Entries, clients and invoices are stored in the browser on your own device, it works offline as an installable web app, and there is no account or server for your data. (commercial, pay once; time tracking is free)
- [**Yellow Tomato**](https://yellowtomato.app) - Pomodoro timer and distraction blocker for Chrome, iPhone and iPad. Sessions, tasks, streaks and stats are stored on the device, with no account and no server. (proprietary)
- [**OATS**](https://github.com/ariso-ai/oats) - Open-source macOS meeting-notes app with live transcription, speaker labels, AI summaries, and optional fully offline on-device mode
- [**VeilPress**](https://lukaslabs.top/veilpress) - Browser-local forensic PDF & scanned-document OCR redactor, Auto-PII scanner, and Bates exhibit studio. Files stay in browser RAM using self-hosted WebAssembly (pdf.js, Tesseract.js WASM OCR), works offline as an installable PWA, zero uploads and no account. (freemium, proprietary; free up to 5 pages/PDF)

### Design & Creative

- [**Pic2Vector**](https://pic2vector.com/) - Free browser-local PNG/JPG/WebP→layered SVG converter. Tracing runs on-device with WebAssembly (vtracer); images never uploaded; no account. (proprietary)
- [**BoardEject**](https://github.com/royalpinto007/boardeject) - Local-first open-source Apple Freeform export and archival tool. Board data and assets remain on the user's Mac, with no account or cloud processing required.
- [**DESIGN:OS Studio**](https://github.com/jangtrinh/design-os-studio) - Native desktop design editor that opens and saves .fig files on your device with no account or cloud, and a local MCP server so a coding agent can edit the open file. No telemetry. Free, source-available (PolyForm Shield 1.0.0).
- [**Galta**](https://github.com/aha-labs-hq/galta) - AI canvas in a Chrome or Dia side panel for collecting web references with their sources; canvases, versions and conversations stay on the user's computer and work offline, and an agent (ChatGPT through Codex, or Claude Code) is optional. Open source (AGPL-3.0).
- [**LocalSR**](https://github.com/HerRei/local-upscale) - Desktop and phone app that upscales and restores photos and videos with AI models running on the device. Files are never uploaded and there is no account; models download once, then it works offline. MIT
- [**Penpot**](https://github.com/penpot/penpot) - Open-source design and prototyping platform (local-first capable)
- [**Quick Image Kit**](https://quickimagekit.com/) - Browser-local image compressor, resizer, converter, cropper and favicon generator, with exact-KB presets and exam photo/signature workflows. Files never leave the device and no account is required. (proprietary)
- [**Stayput**](https://stayput.dev/) - Image, PDF, audio and video tools (convert, compress, trim, remove backgrounds) that run in the browser, so files stay on the device and are not uploaded. Works offline after one visit (AI-model tools need one online run first), with no account and a self-hosted, cookie-free usage counter. Open source (MIT).
- [**Story Loom**](https://hannes-software.com/story-loom/) - Offline Fountain and Final Draft (.fdx) screenplay editor with bundled local multi-character stereo table reads and formatted PDF export.
- [**tldraw**](https://github.com/tldraw/tldraw) - Infinite canvas SDK with local-first multiplayer
- [**ToHD**](https://tohd.video/) - Browser-local AI video upscaler that turns 360p and 480p clips into 720p or 1080p with Real-ESRGAN on the user's own GPU through WebGPU; the video stays on the device and no account is needed. The in-browser engine is open source (MIT), optional cloud processing is paid. (proprietary, free in the browser)

### Development Tools

- [**Linear**](https://linear.app/) - Issue tracking with exceptional offline support (proprietary)
- [**Claw Task Hub**](https://github.com/Catfish-75/claw-task-hub) - Local-first, SQLite-backed task hub for AI agents and agentic harness workflows
- [**Chat Export**](https://github.com/svergio/chat-export-server) - Local-first MCP + Chrome extension for exporting and driving logged-in LLM chats on 127.0.0.1 with no vendor API cloud (MIT)
- [**Tree Ring Memory**](https://github.com/TerminallyLazy/Tree-Ring-Memory) - Local-first, SQLite/FTS-backed memory lifecycle CLI/TUI for AI agents with explicit recall, redaction, deletion, audit, consolidation, and JSON export.
- [**kgai**](https://github.com/kgaidev/kgai) - Local-first, append-only decision memory for AI dev teams; Claude Code plugin plus kg CLI, syncs through your own S3 bucket (MIT)
- [**CompozyOS**](https://github.com/compozy/compozy) - Local-first agent operating system with loops, schedules, shared memory and approvals (MIT)
- [**YYLO**](https://github.com/yylo-dev/yylo) - Local-first, git-native orchestrator for AI coding agents: Kanban, tasks and receipt-backed evidence stored in the repo, typed merges across agent worktrees, no cloud (MIT)
- [**Radicle**](https://github.com/radicle-dev/radicle-interface) - P2P code collaboration built on Git
- [**Seqora**](https://seqora.dev/) - Desktop client for PostgreSQL, MySQL, MariaDB and SQLite. Connections and query history stay in an encrypted store on your disk, with no account and no cloud sync (proprietary, free plan with paid Pro)
- [**sqlite-graph-memory**](https://github.com/tonydzi/sqlite-graph-memory) - Agent memory over your own markdown or Obsidian notes, kept in one local SQLite file with wikilinks as the graph; serves Claude Code, Cursor and Codex over MCP. MIT.
- [**Wayfarer**](https://wayfarer.ashwinsathian.com) - API client that opens in a browser tab. Collections, history and an encrypted secrets vault stay in IndexedDB, it loads offline after one visit, and there is no account or backend (MIT)

### Communication

- [**Secure Scuttlebutt**](https://github.com/ssbc/ssb-server) - P2P communication protocol and social network
- [**Berty**](https://github.com/berty/berty) - Privacy-first messaging app with offline-first capabilities

### Health & Fitness

- [**Biomarker Tracker**](https://github.com/ai-2070/biomarker-tracker) - Desktop app for tracking blood tests and body measurements over the years. Each person is a folder on your computer, with no account or cloud backend (MIT)
- [**CuidaLocal**](https://github.com/marcosmmjr2023/kit-organizacao-cuidados) - Offline PWA for family care coordination. Appointments, medications, contacts, and notes stay in browser local storage, with no account or backend
- [**nobro.app**](https://nobro.app/) - Minimalist offline-first workout program tracker. State and editable program live in localStorage, no backend. PWA, 11 locales
- [**OpenMat Live**](https://openmatlive.com/) - Offline-first US high school folkstyle wrestling tournament platform (live brackets, matside scorekeeping, and HDMI TV scoreboards) storing signed tournament snapshots in browser DuckDB-Wasm OPFS and syncing over LAN/WebRTC when gym Wi-Fi drops. No spectator accounts required.

### Games & Tabletop

- [**Gnasher's Grimoire**](https://longislanddungeonmaster.com/grimoire) - Dungeon Master's screen for tabletop D&D in a single HTML file that runs offline with no server and no account; bundles the SRD 5.2.1, a combat tracker and a battle map with fog, and imports PDFs, Markdown and Obsidian vaults (free, proprietary)
- [**Parlour**](https://github.com/braedonsaunders/parlour) - Card table with nineteen games that runs in the browser or as a Tauri desktop app with no backend and no account; solo play against bots works fully offline, friend rooms connect peer-to-peer over end-to-end encrypted WebRTC, and profile, stats and rivalries stay on the device (MIT)
- [Dental Ark](https://hannes-software.com/dental-ark/) - Local-first offline dental clinic management desktop application (patients, appointments, FDI tooth charting, billing, and local backups with zero cloud subscription; Windows & Linux, free Community Edition).

## Frameworks & Platforms

### Full-Stack Frameworks

- [**ElectricSQL**](https://github.com/electric-sql/electric) - Local-first sync layer for Postgres with React hooks
- [**Jazz**](https://github.com/gardencmp/jazz) - Instant sync with collaborative values as the core primitive
- [**Replicache**](https://github.com/rocicorp/replicache) - Fast, easy local-first with optimistic UI
- [**PowerSync**](https://github.com/powersync-ja/powersync-js) - Real-time sync layer for SQLite on edge/mobile
- [**Triplit**](https://github.com/aspen-cloud/triplit) - Full-stack database with built-in sync and optimistic updates
- [**Verdant**](https://github.com/a-type/verdant) - Framework for local-first React applications
- [**VLCN (cr-sqlite)**](https://github.com/vlcn-io/cr-sqlite) - Convergent, replicated SQLite for distributed apps
- [**Zero**](https://github.com/rocicorp/zero) - Local-first, reactive database sync for TypeScript
- [**Pulsify**](https://pulsify.cloud) - Typed CRDT documents for TypeScript, with local persistence (IndexedDB, Electron, Tauri) and sync through a self-hosted server (PostgreSQL, SQLite, RocksDB) or the managed Pulsify Cloud. Apache-2.0 ([repo](https://github.com/Gin-Quin/pulsify))
- [**Ditto**](https://github.com/getditto/ditto) - P2P database for edge and mobile (commercial)

### Starter Kits & Boilerplates

- [**DIPLOMATIC**](https://github.com/diplomatic-app/diplomatic) - Zero-to-lofi starter with auth and sync
- [**Socket Supply**](https://github.com/socketsupply/socket) - Framework for local-first P2P applications
- [**Instant**](https://github.com/instantdb/instant) - Client-side database with zero-latency writes

## CRDT Libraries

### Production-Ready

- [**Automerge**](https://github.com/automerge/automerge) - JSON-like CRDT for concurrent editing
- [**Yjs**](https://github.com/yjs/yjs) - High-performance CRDT for shared editing
- [**Loro**](https://github.com/loro-dev/loro) - Reimagined CRDT framework with time-travel and rich-text
- [**diamond-types**](https://github.com/josephg/diamond-types) - Experimental high-performance CRDT

### Specialized

- [**Automerge-Repo**](https://github.com/automerge/automerge-repo) - Batteries-included Automerge with networking
- [**y-crdt**](https://github.com/y-crdt/y-crdt) - Rust port of Yjs
- [**y-sweet**](https://github.com/drifting-in-space/y-sweet) - Yjs sync backend as a service
- [**SyncedStore**](https://github.com/YousefED/SyncedStore) - Yjs with an easy state-based API

## Database Solutions

### Embedded Databases

- [**RxDB**](https://github.com/pubkey/rxdb) - Reactive, offline-first database for JavaScript
- [**PGlite**](https://github.com/electric-sql/pglite) - Lightweight Postgres in WASM for the browser
- [**SQLite WASM**](https://github.com/sqlite/sqlite-wasm) - Official SQLite compiled to WebAssembly
- [**WatermelonDB**](https://github.com/Nozbe/WatermelonDB) - Reactive database for powerful React/React Native apps
- [**absurd-sql**](https://github.com/jlongster/absurd-sql) - SQLite for the web with IndexedDB backend
- [**DuckDB-WASM**](https://github.com/duckdb/duckdb-wasm) - Analytical database in the browser

### Graph & Document Databases

- [**Gun**](https://github.com/amark/gun) - Decentralized graph database
- [**OrbitDB**](https://github.com/orbitdb/orbit-db) - P2P database on IPFS
- [**Fireproof**](https://github.com/fireproof-storage/fireproof) - Embeddable CRDT database with verifiable storage

## Sync & Networking

### Sync Engines

- [**Automerge-Repo**](https://github.com/automerge/automerge-repo) - Complete sync solution for Automerge
- [**Partykit**](https://github.com/partykit/partykit) - Multiplayer infrastructure with local-first patterns
- [**Liveblocks**](https://github.com/liveblocks/liveblocks) - Real-time collaboration infrastructure
- [**Evolu**](https://github.com/evoluhq/evolu) - Local-first platform with E2E encryption
- [**ZamSync**](https://github.com/Etoile-Bleu/ZamSync) - Offline-first WAL sync engine in Rust for unreliable networks. HLC ordering, Version Vector deduplication, mTLS, ChaCha20-Poly1305 encryption at rest, static binary for ARM/IoT.
- [**Offline-first Cache Sync**](https://github.com/cherrypick-agency/synchronize_cache) - Offline-first Flutter/Drift sync engine using an outbox, push/pull, and configurable conflict resolution.
- [**OpenLFCP**](https://openlfcp.org) - Open protocol for local-first sharing of a piece of a document between apps: changes are end-to-end encrypted and signed on the device, and the relay server stores only ciphertext. TypeScript and Rust SDKs over Automerge, self-hostable server. Apache-2.0.
- [**HoldSend**](https://github.com/zyakuhq/holdsend) - Outbox library that keeps what a person writes on the device while offline and publishes each item exactly once when the connection returns, with one idempotency key per item. Web (IndexedDB) and React Native stores, early (0.2), Apache-2.0.

### P2P Protocols

- [**Hypercore Protocol**](https://github.com/hypercore-protocol/hypercore) - Distributed append-only log
- [**IPFS**](https://github.com/ipfs/ipfs) - P2P hypermedia protocol
- [**libp2p**](https://github.com/libp2p/js-libp2p) - Modular P2P networking stack
- [**NET**](https://github.com/ai-2070/net) - End-to-end encrypted mesh where every device is an equal peer, with no server or coordinator. Nodes discover each other by capability and exchange events, typed RPC and durable logs, including from a browser tab over WebRTC (MIT OR Apache-2.0)
- [**WebRTC**](https://webrtc.org/) - Direct peer-to-peer communication in browsers
- [**Hyperswarm**](https://github.com/hyperswarm/hyperswarm) - P2P networking stack

## Authentication & Authorization

- [**Lucia**](https://github.com/lucia-auth/lucia) - Simple, flexible auth for TypeScript
- [**NextAuth.js**](https://github.com/nextauthjs/next-auth) - Authentication for Next.js with offline support
- [**Clerk**](https://clerk.com/) - Modern auth with offline-first capabilities
- [**Amplify Auth**](https://github.com/aws-amplify/amplify-js) - AWS authentication with offline support

## File Systems & Storage

### Virtual File Systems

- [**BrowserFS**](https://github.com/jvilk/BrowserFS) - Unix-like file system for the browser
- [**Filer**](https://github.com/filerjs/filer) - POSIX-like file system for browsers
- [**LightningFS**](https://github.com/isomorphic-git/lightning-fs) - Simple file system for isomorphic-git

### Storage Abstractions

- [**localforage**](https://github.com/localForage/localForage) - Offline storage with simple localStorage API
- [**idb**](https://github.com/jakearchibald/idb) - IndexedDB wrapper with promises
- [**Dexie.js**](https://github.com/dexie/Dexie.js) - Minimalistic IndexedDB wrapper
- [**IndexedDB API**](https://developer.mozilla.org/en-US/docs/Web/API/IndexedDB_API) - Native browser storage

## Developer Tools

### Debugging & Monitoring

- [**Automerge DevTools**](https://github.com/automerge/automerge-devtools) - Chrome extension for Automerge
- [**Y-WebRTC Monitor**](https://github.com/yjs/y-webrtc) - Network monitor for Yjs

### Testing

- [**fake-indexeddb**](https://github.com/dumbmatter/fakeIndexedDB) - IndexedDB implementation for testing
- [**MSW**](https://github.com/mswjs/msw) - API mocking for offline scenarios

### CLI Tools

- [**isomorphic-git**](https://github.com/isomorphic-git/isomorphic-git) - Pure JavaScript Git implementation
- [**sql.js**](https://github.com/sql-js/sql.js) - SQLite compiled to JavaScript

## Educational Resources

### Tutorials & Guides

- [**localfirstweb.dev**](https://localfirstweb.dev/) - Comprehensive local-first web guide
- [**CRDT.tech**](https://crdt.tech/) - Educational resource on CRDTs
- [**Automerge Tutorial**](https://automerge.org/docs/tutorial/) - Official Automerge guide

### Community

- [**Local-First Web Discord**](https://discord.gg/localfirst) - Active community discussions
- [**lofi.so**](https://lofi.so/) - Links and resources for local-first software

### Example Apps

- [**Automerge Examples**](https://github.com/automerge/automerge/tree/main/examples) - Official examples
- [**Yjs Demos**](https://github.com/yjs/yjs-demos) - Various Yjs implementations
- [**Jazz Examples**](https://github.com/gardencmp/jazz/tree/main/examples) - Jazz framework demos

## Related Projects

### Curated Lists

- [**schickling/awesome-local-first**](https://github.com/schickling/awesome-local-first) - Another awesome list
- [**zhongkechen/awesome-local-first**](https://github.com/zhongkechen/awesome-local-first) - Additional resources
- [**radical-data/awesome-local-first**](https://github.com/radical-data/awesome-local-first) - Focus on data sovereignty

### Research Groups

- [**Ink & Switch**](https://www.inkandswitch.com/) - Research lab exploring local-first concepts
- [**Martin Kleppmann**](https://martin.kleppmann.com/) - Academic research on CRDTs and distributed systems

---

## Contributing

Contributions welcome! Star the repo, then read the [contribution guidelines](CONTRIBUTING.md) before opening a pull request. All participants are expected to follow the [Code of Conduct](CODE_OF_CONDUCT.md).

## License

[![CC0](https://mirrors.creativecommons.org/presskit/buttons/88x31/svg/cc-zero.svg)](https://creativecommons.org/publicdomain/zero/1.0/)

To the extent possible under law, the contributors have waived all copyright and related rights to this work.
