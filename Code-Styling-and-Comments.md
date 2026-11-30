# Code Styling and Comments

## Conventions

- **Language and modules:** modern JavaScript ES modules on both sides (`import`/`export`, `async`/`await`). Backend on Node.js 24, frontend React 18.
- **Naming:** `camelCase` for variables and functions, `PascalCase` for React components and classes, one main component per `.jsx` file named after it (`PhotoImportPanel.jsx`, `VoiceBriefRecorder.jsx`).
- **Layout:** `frontend/` (React), `backend/` (Express routes, middleware, services), and `shared/` for geometry and validation code used by both, so the browser and the server check layouts the same way.
- **Separation of concerns:** routes stay thin and call services (`projects.js` for Firestore, `gemini.js` for the model, `photos.js` for Google Photos, `planner.js` for ADK, `telemetry.js` for logging).
- **Validation at the edges:** request bodies and model output are checked against strict schemas (`backend/src/schemas.js`) before they reach application state.
- **Errors:** a single `ApiError` type carries an HTTP status, a stable error code and a user-facing message.
- **Dependencies:** exact versions are pinned and a lockfile is committed.
- **Security and privacy:** no credentials in the repository (Secret Manager in production); React escapes all model and user text; logs exclude media, prompts, transcripts and tokens.

## How we comment

Comments explain **why** a piece of code is the way it is (ownership, ordering, failure handling, privacy), not what each line does. An excerpt from the Firestore service:

```js
// backend/src/services/projects.js
// This UID must come from verified Firebase claims, never the request body.
owner(uid) {
  if (typeof uid !== 'string' || !uid || uid.includes('/') || uid === '.' || uid === '..')
    throw new ApiError(401, 'INVALID_SESSION', 'Sign in again.');
  return this.db().collection('users').doc(uid);
}
// A per-owner collection scopes queries without filtering a shared global collection.
async list(uid) {
  const result = await this.owner(uid).collection('projects')
    .orderBy('updatedAt', 'desc').limit(100).get();
  ...
}
// Project writes and optional immutable versions share one transaction. All
// reads happen before writes; the parent tombstone fences deletion races.
async commit(uid, id, body, versionRequest = null) { ... }
```

Other examples: the Gemini service notes that media is untrusted evidence and that results are validated again before use; the delete path explains why the parent document is removed last; the telemetry wrapper explains why it logs in a `finally` block.

## Testing

```sh
npm ci
npm run check   # builds the frontend, runs the backend tests and the layout tests
npm run doctor  # reports which settings are configured, without printing values
```

Backend tests in `backend/test/` cover sign-in, project ownership, OAuth state, Photos polling, image limits, analytics, the ADK planner and plan history. Live tests against real Google services run only when explicitly enabled. On November 29, 55 backend and 34 layout tests passed.

[Run locally](https://github.com/LinnKhantCho2002/CS651-Project2/blob/main/README.md#run-locally) · [Source files and their issues](https://github.com/LinnKhantCho2002/CS651-Project2/blob/main/docs/component-issues.md)
