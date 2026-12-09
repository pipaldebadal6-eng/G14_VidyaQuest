# VidyaQuest — Database Schema Documentation

This folder contains the complete, verified database schema specification for **VidyaQuest**, covering both the **Cloud MongoDB Atlas** database (15 Mongoose collections) and the **Client IndexedDB** local offline database (`VidyaQuestOfflineDB` v1 via Dexie.js with 5 object stores).

## Files in This Folder

| File | Format | Purpose |
|---|---|---|
| `Database_Schema.md` | Markdown + Mermaid ER | Full technical schema specification, field data dictionary, constraints, indexes, hooks, and ER diagram |
| `Database_Schema.docx` | Microsoft Word (`.docx`) | Print/submission-ready Word document with formatted collection tables and embedded schema diagrams |
| `schema.json` | JSON Catalog | Structured machine-readable representation of all 15 MongoDB collections and 5 Dexie IndexedDB stores |
| `MongoDB_ER_Schema.png` | High-DPI PNG | Entity-Relationship & Schema diagram showing all 15 MongoDB collections, keys, and cardinalities |
| `IndexedDB_Offline_Schema.png` | High-DPI PNG | Local IndexedDB (`VidyaQuestOfflineDB`) store schema and idempotent synchronization mapping |

## Quick Database Inventory

- **Primary Cloud Database:** MongoDB Atlas (`mongoose ^8.9.5` in `server/config/db.js`, connection pool `minPoolSize: 5`, `maxPoolSize: 20`) — **15 collections** (`users`, `classes`, `subjects`, `quizzes`, `questions`, `attempts`, `badges`, `pointsledgers`, `doubts`, `linkcodes`, `parentlinks`, `codeproblems`, `codeattempts`, `gamequestions`, `syncoperations`).
- **Offline Local Database:** Browser IndexedDB `VidyaQuestOfflineDB` (`dexie ^4.4.7` in `client/src/offline/db.js`, schema `version(1)`) — **5 object stores** (`entities`, `attempts`, `syncQueue`, `idMap`, `syncMeta`), strictly isolated per authenticated `ownerId` and protected against credential persistence via `assertNoSecrets`.
