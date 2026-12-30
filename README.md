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

- [**Can**](https://can.zeeland.studio/) - Local-first infinite canvas for notes, documents, images, flowcharts, and mind maps on Web (IndexedDB) and macOS (SQLite), with a built-in MCP server and embeddable React SDK; no account required. (proprietary, free)
- [**DrawMini**](https://drawmini.com) - Free Paint 11 layout drawing app in the browser for people without Windows. Work is saved locally, it installs as a PWA and needs no account. (proprietary, free)
- [**PDFOnce**](https://pdfonce.app/) - 48 browser-local PDF tools (edit, merge, compress, sign, redact, WASM OCR) that process files entirely on your device with zero uploads; no account required. (proprietary, freemium)
- [**ImgFlow**](https://imgflow.taoliapp.com/en/) - Free browser-local image compressor and converter (PNG/JPG/HEIC/WebP/AVIF, target-size compress). Files never leave the device; no account required. (proprietary)
- [Persona](https://github.com/jayamitkatariya/personacli) - Local-first personal workspace: notes, tasks and AI chat. Plain markdown files, no accounts, no cloud. MIT.
- [**Renewal Brake**](https://latchanddial.gumroad.com/l/renewal-brake) - Single-file offline browser workspace for tracking SaaS renewal dates, notice-period cutoffs, and seat utilization with local CSV/JSON export and zero cloud accounts or telemetry. (proprietary, commercial)
- [**Skykeep**](https://github.com/YashwanthKamireddi/Skykeep) - Desktop apps for iCloud Notes, Reminders, Calendar, Contacts, Drive and Photos on Linux and Windows. The whole library lives on the device and edits made offline sync later. GPL-3.0.
- [Tiny Day](https://github.com/royalpinto007/Tiny-Day) - Offline-first daily planner for Android (React Native/Expo): no accounts, no cloud, no analytics. Plain-language planning, gentle timeline, focus timer, one-tap replanning. MIT.
- [Helicon](https://apps.apple.com/app/id6811677202?pt=125973633&ct=gh-localfirst) - PDF and EPUB reader for iPad and iPhone with notes pinned beside the line. Books and notes stay on the device and in your own iCloud: no account, no server. Proprietary, free.

- [**Abacvia**](https://abacvia.com/) - Local-first personal finance toolkit: 29 calculators (budgeting, debt payoff, FIRE, LP optimizers, tax-aware portfolio rebalancing), editable XLSX templates, and an IndexedDB expense tracker with CSV/JSON backup. Calculator inputs never leave the browser and everything works offline as a PWA; optional account sync is available for the expense tracker only. (proprietary, free)
- [**Actual**](https://github.com/actualbudget/actual) - Privacy-focused personal finance management
- [**Amazon EU/UK VAT Invoice Auditor**](https://amazon-vat.metamirror.club/?utm_source=github&utm_medium=directory&utm_campaign=awesome_local_first_20261229) - Browser-local Chrome extension that audits Amazon EU/UK VAT invoices, deduplicates PDFs with SHA-256, and exports accountant-ready ZIP/CSV bundles directly on-device with zero server uploads ([Chrome Web Store](https://chromewebstore.google.com/detail/ligpmhcimochonjakjcbgohdoojckjgg?utm_source=github&utm_medium=directory&utm_campaign=awesome_local_first_20261229)). (proprietary, commercial)
- [**AFFiNE**](https://github.com/toeverything/AFFiNE) - Next-gen knowledge base combining planning, sorting, and creating. Open-source Notion alternative
- [**Anytype**](https://github.com/anyproto/anytype-ts) - Local-first, P2P knowledge management and collaboration tool
- [**Appbooks**](https://oktaspot.com/appbooks/) - Turns App Store Connect financial reports and Google Play earnings reports into a balanced double-entry book with CSV, Xero and QuickBooks exports. Parsing and the ledger run in the browser (Rust compiled to WebAssembly) and files are never uploaded; there is no sync or account. (proprietary, freemium)
- [**Bangle.io**](https://github.com/bangle-io/bangle-io) - Web-native markdown note-taking app with local storage
- [**Bank–invoice CSV Workpaper**](https://github.com/gard-ops/bank-invoice-csv-reconciler) - Matches bank and invoice CSVs in a standalone offline HTML file, preserves ambiguous cases for review, and exports a workpaper without uploads or an account. Free, MIT; a paid saved-profiles/history edition is planned but unavailable.
- [**BaseHalf**](https://github.com/Pointa-Labs/basehalf) - Opens a folder as a canvas where every file is a card, with AI agents working beside it on the same files. The folder is the only storage: connections are lines of text in Markdown notes, with no account and no server. macOS. Open source (Apache-2.0).
- [**Blackboard Text**](https://github.com/Piwqust/blackboard) - Notes app for Chrome and Edge with drawing on top of the text, as an installable web app that works offline after the first visit or as an unpacked extension. Pages stay in the browser's IndexedDB with no account or sync, and only an optional short link uploads a copy of the page you share. Open source (MIT).
- [**BaseStudio**](https://basestudio.dev/?utm_source=github&utm_medium=referral&utm_campaign=basestudio_launch&utm_content=awesome_local_first) - Desktop database app for macOS, Windows and Linux that stores records as Markdown notes or in one SQLite file, with an MCP server and a command line. No account. (proprietary, freemium)
- [**Bookmark Health Master**](https://bhm.geoscore.help/) - Local-first Chrome extension (MV3) for cleaning dead bookmarks (HEAD, Range-GET, and Cloudflare DoH verification), auto-clustering developer links across 16 tech ecosystems, and restoring changes with one-click atomic rollback. All bookmark data stays on-device with no account or telemetry ([GitHub](https://github.com/qq136692547-cmyk/bookmark-health-master), MIT, freemium).
- [**BelegTresor**](https://belegtresor.com/) - Browser-local viewer and validator for German ZUGFeRD, Factur-X, and XRechnung (EN 16931) e-invoices with PDF-vs.-XML discrepancy detection and DATEV EXTF-700 export. Invoices stay in browser memory under Content-Security-Policy connect-src 'none' with no account or upload; client-side source is on GitHub (MIT). (commercial, freemium)
- [**Bracemark**](https://bracemark.com) - Bookmark manager for the web, iOS, Android and browsers. The library is stored on each device and opens, searches and saves edits offline; an account syncs it between devices with end-to-end encryption. Source on GitHub (AGPL-3.0). (commercial, freemium; free up to 200 links)
- [**BriskToolkit**](https://brisktoolkit.com/) - Suite of 20 zero-upload, deterministic browser micro-tools for trades, education, compliance, healthcare ops, and craft. Calculations and file exports run locally in browser memory or localStorage with no account required. (proprietary, freemium; single jobs free)
- [**CAMTrueUp**](https://effe88.github.io/camtrueup/) - Offline commercial real estate NNN and CAM reconciliation engine that converts QuickBooks, Xero, AppFolio, and Buildium ledger CSVs into formula-linked Excel true-up workbooks and flags CapEx exclusions, vacancy gross-up errors, and cap breaches. Runs entirely in the browser with zero server uploads or accounts. (commercial, freemium; free sample and single-suite reconciliation)
- [**ChatFerry**](https://chatferry.app/) - Exports all WhatsApp chats from an Android backup to PDF and TXT. Decryption and PDF creation run in the browser, and the backup, key and messages are never uploaded. (proprietary, commercial, 5 chats free)
- [**Clippy Vision**](https://github.com/protocorn/clippy-vision) - Local screen-memory assistant that watches your windows, clipboard, and screenshots to answer questions about your own activity history. 100% local, no cloud.
- [**ContextFlow**](https://github.com/PengheLiu/ContextFlow) - Local-first Chrome reading workbench and optional macOS/Windows companion for zero-DOM web highlighting (CSS Custom Highlight API), margin notes, and an offline IndexedDB Reading Library with 32 MB JSON backup and direct `obsidian://new` handoff. Optionally syncs each article continuously to plain `.md` files in Obsidian or local folders—or updates documents in SiYuan Notes via its local Kernel API—and invokes local CLI agents or Ollama with separately configured read/write directories and no cloud account or telemetry. Open source (MIT).
- [**Coupang Receipt & Expense Reconciler**](https://coupang.metamirror.club/coupang-receipt-expense-guide.html) - Browser-local Chrome extension that reconciles Coupang purchase histories and split-shipment receipts into Excel/CSV directly on-device for Korean VAT filing, with zero cloud uploads or accounts ([Chrome Web Store](https://chromewebstore.google.com/detail/ogakjogenpophdfifgppijpebigeoinb)). (proprietary, commercial)
- [**Cozy**](https://cozyjournal.app/) - Journal for Mac, Windows and iPhone that keeps every entry as a Markdown file with YAML frontmatter on your own disk. No account and no AI; it works offline, and syncing is any folder you already use, such as iCloud Drive or Dropbox (commercial, pay once).
- [**Cuewise**](https://cuewise.app/) - New tab extension for goals, Pomodoro sessions and flashcards, stored on the device with optional end-to-end encrypted sync (MIT).
- [**cv.cm Speech to Text**](https://cv.cm/en/speech-to-text/) - Browser transcription of audio and video with Whisper (99 languages, TXT, SRT and VTT export, microphone recording). The model downloads once and runs on the device through WebGPU or WebAssembly, so files are never uploaded and no account is needed. (proprietary, free)
- [**Deckloud Calendar**](https://deckloud.com/calendar/) - Saves appointments and tasks on your device so they work offline, then sends changes to your own CalDAV server when online. Runs on iPhone, iPad, Android, Mac, Windows and Linux. (proprietary, freemium)
- [**DailyVox**](https://getdailyvox.com/?utm_source=awesome-local-first&utm_medium=listing) - Voice journal for iPhone, iPad and Android that transcribes speech on the device, so there is no account and no server. Nothing syncs unless you turn on iCloud, and the Android app requests no internet permission. (free; app code MIT, Twin engine proprietary)
- [**DeepOwn**](https://deepown.app) - Local-first encrypted data vault for personal and work data, with direct device-to-device sync over a local network across iOS, iPadOS, macOS, Android, Windows, and Linux. No central cloud server or account required. (proprietary, freemium).
- [**dohc**](https://github.com/dohchq/dohc) - Desktop app for managing and sharing personal apps. Your apps, data and documents are stored on your computer, and you can share them through a server. Free and no account needed. Early alpha (AGPL-3.0).
- [**echo99**](https://www.echo99.app/) - Records calls on macOS and generates speaker-labelled transcripts and summaries on-device. Recordings and notes stay on the Mac. (proprietary, free)
- [**EchoTalk**](https://alisolphp.github.io/EchoTalk/) - Privacy-first offline shadowing practice PWA. All recordings stored locally, AI pronunciation feedback.
- [**EvenThen**](https://eventhen.app) - Web app for starting a task you're avoiding, with one small first step and a two-minute timer. Your history lives in the browser's IndexedDB and can be exported to a file, with no account. (proprietary)
- [**Exhibit**](https://chatexhibit.me/) - Mac app that turns iMessage, SMS, WhatsApp, Signal and Telegram conversations into one dated, page-numbered PDF for court. It reads the messages on the Mac with no account and no upload, and works offline after license activation (commercial, pay once).
- [**FacturCheck**](https://lightkittools.site/facturcheck/) - Browser-local deterministic validator and XML generator for European EN 16931, German XRechnung 3.0.2 & ZUGFeRD, French Factur-X, and Belgian Peppol BIS Billing 3.0 invoices with integer-cent VAT reconciliation and XXE-hardened parsing. All validation in the browser runs on-device with zero server uploads and no account required; companion local validator and MCP server is open source ([MIT](https://github.com/Zhangxiancheng63/facturcheck-mcp)), with optional paid hosted API and PDF/A-3 tiers. (commercial, freemium)
- [**FileOnTap**](https://fileontap.com/) - Browser-local image and PDF conversion; supported files stay on-device and no account is required.
- [**Finrowly**](https://finrowly.com) - Converts bank statement, credit card, invoice and receipt PDFs into Excel or CSV inside the browser tab; the file is parsed on the device and never uploaded, and no account is needed to try it. Text-based statements only, US-style date-led layouts are the reliable case. (proprietary, freemium)
- [**Flow Notes**](https://inchigor.com/flow-notes/) - Notes in a chat with yourself, stored locally on macOS and Android with optional end-to-end encrypted sync. Free and open source (MIT).
- [**Focus Flow**](https://github.com/w3ziqv/focus-flow) - Local-first Pomodoro timer with procedural ambient soundscapes, session goals, and offline data export. All data stays in localStorage/IndexedDB with zero network requests. PWA with WCAG AAA themes.
- [**Foldmark Studio**](https://github.com/abdullahhassan5147-ops/foldmark-studio) - Local-first context engine that turns your own documents and code into cited, token-budgeted packages for AI chats and agents (CLI and MCP), with secret/PII masking and an audit log; nothing leaves the device. Open source (MIT).
- [**Focus Sprint**](https://zhukovskyi.space/apps/focus-sprint/) - Focus timer for iPhone and Android: pick one small step, run a short sprint, and block distracting apps while it runs. Tasks, sprints and stats stay on the device, with no account and no server; only in-app purchases go through the app store. (proprietary, freemium)
- [**GoalTracker Online**](https://goaltracker.online/?ref=awesome-local-first) - Free goal tracker that keeps goals in your browser's local storage, with JSON backup and no account. (proprietary)
- [**Keepall**](https://www.keepall.app) - Personal library for links, notes, images, videos and PDFs. Everything is stored in the browser's IndexedDB with no account, works offline as an installable web app, and saves from a Chrome extension; AI agents can reach it through an end-to-end encrypted MCP relay. Open source (MIT).
- [**Kanban Pro**](https://goodguyapps.com/) - Markdown project manager for macOS, Windows and Linux that keeps every ticket as a Markdown file with YAML frontmatter in a folder you choose, with Board, List, Calendar, Gantt and Docs views, no account and no server; boards sync through iCloud Drive, Dropbox, OneDrive or Git, and a bundled `kp` CLI and MCP server let AI coding agents work the same files. (proprietary, free)
- [**HearYou Voice**](https://gethearyou.com) - Offline voice dictation for Windows 10/11 that types text at the cursor in any app; speech recognition runs locally on the PC, so it works offline. (commercial, pay once)
- [**GSD Task Manager**](https://github.com/vscarpenter/gsd-task-manager) - Eisenhower matrix task manager that stores tasks in the browser's IndexedDB and works offline as a PWA. Multi-device sync is optional and uses PocketBase, either the hosted service or a self-hosted Docker stack. MIT.
- [**Kando boards**](https://kando.here) - Local-first project board that runs in the browser with no account and works offline as a PWA, with an optional AGPL-3.0 self-hosted Go+SQLite server (free, no user limit), Trello import, and a built-in MCP server. Source: [Nom-nom-hub/kando](https://github.com/Nom-nom-hub/kando).
- [**KeepFirst: Photo Cleaner**](https://keepfirst.app) - Photo and video cleanup app for iOS: you choose what to keep, and the rest moves to an in-app Review Bin until you confirm the deletion. Processing and app state stay on the device, with no account or cloud upload. (proprietary, freemium)
- [**KeepThread**](https://keepthread.jianlanzhiwei.com) - Browser-local Chrome and Edge extension that syncs ChatGPT, Claude, Gemini, Perplexity, DeepSeek, Grok, Kimi, and GLM chats directly into a local Obsidian Vault or Markdown folder via the File System Access API. Merges continued threads in-place without overwriting handwritten notes, custom YAML, or backlinks, with local IndexedDB search and no cloud backend or account. (proprietary, freemium)
- [**Kerno EPUB Reader**](https://readkerno.com) - Browser and installable PWA reader for EPUB, PDF, FB2, MOBI/AZW3, and CBZ files that works offline. Books stay on the device with no account, sync is optional and end-to-end encrypted, and highlights export to Markdown. (proprietary, freemium)
- [**Knovum**](https://github.com/madebyzan/knovum) - A local-first AI knowledge workspace that turns scattered notes, PDFs and recordings into connected knowledge, cited answers and finished work. Answers cite the exact page, paragraph or timestamp, and a citation is marked stale when its source is edited. Transcription, OCR and vector search run on the machine after their models are downloaded. macOS and Windows. Open source (MIT).
- [**Koru**](https://github.com/koruworks/mono) - Native desktop workspace for notes, docs and files that keeps data on your device and needs no account. Windows and macOS, built in Rust. Open source (MPL-2.0).
- [**Kuku**](https://kuku.mom) - Open-source local-first Markdown workspace with AI-assisted edits, backlinks, graph navigation, and optional encrypted sync
- [**Kurn**](https://github.com/carlosmazzei/Kurn) - Local-first meeting recorder for iPhone and iPad with on-device transcription, speaker diarization, and summaries via Apple Intelligence on supported devices; optional cloud providers use your own credentials. No account or developer-hosted backend required. (MIT)
- [**Lector**](https://lector.page) - Android ebook and audiobook reader for EPUB, PDF, FB2, TXT, and OPDS libraries that runs 29 text-to-speech voices on the device across 11 languages, with word-level highlighting and `.m4a`/`.wav` audio export. All text processing and library storage stay on the device, with no account or cloud upload. (proprietary, freemium)
- [**Lidless**](https://github.com/Yang-YTY123/screen-off-keep-awake) - Turns off the laptop's internal panel while the machine stays fully awake, so long-running local jobs are not interrupted; any key restores the screen without locking it.
- [**Live Recorder Studio**](https://studio.ianlab.net.eu.org/) - Windows app that previews and records TikTok LIVE streams to local MP4s, with auto-record and trimming. (MIT)
- [**Lixity**](https://lixity.de/) - Local manuscript workspace for writers and editors; compare chapter rhythm and keep research dossiers beside the draft. Offline, open source (AGPL-3.0).
- [**LocalPDF Studio**](https://tryouraitools.com/tools/local-pdf-studio/) - Browser-local PDF utility for compressing files under exact MB targets, visually signing with 200-DPI flattening, merging, splitting, and converting pages to images without server uploads or accounts. (proprietary, freemium)
- [**Logseq**](https://github.com/logseq/logseq) - Privacy-first, open-source knowledge base with bidirectional linking
- [**Lydie**](https://github.com/lydiehq/lydie) - Writing app for web and Mac that works on a folder of plain Markdown files, with Notion-style blocks, wiki links and databases. Local mode needs no account and sends nothing anywhere; an optional cloud (closed source, not end-to-end encrypted) adds sync and real-time collaboration. Open source (AGPL-3.0).
- [**MailLedger**](https://mailledger.newideas.cc/) - Browser-local Chrome, Edge, and Firefox extension that extracts Gmail invoice PDFs and currency-split QuickBooks/Xero CSVs directly inside the browser with no external OAuth server, account, or cloud upload; companion [query templates and scripts](https://github.com/ijuaner/gmail-invoice-tax-kit) are MIT-licensed. (proprietary, freemium)
- [**md2nativedocx**](https://md2nativedocx.com/) - Converts Markdown to Word and back, with Mermaid and PlantUML diagrams as editable Word shapes. Files are converted on the device, in the browser or in VS Code, with no account and no upload; the converter keeps working with the network off once loaded. ([GitHub](https://github.com/nicolasbridelance/md2nativedocx)) CC0-1.0.
- [**minulo**](https://minulo.app/en/) - iPhone and Android app that hides Instagram Reels and YouTube Shorts while keeping DMs and regular videos. Settings and hiding stay on the device, you sign in on each network's own page, and only anonymous usage stats are sent. Proprietary, freemium (you can hide Reels and Shorts for free).
- [**MyAgents**](https://github.com/hAcKlyc/MyAgents) - Native Tauri 2 desktop AI agent workbench for macOS and Windows that turns local folders into agent workspaces with plain-file memory, offline voice recording/transcription, and local script-triggered tasks (`Command Detector`) across Claude Agent SDK, DeepSeek Harness, Codex, and local CLIs. Workspaces, history, and execution stay on-device with no account required; optional E2EE multi-device sync (AgentNet) and collaborative spaces are available ([Website](https://myagents.io)). Open source (Apache-2.0).
- [**Nostos**](https://github.com/Christian-Gennari/Nostos) - Local-first reading environment and digital study bridging EPUB/PDF reading, marginalia, audiobooks, and connected notes. SQLite storage, no accounts, no telemetry (GPL-3.0)
- [**Nuttle**](https://github.com/shiyue1250/nuttle) - Desktop app for macOS and Windows that keeps what you read and discuss (posts with full reply trees, group chats, video transcripts, email and local files) in one searchable library on your computer, and serves it to Claude Code, Codex and other AI agents through a local MCP server. No login needed for the core app; sync between your computers is optional and encrypted. Open source (AGPL-3.0).
- [**Nyxiontech PDF Tools**](https://tools.nyxiontech.com) - Browser PDF and image tools (merge, split, compress, sign, fill forms, redact, convert, OCR in English and Polish) with no backend, so files are never uploaded and no account is needed. A Windows build runs the same tools with no network at all. Open source (AGPL-3.0).
- [**Obsidian**](https://obsidian.md/) - Powerful knowledge base on top of local markdown files
- [**Obsidian Business OS**](https://github.com/incredible-one/obsidian-business-os) - Plain-Markdown Obsidian starter vault for small-company operations (rules, clients, projects, finance, routines, and templates) stored locally with zero cloud dependency or required plugins, with optional human-in-the-loop AI agent workflows. Open source (MIT).
- [**Off Grid AI Desktop**](https://github.com/off-grid-ai/OGAD) - Private AI assistant for macOS, Windows and Linux that runs models on your own computer: chat, image and video generation, file search, voice dictation and meeting notes. No account and no cloud; works offline once models are downloaded. Open source (AGPL-3.0), with an optional Pro upgrade (commercial, pay once).
- [**PageToMD**](https://microsoftedge.microsoft.com/addons/detail/oeffejidgackdoldkcnkekgbmcpmbmdd) - Microsoft Edge extension that clips web pages, including WeChat articles, to clean Markdown entirely in the browser: no account, no uploads, works on the page you already have open. Free tier covers 3 conversions a day. (proprietary, freemium)
- [**PaperAloud**](https://paperaloud.xiaomidi.fun/) - Offline academic PDF text-to-speech reader that parses multi-column papers locally and strips citations, headers, and URLs before synthesizing speech on-device via Kokoro-82M (WebGPU/WASM). PDFs stay in browser storage with no account, cloud upload, or telemetry in the reader app; free for 3 papers, with an optional one-time $24 unlock. (commercial, pay once)
- [**PDF Guard**](https://getpdfguard.com) - Browser-based PDF editor: edit text, sign, merge and redact PDFs with all processing and storage on the device. Works offline, no account. Proprietary, freemium.
- [**Offline Micro-Tools**](https://github.com/qiuaoyang2655-png/offline-micro-tools) - Three zero-dependency, single-file offline HTML utilities (SheetForge RFC-4180 CSV cleaner/deduper, Resume2Site, InvoiceForge) with EN/中文 UI toggle and zero uploads (MIT Lite; optional one-time Pro editions).
- [**Offline.Ltd**](https://offline.ltd/) - Personalized single-file HTML tools forged to your life. One purchase, one HTML file you own and run fully offline forever; no account, no cloud, no phone-home. (commercial, pay once)
- [**Open POS**](https://github.com/onepiece92/openPOS) - Point-of-sale app and cash register for small shops, cafes and food trucks on Android and iOS. Sales, products and customers are stored on the device, it runs without internet, and it has no account, subscription or ads. Open source (MIT).
- [**Paulatim**](https://paulatim.xkzxntdhvk.chatgpt.site/example-day) - Offline Windows planner that shows an optional check-in beside one suggested task and explains why it came next. Records stay on the device and can be exported as JSON (commercial).
- [**PayoutZero**](https://effe88.github.io/payoutzero/) - Browser-local e-commerce bookkeeping converter that reconciles Etsy, Shopify, Amazon, and Stripe CSV payouts into cent-balanced QuickBooks Online and Xero journal CSVs plus 1099-K Excel workbooks. Enforces zero network uploads (`connect-src 'none'`) and works offline with no account required. (commercial, freemium; free preview and single-period export)
- [**PDF Metadata Remover**](https://pdfmetadataremover.com/) - Browser-local tools for inspecting and removing common PDF metadata and cleaning supported image EXIF without uploading selected files. (proprietary)
- [**PDFNova**](https://pdfnova-desk.pages.dev/) - Browser PDF tools (merge, split, compress, rotate, crop, delete pages, sign, watermark, PDF to image or text) in English and Arabic. Files are read by the page and never uploaded, no account is needed, and a service worker keeps tools you have opened working offline. (proprietary, free)
- [**Polery**](https://polery.com/) - Local-first browser Office suite (Word, Excel, PowerPoint, PDF) with zero uploads by default, byte-preserving OOXML edits verifiable locally via CRC-32, and an optional OAuth 2.1 Remote MCP connector.
- [**PortfolioTracker24**](https://portfoliotracker24.com/) - Stock and ETF portfolio tracker that keeps trades in the browser with no account, uses prices you enter yourself, and backs up to an Excel file you keep. Free web version; optional one-time $39 offline Windows app. (proprietary)
- [**PriceGuard for WooCommerce**](https://lightkittools.site/priceguard/) - Browser-local pre-import auditor that checks wholesale supplier XLSX and CSV price updates against a WooCommerce export for negative margins, comma-decimal zero-price traps, pack-size jumps, and stripped Stock columns with zero file uploads and no account required; companion Node.js CLI is open source ([MIT](https://github.com/Zhangxiancheng63/woo-supplier-csv-lint)). (commercial, freemium; free up to 50 SKUs in browser, unlimited CLI)
- [**Remio**](https://remio.ai/) - Local-first AI memory and knowledge base desktop app that parses files, webpages, recordings, emails, messages, images, and notes into local indexes and vectors for faster personal context retrieval.
- [**Rhizo**](https://rhizo.agentsmesh.app/en) - Local-first PDF, EPUB, and Markdown reading workspace with multi-parent concept maps, exact source backlinks, and built-in spaced repetition across Apple, Android, HarmonyOS, and Windows. Data stays on-device with no account required and optional iCloud, WebDAV, or S3 sync. (proprietary, freemium)
- [**Ripple**](https://ripplefocus.github.io/en/) - Local-only focus and parental control for Android and iOS 16+. Blocks short-video feeds while keeping chat. Parent unlock codes and anti-uninstall. No account, no cloud. Free APK/IPA.
- [**Orkas**](https://github.com/Orkas-AI/Orkas) - Open-source desktop AI workforce where a Commander coordinates specialist agents through one chat while conversations, files, agent configuration, and model keys stay on-device
- [**ResumeForge**](https://github.com/magicapple123/ResumeForge) - Local-first AI job-hunting suite: resume generation, job/application tracking, and interview prep. SQLite storage, no cloud, no account (MIT)
- [**ScopeForge**](https://scopeforge.app/) - Open-source, offline-ready B2B scope, proposal, invoice, and client portal suite with 150 templates and 152 global currencies. Runs entirely locally in the browser or as a standalone single-file HTML bundle with optional BYOK sync. (MIT)
- [**Noteelus**](https://github.com/Noteelus/Noteelus) - Offline-first Markdown notes app for macOS, Windows, and Android stored locally on device with live math tables, charts, offline 2D/3D travel maps, Spaces, weekly Agenda, whiteboard, local semantic search, AES-256-GCM encrypted folders, and optional Google Drive sync. AGPL-3.0.
- [**Notesnook**](https://github.com/streetwriters/notesnook) - Privacy-focused, end-to-end encrypted note-taking app
- [**ScopeLens**](https://github.com/livastic-vm1-primary/scope-lens) - Free MIT-licensed English/Korean browser tool for reviewing freelancer project briefs against eight scope topics and exporting on-device Markdown checklists. No account or hosted AI inference required.
- [**Screenpipe**](https://github.com/screenpipe/screenpipe) - Local-first screen and audio history searchable through a timeline, local API, and MCP; source-available under the Screenpipe Commercial License. Raw history stays on-device by default; configured cloud AI, transcription, sync, and integrations can transmit context off-device.
- [**See the Forest Atlas**](https://community.obsidian.md/plugins/seetheforest-atlas) - Desktop Obsidian plugin that renders a local Markdown vault into an offline starfield constellation, exporting a filename-free Personal Knowledge Card PNG and running two canvas mini-games without accounts, telemetry, or edits to vault files. (MIT adapter, proprietary local runtime, free)
- [**Shared Tasks**](https://github.com/openlfcp/obsidian) - Obsidian plugin that shares one section of a note with another person's vault; ticks and edits sync both ways, including after offline edits. The rest of the vault stays local, and shared changes are end-to-end encrypted. Beta, desktop first. Apache-2.0.
- [**Shopify ERP CSV Reconcile**](https://github.com/samlina-iit/shopify-erp-reconcile-cli) - Offline reconciliation of Shopify order and inventory CSVs against ERP exports (missing/extra orders, amount mismatches, inventory drift, P1–P4 grading). Runs 100% locally as a zero-dependency Node.js CLI or in the browser via [rockengineai.com/tools/reconcile](https://rockengineai.com/tools/reconcile), with free CSV/Markdown downloads and no account. (MIT)
- [**SnapApp Tools**](https://snapapp.im/tools) - 25 browser-local openers and converters for work files (Primavera P6 `.xer`, STEP 3D CAD, IFC BIM, AutoCAD DXF, SPSS `.sav`/Stata `.dta`, Parquet, SQLite, EDI X12/EDIFACT, OFX/MT940 bank statements, PCAP/HAR with local secret redaction, Outlook PST/MSG, Access, Visio). Files stay in browser memory with zero uploads and no account required. (proprietary, freemium)
- [**Sponge**](https://sponge.computer) - Read-later library for articles and PDFs. A Mac or Linux computer you control captures a readable copy into a local SQLite library with offline search, highlights and notes, and optional sync is end-to-end encrypted for new libraries. Proprietary, free locally.
- [**Stackboard**](https://github.com/swole/stackboard) - New tab page for Chrome, Edge and Brave that shows the browser's own bookmarks as a board of spaces and stacks. Everything stays in the browser's bookmarks and local storage, with no account and no server, and browser sync carries it between computers. Open source (MIT), with an optional paid tier.
- [**StayLocalKit**](https://staylocalkit.com/) - Browser-local document, image, and audio utilities (PDF merge, split, crop, redact, sign, watermark, e-invoice validation, EXIF removal, image compression, and audio editing) that process files on-device using WebAssembly and Web APIs with no uploads or accounts. (proprietary)
- [**TidGi**](https://github.com/tiddly-gittly/TidGi-Desktop) - Personal knowledge base with Git backup
- [**TiddlyWiki**](https://github.com/Jermolene/TiddlyWiki5) - Self-contained JavaScript wiki
- [**ToolsKo.com**](https://toolsko.com) - Free browser tools (PDF, image, calculators) that run locally in your browser; files are never uploaded. (proprietary)
- [**Toxvas**](https://toxvas.space/) - Infinite canvas for Mac where every card is a plain Markdown file in a folder you own, with a CLI and MCP server so AI agents can read and write the workspace while the app is closed. 7-day free trial, then $9 one-time; no account, no cloud, no telemetry. (proprietary)
- [**Vardgo EU Pay Transparency Diagnostic**](https://www.vardgo.com/pay-transparency/) - Free browser-local EU Article 9 gender pay gap diagnostic and 5% remediation budget simulator. Payroll CSV files are parsed and calculated in the browser and are not uploaded. (proprietary, free)
- [**Volon**](https://github.com/danielgolden/volon) - Plain text, markdown-focused notes app
- [**VoxCarrel**](https://github.com/gemglobalventures/voxcarrel) - Native macOS library manager for audiobooks, ebooks and comics, kept as ordinary folders with a SQLite database on the Mac. No account; online book lookup is optional (AGPL-3.0, with a paid Pro tier)
- [**Weft**](https://wefthours.com) - Time tracker and invoicing app for freelancers who bill by the hour. Entries, clients and invoices are stored in the browser on your own device, it works offline as an installable web app, and there is no account or server for your data. (commercial, pay once; time tracking is free)
- [**Yellow Tomato**](https://yellowtomato.app) - Pomodoro timer and distraction blocker for Chrome, iPhone and iPad. Sessions, tasks, streaks and stats are stored on the device, with no account and no server. (proprietary)
- [**OATS**](https://github.com/ariso-ai/oats) - Open-source macOS meeting-notes app with live transcription, speaker labels, AI summaries, and optional fully offline on-device mode
- [**VeilPress**](https://lukaslabs.top/veilpress) - Browser-local forensic PDF & scanned-document OCR redactor, Auto-PII scanner, and Bates exhibit studio. Files stay in browser RAM using self-hosted WebAssembly (pdf.js, Tesseract.js WASM OCR), works offline as an installable PWA, zero uploads and no account. (freemium, proprietary; free up to 5 pages/PDF)
- [**Yuzool PDF Tools**](https://www.yuzool.com/pdf-tools/) - Browser PDF tools (fill in and sign, merge, compress) that work on the device, so files are never uploaded and no account is needed. (proprietary)
- [**Inboxly**](https://actnow.dev/inboxly) - Native macOS email client with unified inbox, fast local search, keyboard-first triage, and local storage (15-day free trial, one-time purchase, beta, proprietary).
- [**VoxtMini**](https://github.com/hehehai/VoxtMini) - Local-first macOS voice input app using on-device speech and LLM models to transcribe, translate, and rewrite in any app; no cloud or account required ([Website](https://actnow.dev/voxtmini)). Apache-2.0.
- [**Infinity Vaults**](https://www.infinityvaults.com/) - Encrypted vault for iPhone that keeps photos, files, passwords, notes and AI chats on the device. No account or central server required. (proprietary, freemium).
- [**Youtube Advanced Suite**](https://github.com/nicklaunches/youtube-advanced-suite) - Captures your own YouTube Studio channel analytics into a SQLite history on your machine; the dashboard, CSV/JSON/NDJSON export and a read-only MCP server for AI agents all work offline from that local data, and only a capture goes online. Unofficial, not affiliated with YouTube or Google (MIT)
- [**PayDesk Studio**](https://vutantai95.github.io/paydesk-tools/) - Offline-first browser invoicing, bulk EMVCo VietQR, and Web3 crypto payment-link toolkit that runs 100% locally in the browser with zero server uploads or accounts required ([GitHub](https://github.com/vutantai95/paydesk-tools)). MIT / freemium.
- [**Stenografista**](https://github.com/pantafive/stenografista) - macOS call recorder that keeps recordings on the Mac and transcribes them, labels speakers and writes summaries with local models; no account or cloud service.
- [**BillWrapped 2026**](https://dreamt-deer-waking-fish.github.io/billwrapped-2026/) - Zero-upload browser-local personal finance analyzer that merges WeChat Pay (UTF-8) and Alipay (native GBK decoding) annual CSV statements on-device, deduplicates internal transfers, and renders shareable 9:16 year-in-review cards (MIT).
- [**YPipe**](https://ypipe.com/) - Local-first neuro-symbolic AI platform and MCP client by iunera for compact on-premise models (Ollama, llama.cpp, vLLM), bundled MCP runtimes, and scoped RAG (`KnowledgePipe Context`). Proprietary (free Community Edition); Apache-2.0 [INT8 ONNX extractor](https://huggingface.co/ypipe/gliner-neuro-symbolic-extractor).
- [**Shiye (Page Memory)**](https://shiye.app/en/) - Open-source (MIT), 100% local-first Chrome extension for saving unread tabs and full-text searching read pages in IndexedDB with zero accounts and zero cloud upload. ([GitHub](https://github.com/bearcatty/page-memory))
- [**YuzuKit**](https://yuzukit.com/) - Free browser toolkit for PDF, image and Korean HWPX files that merges, compresses, redacts, converts and views documents on the device, with no account and no upload. (proprietary, free; ad-supported)
- [**Outlayr**](https://github.com/tryoutlayr/outlayr) - Local-first expense tracker, budget app, and subscription tracker for iPhone, Android, and web; ledger lives on-device with optional sync, no ads, and 165 currencies. (GPL-3.0)

- [Word Atlas (Ciguang)](https://api.billswise.cn/app/en/) - 100% offline, zero-ad native iOS academic English vocabulary app powered by local SQLite, native Swift FSRS-6 spaced repetition, and an open-source CC BY 4.0 illustrated lexicon ([GitHub](https://github.com/designfuchen/word-atlas)).

### Design & Creative

- [**Pic2Vector**](https://pic2vector.com/) - Free browser-local PNG/JPG/WebP→layered SVG converter. Tracing runs on-device with WebAssembly (vtracer); images never uploaded; no account. (proprietary)
- [**MeshShift**](https://meshshift.app/) - Browser-local 3D printing file converter, STL editor, and mesh checker (STL, 3MF, OBJ, GLB, STEP) that converts CAD/mesh files on-device without uploading; no account required. (proprietary, freemium)
- [**Backbeat Forge**](https://hannes-software.com/backbeat-forge/) - Offline native desktop drum transcription workbench that separates drum tracks locally into editable 5-line drum sheet music, a 10-piece groove grid, Drumless backing stems, and MusicXML/MIDI/PDF exports with no cloud upload or account. (proprietary, free Community Edition)
- [**BoardEject**](https://github.com/royalpinto007/boardeject) - Local-first open-source Apple Freeform export and archival tool. Board data and assets remain on the user's Mac, with no account or cloud processing required.
- [**DESIGN:OS Studio**](https://github.com/jangtrinh/design-os-studio) - Native desktop design editor that opens and saves .fig files on your device with no account or cloud, and a local MCP server so a coding agent can edit the open file. No telemetry. Free, source-available (PolyForm Shield 1.0.0).
- [**Event Lens**](https://github.com/nazeeh111/Event-Lens) - Offline desktop app for finding event sequences across local videos with playable evidence and reusable live-alert rules
- [**DXF Viewer Lab**](https://dxfviewerlab.com/) - Browser-local 2D CAD DXF viewer, laser-cut open-contour and duplicate-line preflight inspector, and millimeter-accurate SVG/PNG/JPG/WebP/BMP/GIF/TIFF/PDF/G-code converters. All parsing, tracing, and export run in browser memory with zero file uploads and no account; companion Node.js CLI is open source ([MIT](https://github.com/jerryjiao/dxf-laser-audit)). Free.
- [**Galta**](https://github.com/aha-labs-hq/galta) - AI canvas in a Chrome or Dia side panel for collecting web references with their sources; canvases, versions and conversations stay on the user's computer and work offline, and an agent (ChatGPT through Codex, or Claude Code) is optional. Open source (AGPL-3.0).
- [**LocalFileKit**](https://www.getlocalfilekit.com/) - Browser-based image, audio/video and PDF tools (compress, resize and convert JPG, PNG, WebP and AVIF; MP4 to MP3, video compression and video to GIF; merge, split and rotate PDFs). Files are processed on the device and never uploaded, and no account is needed. Installable as a PWA, and pages already opened keep working offline. Free, ad-supported (proprietary).
- [**LocalSR**](https://github.com/HerRei/local-upscale) - Desktop and phone app that upscales and restores photos and videos with AI models running on the device. Files are never uploaded and there is no account; models download once, then it works offline. MIT
- [**MetaOut**](https://metaout.com/) - Browser-local, zero-upload lossless metadata remover and inspector for images (JPEG/PNG/WebP), MP4/MOV video, PDF, Office (DOCX/XLSX/PPTX), and MP3 ([MIT core](https://github.com/whhxf/metaout-core)). Works offline once loaded.
- [**mp4mini**](https://mp4mini.com/) - Browser-local video compressor that shrinks clips to exact target sizes (8, 10, 20, 25, or 50 MB presets for Discord, GitHub, WhatsApp, and email) using WebCodecs and FFmpeg.wasm. Videos are processed on-device and never uploaded; no account and no watermark. (proprietary, free)
- [OpenEcom AI Studio](https://github.com/wangds9299-debug/OpenEcom-AI-Studio) - AI image and video workbench for e-commerce sellers, built in vanilla HTML/CSS/JS with no backend: cutout, exact-KB batch compression, long-image slicing and GIF tools run fully client-side, and generated files, presets and API keys stay in IndexedDB/localStorage, with the network used only for the AI providers you configure. Also builds to a single-file Windows .exe. Open source (MIT).
- [**outprinted**](https://github.com/outprinted/outprinted) - Local-first parametric CAD desktop app and MCP server for 3D printing on macOS, Windows, and Linux. Parts are stored as folders of editable Python (`build123d`) on your own disk, with local geometry builds, live sliders, MuJoCo physics, linear-elastic FEA, printability checks, and OrcaSlicer slicing; an external coding agent (Claude Code, Codex, Cursor, Antigravity, or opencode) is optional. Open source (AGPL-3.0).
- [**PeelMyVideo**](https://peelmyvideo.com) - Browser-local green/blue-screen chroma key for video and images, with a keyframe editor and transparent WebM or PNG-sequence export. Files never leave the device; no account. (proprietary)
- [**RedactFrame**](https://redactframe.com/) - Browser-local video privacy redaction workbench for blurring faces, license plates, screen recordings, and stripping MP4 GPS metadata completely offline (0 bytes uploaded; free up to 30s with no watermark). (proprietary, freemium)
- [**Penpot**](https://github.com/penpot/penpot) - Open-source design and prototyping platform (local-first capable)
- [**Play Color by Number**](https://playcolorbynumber.com) - Browser-based dual-engine (pixel grid + smooth vector) color-by-number studio with 66 palettes, printable PDF worksheet export, and local photo-to-color-by-number conversion. All processing and save progress stay locally on device with zero uploads, no account, and no ads. Proprietary, free.
- [**PrivCAD**](https://privcad.com/) - Browser-local CAD & 3D engineering workbench (STEP/IGES via self-hosted OpenCASCADE WASM in a Web Worker, plus pure-JS STL repair, quadric decimation, DXF-to-SVG, and G-Code) with 0 bytes uploaded. (proprietary)
- [**Quick Image Kit**](https://quickimagekit.com/) - Browser-local image compressor, resizer, converter, cropper and favicon generator, with exact-KB presets and exam photo/signature workflows. Files never leave the device and no account is required. (proprietary)
- [**QuickNote**](https://anan.lat/) - Offline-first Windows developer scratchpad and encrypted vault built with Rust and Tauri 2.0, featuring a global hotkey overlay, local SQLite FTS5 search, and AES-256-GCM encrypted credential storage. (proprietary, freemium)
- [**Stayput**](https://stayput.dev/) - Image, PDF, audio and video tools (convert, compress, trim, remove backgrounds) that run in the browser, so files stay on the device and are not uploaded. Works offline after one visit (AI-model tools need one online run first), with no account and a self-hosted, cookie-free usage counter. Open source (MIT).
- [**StatementLocal**](https://statementlocal.app/) - Offline browser and desktop tool that turns bank statement PDFs into reconciled Excel, CSV, QuickBooks QBO/IIF, Xero, and DATEV files on-device, without uploads or bank credentials. (proprietary, commercial; $119 founding lifetime pass or $29/mo unlimited pages).
- [**STL Repair Lab**](https://stlrepairlab.com/) - Browser-local 3D print mesh repair (`manifold-3d` WebAssembly), 3MF/STL/OBJ conversion, STEP export tolerance calculator, and G-code layer viewer. All geometry runs in a local Web Worker with zero file uploads, no account, and works offline after load; companion Node.js CLI is open source ([MIT](https://github.com/jerryjiao/stl-mesh-audit)). Free.
- [**Story Loom**](https://hannes-software.com/story-loom/) - Offline Fountain and Final Draft (.fdx) screenplay editor with bundled local multi-character stereo table reads and formatted PDF export.
- [**The Face Report**](https://thefacereport.com/tools/face-shape) - Browser-local face shape detector and 30+ facial proportion tools powered by 478-landmark MediaPipe WebAssembly/WebGL; photos stay on the device with zero uploads and no account required. Optional paid full styling reports are separate. (proprietary, freemium).
- [**TinyBench.Tools**](https://github.com/techeretic/TinyBench.Tools) - 106 browser tools for PDFs, images, audio and video, code and text, plus on-device AI (transcription, OCR, background removal, translation). Files are processed on the device and never uploaded, there is no account, the whole site works offline after one visit, and it can be self-hosted with one Docker image ([Website](https://tinybench.tools)). Source-available (FSL-1.1-ALv2).
- [**TabLinkPDF**](https://tablinkpdf.com/) - Browser-local PDF merger and bulk hyperlink generator for iPad digital planners (GoodNotes 6, Notability, Apple Books) with a virtual iPad tap-target auditor (>=36pt). PDFs stay in local browser memory under Content-Security-Policy connect-src 'none' with no account or server upload; client-side source is on GitHub (MIT). (commercial, freemium)
- [**tattoo-stencil-preflight**](https://github.com/lsustc/tattoo-stencil-preflight) - Zero-dependency Python CLI and browser-local preflight workbench ([Pages](https://lsustc.github.io/tattoo-stencil-preflight/)) that inspects 203/300 DPI thermal stencil resolution, Rec.709 ink-coverage smudge risk, and US Letter/Legal/A4 multi-page tiling on-device with zero uploads or accounts. Open source (MIT).
- [**tldraw**](https://github.com/tldraw/tldraw) - Infinite canvas SDK with local-first multiplayer
- [**ToHD**](https://tohd.video/) - Browser-local AI video upscaler that turns 360p and 480p clips into 720p or 1080p with Real-ESRGAN on the user's own GPU through WebGPU; the video stays on the device and no account is needed. The in-browser engine is open source (MIT), optional cloud processing is paid. (proprietary, free in the browser)
- [**TrueDraft CAD**](https://www.truedraftcad.com) - Open-source browser-native 2D/3D architectural floor plan CAD studio with local auto-save, AutoCAD DXF import/export, scaled Blueprint PDFs, and watertight 3D-print STL export—no account required to draft. (AGPL-3.0)
- [**VidTSX Studio**](https://github.com/hassancs91/VidTSX-STUDIO) - Windows video editor and motion graphics app. Projects, media and renders stay on your PC, with no account. Whisper transcription and image and video models can run offline; cloud AI is optional and uses your own keys. Local MCP server for coding agents, off by default. Free, source-available (FSL-1.1-MIT).

### Development Tools

- [**Linear**](https://linear.app/) - Issue tracking with exceptional offline support (proprietary)
- [**Claw Task Hub**](https://github.com/Catfish-75/claw-task-hub) - Local-first, SQLite-backed task hub for AI agents and agentic harness workflows
- [**Chat Export**](https://github.com/svergio/chat-export-server) - Local-first MCP + Chrome extension for exporting and driving logged-in LLM chats on 127.0.0.1 with no vendor API cloud (MIT)
- [**Tree Ring Memory**](https://github.com/TerminallyLazy/Tree-Ring-Memory) - Local-first, SQLite/FTS-backed memory lifecycle CLI/TUI for AI agents with explicit recall, redaction, deletion, audit, consolidation, and JSON export.
- [**kgai**](https://github.com/kgaidev/kgai) - Local-first, append-only decision memory for AI dev teams; Claude Code plugin plus kg CLI, syncs through your own S3 bucket (MIT)
- [**CompozyOS**](https://github.com/compozy/compozy) - Local-first agent operating system with loops, schedules, shared memory and approvals (MIT)
- [**YYLO**](https://github.com/yylo-dev/yylo) - Local-first, git-native orchestrator for AI coding agents: Kanban, tasks and receipt-backed evidence stored in the repo, typed merges across agent worktrees, no cloud (MIT)
- [**Radicle**](https://github.com/radicle-dev/radicle-interface) - P2P code collaboration built on Git
- [**repocapsule**](https://github.com/ertug/repocapsule) - Local Git server that stores each repo as a single encrypted file in Dropbox, iCloud Drive or any other synced folder. You and your coding agents can push and pull offline with any Git client (GPL-3.0)
- [**Seqora**](https://seqora.dev/) - Desktop client for PostgreSQL, MySQL, MariaDB and SQLite. Connections and query history stay in an encrypted store on your disk, with no account and no cloud sync (proprietary, free plan with paid Pro)
- [**sqlite-graph-memory**](https://github.com/tonydzi/sqlite-graph-memory) - Agent memory over your own markdown or Obsidian notes, kept in one local SQLite file with wikilinks as the graph; serves Claude Code, Cursor and Codex over MCP. MIT.
- [**Verre**](https://github.com/EveningStudy/verre) - Native Rust desktop and web workspace for running Claude Code, Codex and 20 ACP coding agents in one window. Sessions, wire logs and optional offline voice models stay on your machine under ~/.verre, with no account, cloud backend or telemetry (MIT)
- [**Wayfarer**](https://wayfarer.ashwinsathian.com) - API client that opens in a browser tab. Collections, history and an encrypted secrets vault stay in IndexedDB, it loads offline after one visit, and there is no account or backend (MIT)
- [**Praxi-Bot**](https://emreocel.com/en/projects/praxi-bot/) - Local-first, open-source desktop AI agent written in Rust and Tauri; a daemon on the user's machine runs agents that work with files, the shell, the browser and desktop apps, and a permission engine checks every tool call before it runs. Apache-2.0.
- [**myonlinetools.top**](https://myonlinetools.top/) - Privacy-first static hub of 230+ browser-local open-source web apps and developer utilities (SQLite editor, JWT Auditor, PDF/image tools, spreadsheets, regex/cron) running strictly client-side in CSP sandboxes with zero uploads
- [**BarterScore Engine**](https://github.com/barterscoreengine/barterscore) - Zero-dependency, local-first JavaScript library calculating barter parity for survival goods and human services. Apache-2.0
- [**Ruvo**](https://github.com/nri99/ruvo) - AI agents and a coding agent that run on your own PC with local llama.cpp models; tasks, files and history stay on your machine, and cloud models are optional and off by default (MIT)
- [**Relay**](https://github.com/yuzhang-zhong/Relay) - Visual multi-agent workspace with human approval checkpoints and versioned handoffs between tasks; boards and run records stay in browser localStorage or a local app-data folder, with a zero-setup browser demo and a portable Windows app that can connect local Codex CLI or OpenAI, Claude and Gemini keys (MIT)
- [**Sephira**](https://github.com/Allan-Ngugi-Nganga/sephira) - Local-first memory server for coding agents: reads the transcripts Claude Code, Codex CLI, Cursor and seven other tools already write to disk, then serves scoped memory over MCP with a hash-chained audit log. One Go binary, SQLite default. Apache-2.0.
- [**Agent Garden**](https://github.com/Xelson431/agent-garden) - Local-first pixel-art diorama that visualizes live OpenCode, Claude Code and Codex sessions in a tiny village: read-only adapters, nine 4K maps, a project switcher and synthesized ambient sound (MIT).
- [**Dawnstack**](https://github.com/ydlixd/Dawnstack) - Local-first desktop workspace for managing multiple local coding-agent CLIs, with sessions stored in local SQLite and an optional self-hosted Java service for team sharing and sync. Apache-2.0.
- [**Shomer**](https://github.com/Allan-Ngugi-Nganga/shomer) - Local-first Go firewall for coding agents that blocks secret exfiltration, unknown outbound calls and destructive commands, and keeps its audit log in a local SQLite database. Apache-2.0.
- [**Hangar**](https://github.com/hangar-ops/hangar) - Runs Claude Code, Codex and Antigravity automations on your own machine on a schedule, on events or by hand, confines each run to what its definition allows, and holds every outward action as a draft you approve; runs, costs and decisions stay on your machine (MIT OR Apache-2.0)

### Communication

- [**Secure Scuttlebutt**](https://github.com/ssbc/ssb-server) - P2P communication protocol and social network
- [**Berty**](https://github.com/berty/berty) - Privacy-first messaging app with offline-first capabilities
- [**DraftGuard**](https://github.com/deswear/draftguard) - Local-first Chrome and Firefox extension for WhatsApp Web that drafts replies using a local knowledge base, follow-up queue with JSON backup/restore, sample-based style profile, and pre-send IBAN/card/OTP guardrails via local Ollama or BYOK APIs (zero auto-send, zero telemetry; MIT open-core, optional one-time Pro).

### Health & Fitness

- [**Biomarker Tracker**](https://github.com/ai-2070/biomarker-tracker) - Desktop app for tracking blood tests and body measurements over the years. Each person is a folder on your computer, with no account or cloud backend (MIT)
- [**Bloodboy**](https://github.com/ashugaev/bloodboy-biomarkers-tracker) - Browser app for tracking blood test results and charting biomarker trends. Stores records in IndexedDB, supports local export, and uses a user-supplied OpenAI key for PDF extraction (AGPL-3.0)
- [**CuidaLocal**](https://github.com/marcosmmjr2023/kit-organizacao-cuidados) - Offline PWA for family care coordination. Appointments, medications, contacts, and notes stay in browser local storage, with no account or backend
- [**Lightweight Baby**](https://lightweight.h0b0.dev/) - Gym workout log for iOS and Android where every set is stored in a database on the phone, with no account, no server and no sync. Full backup file and CSV export (proprietary, free)
- [**nobro.app**](https://nobro.app/) - Minimalist offline-first workout program tracker. State and editable program live in localStorage, no backend. PWA, 11 locales
- [**OpenMat Live**](https://openmatlive.com/) - Offline-first US high school folkstyle wrestling tournament platform (live brackets, matside scorekeeping, and HDMI TV scoreboards) storing signed tournament snapshots in browser DuckDB-Wasm OPFS and syncing over LAN/WebRTC when gym Wi-Fi drops. No spectator accounts required.
- [**Water Buddy**](https://zhukovskyi.space/apps/water-buddy/) - Water intake tracker for iPhone and Android with reminders and a small drop character that reacts to what you drink. Drinks and history stay on the device, with no account and no server; only in-app purchases go through the app store. (proprietary, freemium)
- [**SuperbillOrbit**](https://superbillorbit.runlocaltools.com/) - Browser-based superbill and Good Faith Estimate (GFE) generator for US mental health clinicians: client, session and diagnosis entries exported as PDF, with no account and no upload. Records stay in the browser (IndexedDB/localStorage); free core with an optional lifetime Pro license. (proprietary, freemium)
- [**Velorki**](https://github.com/orkitec/velorki) - Bike route planner, navigation and ride recorder for iOS, Android and the web. Routes and rides stay on the device, routing works offline in downloaded regions, and sync is optional through your own iCloud or Google Drive (AGPL-3.0)
- [**RELAE**](https://github.com/Lyrapower/bodymap) - 3D body map for recording where it hurts, layer by layer from skin to bone, with a one-page summary for a doctor's visit. Entries stay in the browser, with no account, and it works offline (AGPL-3.0)

- [**DailyFate**](https://dahdaw213.github.io/dailyfate-site/) - Bilingual (EN/ZH) local-first morning companion and mental strength PWA with 4 adaptive voices, 2-minute atomic habits, 7-day guided journeys, and watercolor reflection cards. All conversations, notes, and memories stay privately on your device with no account required.

### Games & Tabletop

- [**8th Rank**](https://github.com/Abhiraj-Tulsyan/eighth-rank) - Chess trainer for Windows, macOS, Linux and Android with lessons, puzzles, games against Stockfish and analysis that all work offline with no account; games, puzzles and progress stay in a local database on the device, and optional online games with friends go through an end-to-end encrypted relay (GPL-3.0)
- [**Bridge Stress Test**](https://antgames.ai/play/bridge-stress-test/) - 3D railway bridge physics puzzle and custom level editor running client-side in WebGL2 across 55 levels, with progress and custom bridges stored locally in the browser and no account required (free, proprietary)
- [**Daily Japan Tea Map Quiz**](https://www.prefecturestea.com/daily-japan-tea-map-quiz) - Daily Japanese prefecture geography puzzle running client-side across 19 tea-growing regions using distance, compass-bearing, and harvest clues; daily progress and streaks are stored locally in the browser via localStorage with no account or backend required (free, proprietary; CC-BY-4.0 dataset)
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
- [**Ditto**](https://www.ditto.com) - Offline-first document database and edge sync platform with peer-to-peer and server sync (commercial)
- [**Vibes DIY**](https://vibes.diy/) - Describe an app in a sentence and get a web app whose database is a local replica on each device, synced live between users ([how it works](https://good.vibes.diy/blog/where-your-data-lives)) (proprietary)
- [**Krate**](https://github.com/incyashraj/krate) - App runtime where each app is one small file that keeps its data on your device, works offline, and can share data between people with an invite code. MIT or Apache-2.0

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
- [**MongoLite**](https://github.com/semics-tech/mongolite) - MongoDB driver API on SQLite that runs in Node, the browser (sql.js) and Cloudflare Durable Objects, with optional replication to MongoDB or HTTP (MIT)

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

- [**DiffToRule**](https://github.com/codercor/difftorule) - Local-first browser workbench and CLI that turns before-and-after ERP spreadsheets into deterministic CTE SQL, counterfactual Q(x) clarification, and governed 3-lane workflows (MIT)
- [**InkProof**](https://github.com/nazeeh111/inkproof) - Local-first review tool for OCR and document transcription verification with pixel-level counterfactuals and a document benchmark
- [**irs-1099-iris-cli**](https://github.com/hanzili/irs-1099-iris-cli) - Offline, zero-dependency Node.js CLI and library for 2026 1099-NEC/MISC vendor classification, local EIN/SSN/ITIN validation with TTIN masking, and IRS IRIS Pub. 5717 CSV batching so taxpayer data never leaves disk (MIT)
- [**isomorphic-git**](https://github.com/isomorphic-git/isomorphic-git) - Pure JavaScript Git implementation
- [**PDF Bastion**](https://github.com/pdfbastion/pdfbastion) - Command-line tool and TypeScript library that merge, split, compress, redact, sign, compare and OCR PDF files on the device. They make no network request, so documents stay on disk and the tool works offline once installed (MIT)
- [**podfreeze**](https://github.com/ntoledo319/podfreeze) - Offline, zero-dependency CLI and client-side browser scanner that audits iOS `Podfile` and `Podfile.lock` dependencies for CocoaPods trunk-freeze exposure so manifests never leave the device (MIT)
- [**redactseal-verify**](https://github.com/Able-rip/redactseal-verify) - Local, read-only CLI that verifies listed sensitive terms were actually removed from a redacted PDF (not just covered), with exit codes and `--json` output; files never leave your machine
- [**sql.js**](https://github.com/sql-js/sql.js) - SQLite compiled to JavaScript
- [**takhrij**](https://github.com/codercor/takhrij) - Offline deterministic Rust and WebAssembly citation verifier, SARIF 2.1.0 linter, and read-only MCP server for Quranic verses and classical Arabic hadiths with zero network or LLM calls (MIT)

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
