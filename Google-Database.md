# Google Database

<img alt="Firestore project document" src="https://raw.githubusercontent.com/LinnKhantCho2002/CS651-Project2/main/docs/evidence/sprint-2/firestore-live-project.png" />

*A saved Roomwise project in the Firestore Data view of the Firebase console (November 5 check), at `users → <uid> → projects → <projectId>`. The document shows `createdAt`, `items` (furniture positions), `name`, `review` (empty here because this test project was saved without an analysis), `room` (room size) and `updatedAt`. The same data is in the [Google Cloud console](https://console.cloud.google.com/firestore/databases?project=roomwise-cs651-lcho) under `(default)` → **Data**.*

Roomwise uses **Cloud Firestore** (Native mode, Standard edition), the `(default)` database in `us-west1`, project `roomwise-cs651-lcho`. It was created on November 5, 2026 with deletion protection on.

**Why Firestore:** each user owns a few rooms, each room has its own analyses and versions, and Firestore's nested collections map onto that directly. Transactions keep a room and its version counter in step, and there is no server to manage.

**Access:** the browser never talks to Firestore. Firestore security rules deny all client access. Express reads and writes using the Cloud Run service account, and every path starts with the UID from the verified Firebase sign-in, so one user cannot reach another user's rooms.

## What is stored

| Location | Created when | Contents |
| --- | --- | --- |
| `users/{uid}/analyses/{analysisId}` | After **Analyze room**, before the first save | Temporary structured photo and voice results, with `expiresAt` (deleted automatically after 24 hours) |
| `users/{uid}/projects/{projectId}` | After **Save room** | Room name, dimensions, door and windows, furniture positions and sizes (`items`), reviewed goals and corrections (`review`, whose geometry is marked estimated or confirmed), `createdAt`, `updatedAt`, `planVersionCount`, `latestPlanId` |
| `users/{uid}/projects/{projectId}/analyses/{analysisId}` | On the first save | The original Gemini result, kept unchanged: photo observations, transcript, goals, model and time. Corrections live on the parent's `review` |
| `users/{uid}/planningDrafts/{recommendationId}` | After **Suggest a new layout** | Temporary ADK suggestion with its sources and expiry |
| `users/{uid}/projects/{projectId}/recommendations/{recommendationId}` | When a room or version is saved with an applied suggestion | The adopted arrangement and its explanations |
| `users/{uid}/projects/{projectId}/plans/{versionId}` | After **Save plan version** | Snapshot that never changes: `number`, `label`, layout, validation results, `createdAt`, `source` |
| `analysisUsage/{UTC-date}` and `planUsage/{UTC-date}` | Each analysis or planning request, respectively | Daily counters that cap paid model calls (hashed user references only) |
| `analyticsDaily/{UTC-date}` | As tracked actions complete | Daily action counts for the analytics dashboard, with no user or room identifiers |

**Not stored:** raw photos, voice recordings, Google Photos tokens and Photos URLs. They are held in memory only while processing.

## Create, read, update, delete

| Action in the app | API | Firestore effect |
| --- | --- | --- |
| Save room | `POST /api/projects` → 201 | Creates the project and moves the staged analysis into its `analyses` subcollection |
| My saved layouts | `GET /api/projects` | Lists the user's rooms, newest `updatedAt` first (up to 100) |
| Open | `GET /api/projects/:id` | Reads one owned room |
| Save changes | `PATCH /api/projects/:id` → 200 | Updates the **same** document: new `items`, newer `updatedAt`, same ID and `createdAt`. The original analysis is untouched |
| Save plan version | `POST /api/projects/:id/plans` | A transaction adds a numbered snapshot and updates the parent's counter |
| Delete | `DELETE /api/projects/:id` → 204 | Marks the room, removes its child documents, then the room itself, retrying if child cleanup fails |

## Queries executed by the application

Express takes the user ID from the verified session. In the examples below, `owner` is the Firestore document `users/{uid}` and `project` is its `projects/{projectId}` document.

| User action | Firestore SDK operations |
| --- | --- |
| List and open rooms | `owner.collection('projects').orderBy('updatedAt', 'desc').limit(100).get()`, then `project.get()` for the selected room. Rooms being deleted are omitted. |
| Review saved analysis | Read the owned staged analysis by ID or retrieve `project.collection('analyses').doc(analysisId).get()` for the saved original. |
| Create or edit | Inside one transaction, `transaction.get(project)` followed by `transaction.set(project, …)`. Creating sets both timestamps. Editing preserves `createdAt` and advances `updatedAt`. When adopting staged analysis, the transaction creates the permanent child and deletes the staged copy. |
| List or reopen versions | `project.collection('plans').orderBy('number', 'desc')`, with `startAfter(anchor)` for later pages and `limit(21).get()`. Return up to 20 versions. Read one selected version with `.doc(versionId).get()`. |
| Remove a room | Mark the parent as deleting in a transaction. Recursively delete `plans`, `recommendations` and `analyses`, then delete the parent document. |

## Before and after an edit in the Firestore console

On November 30 Pacific time, the real Express project endpoints ran locally under an isolated test identity and wrote to the project’s live Firestore database. The following console screenshots follow one disposable document. Times displayed in its stored fields are UTC.

![Firestore document immediately after creating Reading corner](https://raw.githubusercontent.com/wiki/LinnKhantCho2002/CS651-Project2/evidence/firestore-before.png)

**Create.** `POST /api/projects` returned 201. The room was named *Reading corner* and the desk’s x-coordinate was 1.0 m.

![Same document after renaming the room and moving the desk](https://raw.githubusercontent.com/wiki/LinnKhantCho2002/CS651-Project2/evidence/firestore-after.png)

**Edit.** `PATCH /api/projects/:id` returned 200. The same document became *Reading corner by the window* and the desk moved to x = 1.5 m. The creation timestamp stayed fixed and the update timestamp advanced.

![Firestore console reports the selected test document no longer exists](https://raw.githubusercontent.com/wiki/LinnKhantCho2002/CS651-Project2/evidence/firestore-deleted.png)

**Delete.** `DELETE /api/projects/:id` returned 204. The console reported the document absent, and an independent Firestore read confirmed its removal.

## Seeing it in the console

The planned [[YouTube Video]] demonstration covers a room before and after an edit, a new plan version appearing under `plans`, and a deleted room disappearing.

[Firestore code](https://github.com/LinnKhantCho2002/CS651-Project2/blob/main/backend/src/services/projects.js) · [Security rules](https://github.com/LinnKhantCho2002/CS651-Project2/blob/main/firestore.rules) · [Plan history design](https://github.com/LinnKhantCho2002/CS651-Project2/blob/main/docs/plan-history.md)
