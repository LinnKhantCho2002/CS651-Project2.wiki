# Description

Roomwise is an ERN single-page application (Express, React, Node.js). One Docker container on **Google Cloud Run** serves both the React frontend and the Express API from the same HTTPS origin. Users reach it from **Plan my room** or **Login** on the Project 1 S3 front page. **Roomwise** and **Home** return there from Project 2.

## Deployed system architecture

```mermaid
flowchart TD
    S3["Project 1 · AWS S3 front page"] -->|Plan my room| UI["React room editor in the browser"]
    UI -->|Firebase ID token and room requests| API
    subgraph Run["Project 2 · one Cloud Run service"]
        API["Express API"] -->|Media analysis| Media["Photo inventory and optional voice analysis"]
        API -->|Request a layout suggestion| Req["ADK Requirements agent"]
        Req --> Lay["ADK Layout agent"] --> Check["Validate room bounds, overlaps and clearance"]
        Check --> Explain["ADK Explanation agent"]
    end
    API -->|Verify identity| Auth["Firebase Authentication"]
    API -->|Separate consent and selected images| Picker["Google OAuth and Photos Picker"]
    Media -->|Photo call and optional audio call| Vertex["Gemini on Vertex AI"]
    API -->|Save and reopen by user ID| DB[("Cloud Firestore")]
    API -->|Events and request logs| Obs["GA4 and Cloud Logging"]
    UI -. Browser events .-> Obs
    Lay -. Model calls .-> Vertex
```

Cloud Run serves the React bundle. The browser can supply device photos, a typed goal or a fresh recording. Express fetches selections from Google Photos after consent. Gemini returns observations to the editor for the first draft. When the user asks for a suggestion, all three ADK agents use Gemini; the geometry check runs in code before the explanation. The editor previews the suggestion, and saving writes the room to Firestore. React also sends browser events to GA4. [Media route](https://github.com/LinnKhantCho2002/CS651-Project2/blob/main/backend/src/routes/workspace.js) · [Agent workflow](https://github.com/LinnKhantCho2002/CS651-Project2/blob/main/backend/src/services/planner.js)

### Agent responsibilities

| ADK stage | Reads | Produces |
| --- | --- | --- |
| Requirements | Reviewed goals, constraints and items the user wants to keep | A planning brief linked to the reviewed inputs. Conflicts can stop the suggestion. A previously assessed brief can be reused. |
| Layout | The brief, room openings, furniture sizes and existing positions | Candidate placements. The backend checks the geometry and desk access before sending placements onward. |
| Explanation | The checked placements, original layout and linked requirements | Reasons for individual moves, trade-offs and suggested steps. The editor shows these alongside a comparison before the user applies or saves the result. |

## How a request flows

1. **Sign in.** React uses Google sign-in through **Firebase Authentication**. Express verifies the Firebase ID token on every protected route and uses the verified UID for all data access.
2. **Photos.** The user either grants a separate Google OAuth consent for **Google Photos** and picks up to 12 room photos in the **Photos Picker**, or uploads one to three JPEG, PNG or WebP photos from the device. Express fetches only the selected images. One photo is enough.
3. **Goals (optional).** React can record a fresh voice brief with the browser microphone and offer playback; Express validates the recording with FFmpeg's `ffprobe`. The user can also type a goal instead.
4. **Analysis.** Express sends the photos to **Gemini on Vertex AI**, and the voice brief, if there is one, as a separate call. It gets back a furniture inventory with observations and uncertainty, plus a transcript and the user's goals, and validates both against strict schemas. A photo-only analysis is a single model call.
5. **Draft and review.** Roomwise builds an estimated first draft right away, as an editable floor plan and 3D view. The user corrects names, goals, positions and sizes, and confirms room dimensions and the doorway before relying on the layout. A draft can be saved before measurements are confirmed.
6. **Suggestion.** A **Google ADK** workflow runs three agents in order. The *Requirements* agent builds a planning brief, the *Layout* agent proposes positions and checks them with a geometry validator (room bounds, overlaps, door clearance), and the *Explanation* agent ties each move to a stated goal.
7. **Save.** Rooms, the original analysis and numbered plan versions are stored in **Cloud Firestore** under the user's account.
8. **Observe.** **GA4** records browser and server events; **Cloud Logging** records each request and every external API call with its outcome and duration.

Credentials for OAuth and analytics come from **Secret Manager**. The Docker image is stored in **Artifact Registry**.

[Architecture notes](https://github.com/LinnKhantCho2002/CS651-Project2/blob/main/docs/architecture.md) · [API contracts](https://github.com/LinnKhantCho2002/CS651-Project2/blob/main/docs/api.md) · [Deployment](https://github.com/LinnKhantCho2002/CS651-Project2/blob/main/docs/deployment.md)

## Major code files

Expand a group to see its files, responsibilities and component issues at the November 30 release.

<details>
<summary>React and browser code (24 files)</summary>

| Source file | Responsibility | Issue |
| --- | --- | --- |
| [frontend/src/AnalysisReviewPanel.jsx](https://github.com/LinnKhantCho2002/CS651-Project2/blob/0d96c1c19cd0dcedbd2655d81dd24db305be773b/frontend/src/AnalysisReviewPanel.jsx) | Review detected items, source observations, dimensions, and goals before building the layout. `GeometryField`, `AnalysisReviewPanel`. | [#18](https://github.com/LinnKhantCho2002/CS651-Project2/issues/18) |
| [frontend/src/DeskAccess.jsx](https://github.com/LinnKhantCho2002/CS651-Project2/blob/0d96c1c19cd0dcedbd2655d81dd24db305be773b/frontend/src/DeskAccess.jsx) | Display the entrance route, chair pull-out, and measurements that affect the access decision. `AccessDiagram`, `DimensionQuestion`, `DeskAccess`. | [#66](https://github.com/LinnKhantCho2002/CS651-Project2/issues/66) |
| [frontend/src/LayoutNotes.jsx](https://github.com/LinnKhantCho2002/CS651-Project2/blob/0d96c1c19cd0dcedbd2655d81dd24db305be773b/frontend/src/LayoutNotes.jsx) | Display suggested moves, reasons, and linked requirements alongside the plan. `RoomDrawing`, `LayoutNotes`. | [#67](https://github.com/LinnKhantCho2002/CS651-Project2/issues/67) |
| [frontend/src/MovingPlan.jsx](https://github.com/LinnKhantCho2002/CS651-Project2/blob/0d96c1c19cd0dcedbd2655d81dd24db305be773b/frontend/src/MovingPlan.jsx) | Render the selected version and order the furniture moves for printing. `MovingPlan`. | [#68](https://github.com/LinnKhantCho2002/CS651-Project2/issues/68) |
| [frontend/src/OutlineEditor.jsx](https://github.com/LinnKhantCho2002/CS651-Project2/blob/0d96c1c19cd0dcedbd2655d81dd24db305be773b/frontend/src/OutlineEditor.jsx) | Edit the perimeter of a furniture footprint. `OutlineEditor`. | [#69](https://github.com/LinnKhantCho2002/CS651-Project2/issues/69) |
| [frontend/src/PhotoImportPanel.jsx](https://github.com/LinnKhantCho2002/CS651-Project2/blob/0d96c1c19cd0dcedbd2655d81dd24db305be773b/frontend/src/PhotoImportPanel.jsx) | Connect Google Photos, select images, and review the imported photos. `PhotoImportPanel`. | [#8](https://github.com/LinnKhantCho2002/CS651-Project2/issues/8) |
| [frontend/src/PlanHistoryScreen.jsx](https://github.com/LinnKhantCho2002/CS651-Project2/blob/0d96c1c19cd0dcedbd2655d81dd24db305be773b/frontend/src/PlanHistoryScreen.jsx) | Browse, reopen, and print a specific version of a room. `PlanHistoryScreen`. | [#70](https://github.com/LinnKhantCho2002/CS651-Project2/issues/70) |
| [frontend/src/ProjectHistory.jsx](https://github.com/LinnKhantCho2002/CS651-Project2/blob/0d96c1c19cd0dcedbd2655d81dd24db305be773b/frontend/src/ProjectHistory.jsx) | Create, open, update, and remove account-owned rooms. `ProjectHistory`. | [#19](https://github.com/LinnKhantCho2002/CS651-Project2/issues/19) |
| [frontend/src/RecommendationPanel.jsx](https://github.com/LinnKhantCho2002/CS651-Project2/blob/0d96c1c19cd0dcedbd2655d81dd24db305be773b/frontend/src/RecommendationPanel.jsx) | Compare current and proposed layouts, apply a suggestion, or undo it. `RecommendationPanel`. | [#71](https://github.com/LinnKhantCho2002/CS651-Project2/issues/71) |
| [frontend/src/RoomOpenings.jsx](https://github.com/LinnKhantCho2002/CS651-Project2/blob/0d96c1c19cd0dcedbd2655d81dd24db305be773b/frontend/src/RoomOpenings.jsx) | Place and display doors and windows relative to the walls. `WindowMarks`, `RoomOpenings`. | [#72](https://github.com/LinnKhantCho2002/CS651-Project2/issues/72) |
| [frontend/src/RoomPreview.jsx](https://github.com/LinnKhantCho2002/CS651-Project2/blob/0d96c1c19cd0dcedbd2655d81dd24db305be773b/frontend/src/RoomPreview.jsx) | Switch between the 3D room, floor plan, and desk access view. `HeightInput`, `RoomPreview`, `RoomViews`. | [#73](https://github.com/LinnKhantCho2002/CS651-Project2/issues/73) |
| [frontend/src/StartingPosition.jsx](https://github.com/LinnKhantCho2002/CS651-Project2/blob/0d96c1c19cd0dcedbd2655d81dd24db305be773b/frontend/src/StartingPosition.jsx) | Record starting positions and fixed furniture, and display saved anchors. `StartingPosition`, `SavedPositions`. | [#74](https://github.com/LinnKhantCho2002/CS651-Project2/issues/74) |
| [frontend/src/VoiceBriefRecorder.jsx](https://github.com/LinnKhantCho2002/CS651-Project2/blob/0d96c1c19cd0dcedbd2655d81dd24db305be773b/frontend/src/VoiceBriefRecorder.jsx) | Record, replay, replace, or import audio for room analysis. `VoiceBriefRecorder`. | [#12](https://github.com/LinnKhantCho2002/CS651-Project2/issues/12) |
| [frontend/src/analytics.jsx](https://github.com/LinnKhantCho2002/CS651-Project2/blob/0d96c1c19cd0dcedbd2655d81dd24db305be773b/frontend/src/analytics.jsx) | Display available application and GA4 metrics with their observation periods. `Metrics`, `Activity`, `Ga4`, `Reports`, `Dashboard`. | [#75](https://github.com/LinnKhantCho2002/CS651-Project2/issues/75) |
| [frontend/src/auth.jsx](https://github.com/LinnKhantCho2002/CS651-Project2/blob/0d96c1c19cd0dcedbd2655d81dd24db305be773b/frontend/src/auth.jsx) | Share verified sign-in state with the workspace and handle sign-out. `AuthProvider`, `SessionBar`. | [#3](https://github.com/LinnKhantCho2002/CS651-Project2/issues/3) |
| [frontend/src/components.jsx](https://github.com/LinnKhantCho2002/CS651-Project2/blob/0d96c1c19cd0dcedbd2655d81dd24db305be773b/frontend/src/components.jsx) | Retain the common navigation, footer, and reusable interface elements from Project 1. `Navigation`, `Footer`, `PageHeading`, `StatCard`, `WorkspaceCard`, `FilterBar`, `FormField`. | [#76](https://github.com/LinnKhantCho2002/CS651-Project2/issues/76) |
| [frontend/src/furniture-model.js](https://github.com/LinnKhantCho2002/CS651-Project2/blob/0d96c1c19cd0dcedbd2655d81dd24db305be773b/frontend/src/furniture-model.js) | Construct furniture meshes from editable dimensions, appearance, and footprint. | [#77](https://github.com/LinnKhantCho2002/CS651-Project2/issues/77) |
| [frontend/src/login.jsx](https://github.com/LinnKhantCho2002/CS651-Project2/blob/0d96c1c19cd0dcedbd2655d81dd24db305be773b/frontend/src/login.jsx) | Connect the React login interface to Google sign-in and the workspace. `LoginPage`. | [#7](https://github.com/LinnKhantCho2002/CS651-Project2/issues/7) |
| [frontend/src/room-layout.js](https://github.com/LinnKhantCho2002/CS651-Project2/blob/0d96c1c19cd0dcedbd2655d81dd24db305be773b/frontend/src/room-layout.js) | Build the editor state and initial placement from reviewed geometry and inventory. | [#78](https://github.com/LinnKhantCho2002/CS651-Project2/issues/78) |
| [frontend/src/room-scene.js](https://github.com/LinnKhantCho2002/CS651-Project2/blob/0d96c1c19cd0dcedbd2655d81dd24db305be773b/frontend/src/room-scene.js) | Render the room, manage the camera, and translate pointer gestures into furniture moves. | [#79](https://github.com/LinnKhantCho2002/CS651-Project2/issues/79) |
| [frontend/src/static.js](https://github.com/LinnKhantCho2002/CS651-Project2/blob/0d96c1c19cd0dcedbd2655d81dd24db305be773b/frontend/src/static.js) | Load shared Bootstrap behavior and analytics on the public pages. | [#80](https://github.com/LinnKhantCho2002/CS651-Project2/issues/80) |
| [frontend/src/telemetry.js](https://github.com/LinnKhantCho2002/CS651-Project2/blob/0d96c1c19cd0dcedbd2655d81dd24db305be773b/frontend/src/telemetry.js) | Send supported workflow events and bounded client error categories. | [#33](https://github.com/LinnKhantCho2002/CS651-Project2/issues/33) |
| [frontend/src/workspace-api.js](https://github.com/LinnKhantCho2002/CS651-Project2/blob/0d96c1c19cd0dcedbd2655d81dd24db305be773b/frontend/src/workspace-api.js) | Validate server responses and issue authenticated room, project, and planning requests. | [#25](https://github.com/LinnKhantCho2002/CS651-Project2/issues/25) |
| [frontend/src/workspace.jsx](https://github.com/LinnKhantCho2002/CS651-Project2/blob/0d96c1c19cd0dcedbd2655d81dd24db305be773b/frontend/src/workspace.jsx) | Coordinate the editor, furniture controls, measurements, comparison, and saved room navigation. `NumericField`, `FrontMark`, `FurnitureItem`, `RoomCanvas`, `MeasurementPanel`, `Workspace`, `WorkspaceSession`. | [#9](https://github.com/LinnKhantCho2002/CS651-Project2/issues/9) |

</details>

<details>
<summary>Public pages and styles (10 files)</summary>

| Source file | Responsibility | Issue |
| --- | --- | --- |
| [frontend/public/about.html](https://github.com/LinnKhantCho2002/CS651-Project2/blob/0d96c1c19cd0dcedbd2655d81dd24db305be773b/frontend/public/about.html) | Present Roomwise and its purpose on the public site. | [#93](https://github.com/LinnKhantCho2002/CS651-Project2/issues/93) |
| [frontend/public/analytics.css](https://github.com/LinnKhantCho2002/CS651-Project2/blob/0d96c1c19cd0dcedbd2655d81dd24db305be773b/frontend/public/analytics.css) | Style the analytics metrics and dashboard layout. | [#94](https://github.com/LinnKhantCho2002/CS651-Project2/issues/94) |
| [frontend/public/analytics.html](https://github.com/LinnKhantCho2002/CS651-Project2/blob/0d96c1c19cd0dcedbd2655d81dd24db305be773b/frontend/public/analytics.html) | Load the internal analytics interface and its styles. | [#95](https://github.com/LinnKhantCho2002/CS651-Project2/issues/95) |
| [frontend/public/app.html](https://github.com/LinnKhantCho2002/CS651-Project2/blob/0d96c1c19cd0dcedbd2655d81dd24db305be773b/frontend/public/app.html) | Load the Roomwise editor bundle and studio styles. | [#96](https://github.com/LinnKhantCho2002/CS651-Project2/issues/96) |
| [frontend/public/contact.html](https://github.com/LinnKhantCho2002/CS651-Project2/blob/0d96c1c19cd0dcedbd2655d81dd24db305be773b/frontend/public/contact.html) | Provide the public contact page and site navigation. | [#97](https://github.com/LinnKhantCho2002/CS651-Project2/issues/97) |
| [frontend/public/index.html](https://github.com/LinnKhantCho2002/CS651-Project2/blob/0d96c1c19cd0dcedbd2655d81dd24db305be773b/frontend/public/index.html) | Give visitors entry points to their own room and the example. | [#98](https://github.com/LinnKhantCho2002/CS651-Project2/issues/98) |
| [frontend/public/login.html](https://github.com/LinnKhantCho2002/CS651-Project2/blob/0d96c1c19cd0dcedbd2655d81dd24db305be773b/frontend/public/login.html) | Load the Roomwise sign-in interface. | [#99](https://github.com/LinnKhantCho2002/CS651-Project2/issues/99) |
| [frontend/public/privacy.html](https://github.com/LinnKhantCho2002/CS651-Project2/blob/0d96c1c19cd0dcedbd2655d81dd24db305be773b/frontend/public/privacy.html) | Explain which user media and authorizations Roomwise uses. | [#100](https://github.com/LinnKhantCho2002/CS651-Project2/issues/100) |
| [frontend/public/studio.css](https://github.com/LinnKhantCho2002/CS651-Project2/blob/0d96c1c19cd0dcedbd2655d81dd24db305be773b/frontend/public/studio.css) | Lay out the editor navigation, canvas, furniture inspector, and desk access results. | [#101](https://github.com/LinnKhantCho2002/CS651-Project2/issues/101) |
| [frontend/public/styles.css](https://github.com/LinnKhantCho2002/CS651-Project2/blob/0d96c1c19cd0dcedbd2655d81dd24db305be773b/frontend/public/styles.css) | Define shared page, component, and print styles. | [#102](https://github.com/LinnKhantCho2002/CS651-Project2/issues/102) |

</details>

<details>
<summary>Express and provider services (21 files)</summary>

| Source file | Responsibility | Issue |
| --- | --- | --- |
| [backend/src/app.js](https://github.com/LinnKhantCho2002/CS651-Project2/blob/0d96c1c19cd0dcedbd2655d81dd24db305be773b/backend/src/app.js) | Register middleware, serve the frontend, and mount protected application routes. | [#22](https://github.com/LinnKhantCho2002/CS651-Project2/issues/22) |
| [backend/src/config.js](https://github.com/LinnKhantCho2002/CS651-Project2/blob/0d96c1c19cd0dcedbd2655d81dd24db305be773b/backend/src/config.js) | Read environment settings for authentication, providers, persistence, and analytics. | [#58](https://github.com/LinnKhantCho2002/CS651-Project2/issues/58) |
| [backend/src/errors.js](https://github.com/LinnKhantCho2002/CS651-Project2/blob/0d96c1c19cd0dcedbd2655d81dd24db305be773b/backend/src/errors.js) | Translate application failures into consistent HTTP responses. | [#59](https://github.com/LinnKhantCho2002/CS651-Project2/issues/59) |
| [backend/src/middleware/auth.js](https://github.com/LinnKhantCho2002/CS651-Project2/blob/0d96c1c19cd0dcedbd2655d81dd24db305be773b/backend/src/middleware/auth.js) | Verify Firebase ID tokens and enforce permissions on protected routes. | [#4](https://github.com/LinnKhantCho2002/CS651-Project2/issues/4) |
| [backend/src/routes/plan-history.js](https://github.com/LinnKhantCho2002/CS651-Project2/blob/0d96c1c19cd0dcedbd2655d81dd24db305be773b/backend/src/routes/plan-history.js) | List, save, and reopen immutable versions for the authenticated project owner. | [#60](https://github.com/LinnKhantCho2002/CS651-Project2/issues/60) |
| [backend/src/routes/plans.js](https://github.com/LinnKhantCho2002/CS651-Project2/blob/0d96c1c19cd0dcedbd2655d81dd24db305be773b/backend/src/routes/plans.js) | Handle authenticated recommendation requests and link results to the planning workflow. | [#61](https://github.com/LinnKhantCho2002/CS651-Project2/issues/61) |
| [backend/src/routes/workspace.js](https://github.com/LinnKhantCho2002/CS651-Project2/blob/0d96c1c19cd0dcedbd2655d81dd24db305be773b/backend/src/routes/workspace.js) | Handle room analysis and project operations. | [#28](https://github.com/LinnKhantCho2002/CS651-Project2/issues/28) |
| [backend/src/schemas.js](https://github.com/LinnKhantCho2002/CS651-Project2/blob/0d96c1c19cd0dcedbd2655d81dd24db305be773b/backend/src/schemas.js) | Validate incoming requests, model output, and saved room data. | [#27](https://github.com/LinnKhantCho2002/CS651-Project2/issues/27) |
| [backend/src/server.js](https://github.com/LinnKhantCho2002/CS651-Project2/blob/0d96c1c19cd0dcedbd2655d81dd24db305be773b/backend/src/server.js) | Start the HTTP service using the configured port. | [#2](https://github.com/LinnKhantCho2002/CS651-Project2/issues/2) |
| [backend/src/services/analytics.js](https://github.com/LinnKhantCho2002/CS651-Project2/blob/0d96c1c19cd0dcedbd2655d81dd24db305be773b/backend/src/services/analytics.js) | Read GA4 metrics and aggregate successful application events by date. | [#62](https://github.com/LinnKhantCho2002/CS651-Project2/issues/62) |
| [backend/src/services/explanations.js](https://github.com/LinnKhantCho2002/CS651-Project2/blob/0d96c1c19cd0dcedbd2655d81dd24db305be773b/backend/src/services/explanations.js) | Associate placement reasons with reviewed requirements. | [#43](https://github.com/LinnKhantCho2002/CS651-Project2/issues/43) |
| [backend/src/services/fit-facing-target.js](https://github.com/LinnKhantCho2002/CS651-Project2/blob/0d96c1c19cd0dcedbd2655d81dd24db305be773b/backend/src/services/fit-facing-target.js) | Fit a seating piece toward its requested target while preserving room constraints. | [#63](https://github.com/LinnKhantCho2002/CS651-Project2/issues/63) |
| [backend/src/services/fit-suggested-layout.js](https://github.com/LinnKhantCho2002/CS651-Project2/blob/0d96c1c19cd0dcedbd2655d81dd24db305be773b/backend/src/services/fit-suggested-layout.js) | Resolve placement conflicts and evaluate seating and desk access. | [#64](https://github.com/LinnKhantCho2002/CS651-Project2/issues/64) |
| [backend/src/services/gemini.js](https://github.com/LinnKhantCho2002/CS651-Project2/blob/0d96c1c19cd0dcedbd2655d81dd24db305be773b/backend/src/services/gemini.js) | Process selected photos and audio and validate provider results. | [#30](https://github.com/LinnKhantCho2002/CS651-Project2/issues/30) |
| [backend/src/services/google-signin.js](https://github.com/LinnKhantCho2002/CS651-Project2/blob/0d96c1c19cd0dcedbd2655d81dd24db305be773b/backend/src/services/google-signin.js) | Manage the browser-bound Google sign-in exchange. | [#65](https://github.com/LinnKhantCho2002/CS651-Project2/issues/65) |
| [backend/src/services/media.js](https://github.com/LinnKhantCho2002/CS651-Project2/blob/0d96c1c19cd0dcedbd2655d81dd24db305be773b/backend/src/services/media.js) | Validate uploaded audio before provider processing. | [#29](https://github.com/LinnKhantCho2002/CS651-Project2/issues/29) |
| [backend/src/services/photos.js](https://github.com/LinnKhantCho2002/CS651-Project2/blob/0d96c1c19cd0dcedbd2655d81dd24db305be773b/backend/src/services/photos.js) | Manage Photos authorization, picker selections, and selected image retrieval. | [#6](https://github.com/LinnKhantCho2002/CS651-Project2/issues/6) |
| [backend/src/services/planner.js](https://github.com/LinnKhantCho2002/CS651-Project2/blob/0d96c1c19cd0dcedbd2655d81dd24db305be773b/backend/src/services/planner.js) | Orchestrate candidate layouts, checked placements, and explanations. | [#42](https://github.com/LinnKhantCho2002/CS651-Project2/issues/42) |
| [backend/src/services/projects.js](https://github.com/LinnKhantCho2002/CS651-Project2/blob/0d96c1c19cd0dcedbd2655d81dd24db305be773b/backend/src/services/projects.js) | Store account-owned projects, reviewed data, and plan versions. | [#31](https://github.com/LinnKhantCho2002/CS651-Project2/issues/31) |
| [backend/src/services/requirements.js](https://github.com/LinnKhantCho2002/CS651-Project2/blob/0d96c1c19cd0dcedbd2655d81dd24db305be773b/backend/src/services/requirements.js) | Build source-linked constraints and preferences from the reviewed room. | [#41](https://github.com/LinnKhantCho2002/CS651-Project2/issues/41) |
| [backend/src/services/telemetry.js](https://github.com/LinnKhantCho2002/CS651-Project2/blob/0d96c1c19cd0dcedbd2655d81dd24db305be773b/backend/src/services/telemetry.js) | Record bounded operational events and deliver configured GA4 events. | [#32](https://github.com/LinnKhantCho2002/CS651-Project2/issues/32) |

</details>

<details>
<summary>Shared planning and analytics (10 files)</summary>

| Source file | Responsibility | Issue |
| --- | --- | --- |
| [shared/analytics-events.js](https://github.com/LinnKhantCho2002/CS651-Project2/blob/0d96c1c19cd0dcedbd2655d81dd24db305be773b/shared/analytics-events.js) | Share supported analytics event names and display labels across the client and server. | [#82](https://github.com/LinnKhantCho2002/CS651-Project2/issues/82) |
| [shared/desk-access.js](https://github.com/LinnKhantCho2002/CS651-Project2/blob/0d96c1c19cd0dcedbd2655d81dd24db305be773b/shared/desk-access.js) | Evaluate entrance reachability, swept chair movement, and dimension sensitivity. | [#83](https://github.com/LinnKhantCho2002/CS651-Project2/issues/83) |
| [shared/explanation-links.js](https://github.com/LinnKhantCho2002/CS651-Project2/blob/0d96c1c19cd0dcedbd2655d81dd24db305be773b/shared/explanation-links.js) | Validate references between recommendation reasons and reviewed requirements. | [#84](https://github.com/LinnKhantCho2002/CS651-Project2/issues/84) |
| [shared/furniture-appearance.js](https://github.com/LinnKhantCho2002/CS651-Project2/blob/0d96c1c19cd0dcedbd2655d81dd24db305be773b/shared/furniture-appearance.js) | Resolve visual categories, model heights, and categories that affect planning. | [#85](https://github.com/LinnKhantCho2002/CS651-Project2/issues/85) |
| [shared/furniture-facing.js](https://github.com/LinnKhantCho2002/CS651-Project2/blob/0d96c1c19cd0dcedbd2655d81dd24db305be773b/shared/furniture-facing.js) | Resolve the front of directional pieces and test usable seating space. | [#86](https://github.com/LinnKhantCho2002/CS651-Project2/issues/86) |
| [shared/layout-geometry.js](https://github.com/LinnKhantCho2002/CS651-Project2/blob/0d96c1c19cd0dcedbd2655d81dd24db305be773b/shared/layout-geometry.js) | Calculate rotated footprints, boundaries, doorway conflicts, and rug layering. | [#87](https://github.com/LinnKhantCho2002/CS651-Project2/issues/87) |
| [shared/layout-suggestions.js](https://github.com/LinnKhantCho2002/CS651-Project2/blob/0d96c1c19cd0dcedbd2655d81dd24db305be773b/shared/layout-suggestions.js) | Validate proposed placement changes against the reviewed room, inventory, and fixed items. | [#88](https://github.com/LinnKhantCho2002/CS651-Project2/issues/88) |
| [shared/photo-evidence.js](https://github.com/LinnKhantCho2002/CS651-Project2/blob/0d96c1c19cd0dcedbd2655d81dd24db305be773b/shared/photo-evidence.js) | Reconcile observations across views and identify retained fixtures. | [#89](https://github.com/LinnKhantCho2002/CS651-Project2/issues/89) |
| [shared/reviewed-footprints.js](https://github.com/LinnKhantCho2002/CS651-Project2/blob/0d96c1c19cd0dcedbd2655d81dd24db305be773b/shared/reviewed-footprints.js) | Combine photo estimates, measured dimensions, and user-corrected shapes. | [#91](https://github.com/LinnKhantCho2002/CS651-Project2/issues/91) |
| [shared/starting-position.js](https://github.com/LinnKhantCho2002/CS651-Project2/blob/0d96c1c19cd0dcedbd2655d81dd24db305be773b/shared/starting-position.js) | Validate recorded furniture anchors against the room geometry. | [#92](https://github.com/LinnKhantCho2002/CS651-Project2/issues/92) |

</details>

<details>
<summary>Build, deployment and database rules (3 files)</summary>

| Source file | Responsibility | Issue |
| --- | --- | --- |
| [Dockerfile](https://github.com/LinnKhantCho2002/CS651-Project2/blob/0d96c1c19cd0dcedbd2655d81dd24db305be773b/Dockerfile) | Build the frontend and package it with the Express server and audio tooling. | [#104](https://github.com/LinnKhantCho2002/CS651-Project2/issues/104) |
| [firestore.rules](https://github.com/LinnKhantCho2002/CS651-Project2/blob/0d96c1c19cd0dcedbd2655d81dd24db305be773b/firestore.rules) | Restrict direct client access to server-managed application data. | [#34](https://github.com/LinnKhantCho2002/CS651-Project2/issues/34) |
| [frontend/build.mjs](https://github.com/LinnKhantCho2002/CS651-Project2/blob/0d96c1c19cd0dcedbd2655d81dd24db305be773b/frontend/build.mjs) | Bundle React entry points and copy the public assets into the deployment output. | [#103](https://github.com/LinnKhantCho2002/CS651-Project2/issues/103) |

</details>

## Issue board progress

Every application source file has its own GitHub issue ([component-to-issue map](https://github.com/LinnKhantCho2002/CS651-Project2/blob/main/docs/component-issues.md)). Work moved across the [issue board](https://github.com/users/LinnKhantCho2002/projects/1) as follows. The counts reflect the filter visible in each capture. See [[Release-verification]] for the November 30 closeout.

| Captured (Pacific) | Scope | What changed |
| --- | --- | --- |
| Oct 22, 2026, 11:00 a.m. | Sprint 1 | Seven cards in the filtered backlog, before RW-01 was added |
| Oct 22, 2026, 2:12 p.m. | Sprint 1 | Eight cards in Backlog after RW-01 was added |
| Nov 3, 2026 | Sprint 2 kickoff | Thirteen cards in Backlog, one Ready |
| Nov 19, 2026 | Sprint 2 progress | Ten Done, four In Progress, one in Review |
| Nov 29, 2026 | Sprint 2 | Eleven Done, four In Progress, none in Review |

**October 22, 11:00 a.m.: Sprint 1 backlog**

<img width="3840" height="2252" alt="Issue board, October 22 2026 11:00 a.m." src="https://github.com/user-attachments/assets/4652ca0a-09cc-462e-9760-7af7de69f66e" />

**October 22, 2:12 p.m.: Sprint 1 with RW-01 added**

<img alt="Issue board, October 22 2026 2:12 p.m." src="https://github.com/user-attachments/assets/50e9f3c8-e0c9-431a-ba63-01ff80f381af" />

**November 3: Sprint 2 kickoff**

<img alt="Issue board, November 3 2026" src="https://github.com/user-attachments/assets/ac476e95-4cab-45e3-a922-0cba5825b340" />

**November 19: Sprint 2 progress**

<img alt="Issue board, November 19 2026" src="https://github.com/user-attachments/assets/de8dab28-f84c-44a3-b6ef-571e6a697c8f" />

**November 29: Sprint 2 state**

<img alt="Issue board, November 29 2026" src="https://github.com/user-attachments/assets/faf2fea4-b96b-4378-8295-0a5da41de64b" />

## Commit history

Main branch on November 19, after the explanation-agent and analytics merges. [Live commit history](https://github.com/LinnKhantCho2002/CS651-Project2/commits/main/)

<img alt="Commit history, November 19 2026" src="https://github.com/user-attachments/assets/e6efcd11-3197-4de7-afda-46efcc488e25" />
