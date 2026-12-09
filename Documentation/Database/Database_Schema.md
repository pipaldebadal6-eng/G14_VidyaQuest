# VidyaQuest — Complete Database Schema Specification

## 1. Dual-Database Architecture Overview

VidyaQuest uses an **offline-first hybrid persistence architecture**:

1. **Cloud Database (MongoDB Atlas via Mongoose `^8.9.5`)**:
   - Configured in [`server/config/db.js`](../../server/config/db.js) with `maxPoolSize: 20`, `minPoolSize: 5`, `serverSelectionTimeoutMS: 5000`, and `socketTimeoutMS: 45000`.
   - Comprises **15 collections** normalized around `ObjectId` references (`users`, `classes`, `subjects`, `quizzes`, `questions`, `attempts`, `badges`, `pointsledgers`, `doubts`, `linkcodes`, `parentlinks`, `codeproblems`, `codeattempts`, `gamequestions`, `syncoperations`).
   - Enforces data integrity with Mongoose schema validation, `unique` constraints, compound query/leaderboard indexes, TTL auto-expiry indexes (`LinkCode` and `SyncOperation`), and `pre('save')` password hashing (`bcryptjs`, 12 salt rounds).
2. **Local Client Database (IndexedDB via Dexie.js `^4.4.7`)**:
   - Configured in [`client/src/offline/db.js`](../../client/src/offline/db.js) under database name `VidyaQuestOfflineDB` (`version(1)`).
   - Comprises **5 object stores** (`entities`, `attempts`, `syncQueue`, `idMap`, `syncMeta`) scoped by authenticated `ownerId`.
   - Enforces a runtime secret guard (`assertNoSecrets`) blocking `password`, `token`, `jwt`, and `secret` keys from offline persistence.

---

## 2. Entity-Relationship Diagram (MongoDB)

```mermaid
erDiagram
    CLASS ||--o{ USER : "enrolls students (classId)"
    USER ||--o{ CLASS : "teaches (teacherId)"
    USER }o--o{ BADGE : "unlocks (badges[])"

    SUBJECT ||--o{ QUIZ : "contains (subjectId)"
    QUIZ ||--o{ QUESTION : "contains (quizId)"

    USER ||--o{ ATTEMPT : "submits (userId)"
    QUIZ ||--o{ ATTEMPT : "graded for (quizId)"

    USER ||--o{ POINTSLEDGER : "accrues points (userId)"
    USER ||--o{ DOUBT : "asks (studentId)"
    CLASS ||--o{ DOUBT : "scoped to (classId)"
    SUBJECT ||--o{ DOUBT : "tagged (subjectId)"
    USER ||--o{ DOUBT_REPLY : "writes reply (userId)"
    DOUBT ||--o{ DOUBT_REPLY : "embeds replies[]"

    USER ||--o{ LINKCODE : "generates (studentId)"
    USER ||--o{ PARENTLINK : "parent (parentId)"
    USER ||--o{ PARENTLINK : "student (studentId)"

    CODEPROBLEM ||--o{ TESTCASE : "embeds testCases[]"
    CODEPROBLEM ||--o{ CODEATTEMPT : "evaluated for (problemId)"
    USER ||--o{ CODEATTEMPT : "submits (studentId)"

    USER ||--o{ SYNCOPERATION : "idempotency lock (userId)"

    SUBJECT ||..o{ GAMEQUESTION : "referenced by slug (subjectSlug)"
```

---

## 3. Cloud MongoDB Collections (15 Collections)

### Summary Index

| # | Model Name | MongoDB Collection | Source File | Primary Key & Unique Constraints | Key References (`ObjectId`) |
|---|---|---|---|---|---|
| 1 | `User` | `users` | `server/models/User.js` | `_id`, `email` (unique) | `classId -> Class`, `badges[] -> Badge` |
| 2 | `Class` | `classes` | `server/models/Class.js` | `_id`, `(name, section, teacherId)` (unique) | `teacherId -> User` |
| 3 | `Subject` | `subjects` | `server/models/Subject.js` | `_id`, `slug` (unique) | — |
| 4 | `Quiz` | `quizzes` | `server/models/Quiz.js` | `_id` | `subjectId -> Subject` |
| 5 | `Question` | `questions` | `server/models/Question.js` | `_id` | `quizId -> Quiz` |
| 6 | `Attempt` | `attempts` | `server/models/Attempt.js` | `_id` | `userId -> User`, `quizId -> Quiz` |
| 7 | `Badge` | `badges` | `server/models/Badge.js` | `_id`, `slug` (unique) | — |
| 8 | `PointsLedger` | `pointsledgers` | `server/models/PointsLedger.js` | `_id` | `userId -> User`, `sourceId` |
| 9 | `Doubt` | `doubts` | `server/models/Doubt.js` | `_id` | `studentId -> User`, `classId -> Class`, `subjectId -> Subject` |
| 10 | `LinkCode` | `linkcodes` | `server/models/LinkCode.js` | `_id`, `code` (unique, TTL) | `studentId -> User` |
| 11 | `ParentLink` | `parentlinks` | `server/models/ParentLink.js` | `_id`, `(parentId, studentId)` (unique) | `parentId -> User`, `studentId -> User` |
| 12 | `CodeProblem` | `codeproblems` | `server/models/CodeProblem.js` | `_id` | Embedded `testCases[]` |
| 13 | `CodeAttempt` | `codeattempts` | `server/models/CodeAttempt.js` | `_id` | `studentId -> User`, `problemId -> CodeProblem` |
| 14 | `GameQuestion` | `gamequestions` | `server/models/GameQuestion.js` | `_id` | `subjectSlug`, `gameSlug` (string slugs) |
| 15 | `SyncOperation` | `syncoperations` | `server/models/SyncOperation.js` | `_id`, `(userId, clientOperationId)` (unique, 7d TTL) | `userId -> User` |

---

### 3.1 `User` (`users`)
Source: `server/models/User.js` · Options: `timestamps: true` (`createdAt`, `updatedAt`)

| Field | Type | Constraints / Default | Description |
|---|---|---|---|
| `_id` | `ObjectId` | Primary Key (auto) | Unique user identifier |
| `name` | `String` | Required, `trim`, `maxlength: 100` | Full display name |
| `email` | `String` | Required, `unique`, `lowercase`, `trim`, `/^\S+@\S+\.\S+$/` | Login email address |
| `password` | `String` | Required, `minlength: 6`, `select: false` | Bcrypt hash (excluded by default queries) |
| `role` | `String` | Required, `enum: ['student', 'parent', 'teacher', 'admin']` | RBAC account role |
| `rollNo` | `String` | `trim` | Optional student roll number |
| `className` | `String` | `trim` | Textual class label (registration match) |
| `section` | `String` | `trim` | Textual section label |
| `classId` | `ObjectId` | `ref: 'Class'` | Linked `Class` document |
| `language` | `String` | `enum: ['en', 'hi']`, default `'en'` | Preferred UI/content language |
| `active` | `Boolean` | Default `true` | Soft account activation flag |
| `streak` | `Number` | Default `0` | Consecutive daily learning streak |
| `lastActiveDate` | `Date` | Optional | Last quiz/activity timestamp for streak calc |
| `level` | `Number` | Default `1` | Computed gamification level |
| `totalPoints` | `Number` | Default `0` | Cumulative experience points (XP) |
| `badges` | `[ObjectId]` | Array of `ref: 'Badge'` | Unlocked achievement badges |

- **Middleware & Methods:**
  - `userSchema.pre('save')`: Hashes `password` using `bcrypt.genSalt(12)` whenever `isModified('password')` is true.
  - `userSchema.methods.matchPassword(enteredPassword)`: Compares plaintext candidate against stored bcrypt hash.
- **Indexes:** `{ email: 1 }` (unique), `{ role: 1 }`, `{ classId: 1 }`, `{ classId: 1, role: 1, active: 1, totalPoints: -1 }` (leaderboard query), `{ role: 1, className: 1, section: 1 }`.

---

### 3.2 `Class` (`classes`)
Source: `server/models/Class.js` · Options: `timestamps: true`

| Field | Type | Constraints / Default | Description |
|---|---|---|---|
| `_id` | `ObjectId` | Primary Key | Unique class identifier |
| `name` | `String` | Required, `trim` | Class grade/name (e.g., `Class 5`) |
| `section` | `String` | `trim`, default `''` | Class section (e.g., `A`) |
| `teacherId` | `ObjectId` | Required, `ref: 'User'` | Assigned teacher (`User` with role `teacher`) |
| `school` | `String` | `trim`, default `''` | School name |

- **Indexes:** `{ name: 1, section: 1, teacherId: 1 }` (`unique: true`), `{ teacherId: 1 }`.

---

### 3.3 `Subject` (`subjects`)
Source: `server/models/Subject.js` · Options: `timestamps: true`

| Field | Type | Constraints / Default | Description |
|---|---|---|---|
| `_id` | `ObjectId` | Primary Key | Unique subject identifier |
| `name.en` | `String` | Required | English subject title |
| `name.hi` | `String` | Required | Hindi subject title |
| `slug` | `String` | Required, `unique`, `lowercase` | URL-safe identifier (e.g., `science`, `math`) |
| `icon` | `String` | Default `'📚'` | Emoji/icon rendered in subject cards |
| `order` | `Number` | Default `0` | Display sort order |

- **Indexes:** `{ slug: 1 }` (`unique: true`).

---

### 3.4 `Quiz` (`quizzes`)
Source: `server/models/Quiz.js` · Options: `timestamps: true`

| Field | Type | Constraints / Default | Description |
|---|---|---|---|
| `_id` | `ObjectId` | Primary Key | Unique quiz identifier |
| `subjectId` | `ObjectId` | Required, `ref: 'Subject'` | Parent subject reference |
| `title.en` | `String` | Required | English quiz title |
| `title.hi` | `String` | Required | Hindi quiz title |
| `level` | `Number` | Required, `min: 1`, `max: 5` | Difficulty tier (1–5) |
| `questionCount` | `Number` | Default `0` | Cached number of questions in quiz |

- **Indexes:** `{ subjectId: 1, level: 1 }`.

---

### 3.5 `Question` (`questions`)
Source: `server/models/Question.js` · Options: `timestamps: true`

| Field | Type | Constraints / Default | Description |
|---|---|---|---|
| `_id` | `ObjectId` | Primary Key | Unique question identifier |
| `quizId` | `ObjectId` | Required, `ref: 'Quiz'` | Owning quiz reference |
| `text.en` | `String` | Required | Question prompt in English |
| `text.hi` | `String` | Required | Question prompt in Hindi |
| `options` | `Array<Object>` | Elements `{ en: String (req), hi: String (req) }` | 4 bilingual MCQ choices |
| `correctIndex` | `Number` | Required, `min: 0`, `max: 3` | Zero-based index of correct option |
| `explanation.en` | `String` | Default `''` | Answer explanation in English |
| `explanation.hi` | `String` | Default `''` | Answer explanation in Hindi |

- **Indexes:** `{ quizId: 1 }`.

---

### 3.6 `Attempt` (`attempts`)
Source: `server/models/Attempt.js` · Options: `timestamps: true`

| Field | Type | Constraints / Default | Description |
|---|---|---|---|
| `_id` | `ObjectId` | Primary Key | Unique attempt identifier |
| `userId` | `ObjectId` | Required, `ref: 'User'` | Student who submitted the quiz |
| `quizId` | `ObjectId` | Required, `ref: 'Quiz'` | Quiz attempted |
| `answers` | `[Number]` | Required | Array of chosen option indices (`-1` if skipped) |
| `score` | `Number` | Required | Number of correct answers |
| `totalQuestions` | `Number` | Required | Total questions evaluated |
| `pointsEarned` | `Number` | Default `0` | XP credited for attempt |
| `timeTaken` | `Number` | Default `0` | Completion duration in seconds |
| `syncedAt` | `Date` | Default `Date.now` | Server synchronization timestamp |

- **Indexes:** `{ userId: 1, quizId: 1 }`, `{ userId: 1, createdAt: -1 }`, `{ createdAt: -1 }`.

---

### 3.7 `Badge` (`badges`)
Source: `server/models/Badge.js` · Options: `timestamps: true`

| Field | Type | Constraints / Default | Description |
|---|---|---|---|
| `_id` | `ObjectId` | Primary Key | Unique badge identifier |
| `slug` | `String` | Required, `unique` | Unique badge slug |
| `name.en` | `String` | Required | Badge name (English) |
| `name.hi` | `String` | Required | Badge name (Hindi) |
| `description.en` | `String` | Default `''` | Badge description (English) |
| `description.hi` | `String` | Default `''` | Badge description (Hindi) |
| `icon` | `String` | Default `'🏅'` | Display icon |
| `criteria.type` | `String` | Required, `enum: ['quizzes_completed', 'points_total', 'streak_days', 'perfect_score', 'subject_mastery']` | Achievement unlock condition |
| `criteria.threshold` | `Number` | Required | Numeric threshold to unlock |
| `criteria.subjectSlug` | `String` | Optional | Target subject for `subject_mastery` |
| `points` | `Number` | Default `0` | Bonus XP awarded on unlock |

- **Indexes:** `{ slug: 1 }` (`unique: true`).

---

### 3.8 `PointsLedger` (`pointsledgers`)
Source: `server/models/PointsLedger.js` · Options: `timestamps: true`

| Field | Type | Constraints / Default | Description |
|---|---|---|---|
| `_id` | `ObjectId` | Primary Key | Ledger entry identifier |
| `userId` | `ObjectId` | Required, `ref: 'User'` | Student awarded points |
| `source` | `String` | Required, `enum: ['quiz', 'streak', 'badge', 'coding', 'game', 'bonus']` | Reward category |
| `sourceId` | `ObjectId` | Optional | Reference ID of originating quiz/badge/code item |
| `points` | `Number` | Required | Delta XP awarded |
| `description` | `String` | Default `''` | Human-readable ledger description |

- **Indexes:** `{ userId: 1, createdAt: -1 }`.

---

### 3.9 `Doubt` (`doubts`) & Embedded `Reply` Subdocument
Source: `server/models/Doubt.js` · Options: `timestamps: true`

| Field | Type | Constraints / Default | Description |
|---|---|---|---|
| `_id` | `ObjectId` | Primary Key | Doubt thread identifier |
| `studentId` | `ObjectId` | Required, `ref: 'User'` | Student who asked the question |
| `classId` | `ObjectId` | Required, `ref: 'Class'` | Student's assigned class (routes to class teacher) |
| `subjectId` | `ObjectId` | `ref: 'Subject'` (optional) | Optional related subject |
| `title` | `String` | Required, `trim`, `maxlength: 200` | Doubt headline |
| `description` | `String` | Required, `maxlength: 2000` | Detailed question body |
| `status` | `String` | `enum: ['open', 'answered', 'closed']`, default `'open'` | Thread resolution state |
| `replies` | `[replySchema]` | Embedded array | Chronological teacher/student replies |

**Embedded `replySchema` Fields:**
- `userId` (`ObjectId`, required, `ref: 'User'`)
- `text` (`String`, required, `maxlength: 2000`)
- `createdAt` (`Date`, default `Date.now`)

- **Indexes:** `{ studentId: 1, createdAt: -1 }`, `{ classId: 1, status: 1 }`.

---

### 3.10 `LinkCode` (`linkcodes`)
Source: `server/models/LinkCode.js` · Options: `timestamps: true`

| Field | Type | Constraints / Default | Description |
|---|---|---|---|
| `_id` | `ObjectId` | Primary Key | Token record ID |
| `studentId` | `ObjectId` | Required, `ref: 'User'` | Student generating the link code |
| `code` | `String` | Required, `unique` | 6-character uppercase hex code (`CODE_TTL_MINUTES = 30` in `linkController.js`) |
| `expiresAt` | `Date` | Required | Expiration timestamp |
| `used` | `Boolean` | Default `false` | Consumed status flag |

- **Indexes:** `{ code: 1 }` (`unique: true`), `{ expiresAt: 1 }` (`expireAfterSeconds: 0` TTL auto-purge), `{ studentId: 1, used: 1 }`.

---

### 3.11 `ParentLink` (`parentlinks`)
Source: `server/models/ParentLink.js` · Options: `timestamps: true`

| Field | Type | Constraints / Default | Description |
|---|---|---|---|
| `_id` | `ObjectId` | Primary Key | Link identifier |
| `parentId` | `ObjectId` | Required, `ref: 'User'` | Parent account reference |
| `studentId` | `ObjectId` | Required, `ref: 'User'` | Linked student account reference |
| `linkedAt` | `Date` | Default `Date.now` | Date linked |
| `active` | `Boolean` | Default `true` | Active relationship flag |

- **Indexes:** `{ parentId: 1, studentId: 1 }` (`unique: true`).

---

### 3.12 `CodeProblem` (`codeproblems`) & Embedded `TestCase` Subdocument
Source: `server/models/CodeProblem.js` · Options: `timestamps: true`

| Field | Type | Constraints / Default | Description |
|---|---|---|---|
| `_id` | `ObjectId` | Primary Key | Problem identifier |
| `title` | `String` | Required | Challenge title |
| `description` | `String` | Required | Challenge statement |
| `difficulty` | `Number` | `min: 1`, `max: 5`, default `1` | Difficulty rating |
| `initialCode` | `String` | Required | Starter code template |
| `testCases` | `[testCaseSchema]` | Embedded array | Input/output evaluation cases |
| `points` | `Number` | Default `50` | XP awarded on pass |

**Embedded `testCaseSchema` Fields:**
- `input` (`String`, required)
- `expectedOutput` (`String`, required)
- `hidden` (`Boolean`, default `false`)

---

### 3.13 `CodeAttempt` (`codeattempts`)
Source: `server/models/CodeAttempt.js` · Options: `timestamps: true`

| Field | Type | Constraints / Default | Description |
|---|---|---|---|
| `_id` | `ObjectId` | Primary Key | Attempt identifier |
| `studentId` | `ObjectId` | Required, `ref: 'User'` | Submitting student |
| `problemId` | `ObjectId` | Required, `ref: 'CodeProblem'` | Challenge attempted |
| `code` | `String` | Required | Submitted source code |
| `status` | `String` | Required, `enum: ['passed', 'failed', 'error']` | Execution verdict |
| `pointsEarned` | `Number` | Default `0` | XP earned |

- **Indexes:** `{ studentId: 1, status: 1, problemId: 1 }`.

---

### 3.14 `GameQuestion` (`gamequestions`)
Source: `server/models/GameQuestion.js` · Options: `timestamps: true`

| Field | Type | Constraints / Default | Description |
|---|---|---|---|
| `_id` | `ObjectId` | Primary Key | Question identifier |
| `subjectSlug` | `String` | Required, indexed | Subject category slug (e.g., `science`, `maths`, `coding`, `english`) |
| `gameSlug` | `String` | Required, indexed | Game slug (`virtual-lab`, `fraction-pizza`, `science-quiz`, `code-blocks`, etc.) |
| `difficulty` | `String` | `enum: ['easy', 'medium', 'hard']`, default `'easy'` | Difficulty tier |
| `question` | `String` | Required | Prompt or jumbled letters |
| `options` | `[String]` | Optional | Choices for MCQ/reagent/bubble games |
| `answer` | `String` | Optional | Expected answer string |
| `codeBlocks` | `[String]` | Optional | Ordered/shuffled snippets for `code-blocks` |
| `correctOrder` | `[Number]` | Optional | Expected permutation indices for `code-blocks` |
| `xp` | `Number` | Default `10` | Experience points per question |

- **Indexes:** `{ subjectSlug: 1 }`, `{ gameSlug: 1 }`, `{ gameSlug: 1, difficulty: 1 }`.

---

### 3.15 `SyncOperation` (`syncoperations`)
Source: `server/models/SyncOperation.js` · Options: `timestamps: true`

Supports idempotent replay middleware (`server/middleware/idempotency.js`) when offline clients send `X-Idempotency-Key`.

| Field | Type | Constraints / Default | Description |
|---|---|---|---|
| `_id` | `ObjectId` | Primary Key | Operation lock record ID |
| `userId` | `ObjectId` | Required, `ref: 'User'` | Authenticated client user |
| `clientOperationId` | `String` | Required, `trim`, `maxlength: 128` | Client-generated UUID from `X-Idempotency-Key` |
| `method` | `String` | Required | HTTP verb (`POST`, `PUT`, `PATCH`, `DELETE`) |
| `path` | `String` | Required | Request URL (`req.originalUrl`) |
| `state` | `String` | `enum: ['processing', 'completed']`, default `'processing'` | Concurrency lock vs cached replay state |
| `statusCode` | `Number` | Optional | Stored HTTP 2xx status code |
| `responseBody` | `Mixed` | Optional | Cached JSON response replayed on duplicate submit (`X-Idempotent-Replay: true`) |
| `expiresAt` | `Date` | Default `Date.now() + 7 days` | Automatic cleanup timestamp (7 days) |

- **Indexes:** `{ userId: 1, clientOperationId: 1 }` (`unique: true`), `{ expiresAt: 1 }` (`expireAfterSeconds: 0` TTL).

---

## 4. Client Offline Database (`VidyaQuestOfflineDB` — IndexedDB via Dexie.js)

Source: [`client/src/offline/db.js`](../../client/src/offline/db.js), [`client/src/offline/offlineStorage.js`](../../client/src/offline/offlineStorage.js), [`client/src/offline/syncQueue.js`](../../client/src/offline/syncQueue.js).

### Store Definitions (`db.version(1)`)

| Object Store | Dexie Schema String | Primary Key | Secondary Indexes | Purpose |
|---|---|---|---|---|
| `entities` | `'key, ownerId, entityType, updatedAt'` | `key` (`"<ownerId>:<cacheKey>"`) | `ownerId`, `entityType`, `updatedAt` | Caches API read models (`dashboard:*`, `quiz:<id>`, `quizzes:list:*`, `doubts:*`, `admin:*`) for offline reads |
| `attempts` | `'localId, ownerId, quizId, syncStatus, createdAt'` | `localId` | `ownerId`, `quizId`, `syncStatus`, `createdAt` | Stores offline quiz attempts (`syncStatus`, answers, `serverResult`) prior to/after sync |
| `syncQueue` | `'++seq, id, ownerId, entityType, tempId, status, nextRetryAt, createdAt'` | `++seq` (auto-increment) | `id`, `ownerId`, `entityType`, `tempId`, `status`, `nextRetryAt`, `createdAt` | FIFO offline mutation queue (`pending`, `syncing`, `failed`, `conflict`, `auth_required`) with exponential backoff |
| `idMap` | `'key, ownerId, tempId, serverId, createdAt'` | `key` (`"<ownerId>:<tempId>"`) | `ownerId`, `tempId`, `serverId`, `createdAt` | Maps optimistic client temporary IDs (`temp_*`) to persisted MongoDB `_id` values after sync |
| `syncMeta` | `'key, ownerId'` | `key` (`"<ownerId>:<metaKey>"`) | `ownerId` | Stores per-user sync metadata such as `lastSyncedAt` and `authExpired` |

### Record Structures Inside Dexie Stores

- **`entities`**: `{ key, ownerId, entityType, data, updatedAt, syncedAt }`
- **`attempts`**: `{ localId, ownerId, quizId, quizTitle, answers, timeTaken, syncStatus, serverResult, createdAt }`
- **`syncQueue`**: `{ seq, id (UUID), ownerId, entityType, actionLabel, method, url, payload, expectedUpdatedAt, tempId, tempIdRef, cacheKey, invalidatePrefixes, status, retryCount, nextRetryAt, lastError, errorCode, conflictData, createdAt, updatedAt }`
- **`idMap`**: `{ key, ownerId, tempId, serverId, createdAt }`
- **`syncMeta`**: `{ key, ownerId, value }`

### Offline Database Security & Cleanup Policies

1. **Zero Credential Persistence (`assertNoSecrets`)**: Recursively validates mutation payloads prior to writing to `syncQueue`, throwing immediately if keys match `password`, `token`, `jwt`, or `secret`.
2. **Per-User Data Isolation**: All composite keys are prefixed with `ownerId` (`makeEntityKey(ownerId, cacheKey)`), ensuring multiple accounts on the same Android device never cross-read cached dashboards or pending queues.
3. **Deduplication & Orphan Cancellation**: Deleting a locally created unsynced record (`temp_*`) automatically removes its un-synced queue entry rather than firing orphaned API calls.
