# Description

Roomwise is an ERN single-page application (Express, React, Node.js). One Docker container on **Google Cloud Run** serves both the React frontend and the Express API from the same HTTPS origin. Users reach it from **Plan my room** or **Login** on the Project 1 S3 front page. **Roomwise** and **Home** return there from Project 2.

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
