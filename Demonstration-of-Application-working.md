# Demonstration of Application working

The [[YouTube Video]] page links the presentation slides and tracks publication of the recording. [[Release-verification]] records the November 30 checks. This page lists what each part of the app does and the evidence that it works on the deployed service.

## Feature checklist

| Feature | How to see it |
| --- | --- |
| Google sign-in | [Sign in](https://roomwise-348532082235.us-west1.run.app/login.html) → **Continue with Google** |
| Google Photos import | **Room photos → Connect Google Photos → Choose room photos**; thumbnails appear after selection |
| Device photo upload | **Upload from device**: up to three JPEG, PNG or WebP photos. A single photo is enough to start |
| Voice brief or typed goal (optional) | **Record voice brief**, stop, then play it back; or **Add a goal (optional)** |
| Gemini analysis | **Analyze room**: detected furniture, transcript, extracted goals and uncertainty |
| Estimated draft | After analysis the editor opens an estimated first draft in 2D and 3D; **Build with estimates** works before measurements are entered |
| Review and measurements | Correct items and goals, confirm room width, depth and doorway |
| Editable layout | **Build editable layout** / **Update editable layout**: floor plan and 3D view; drag, resize or rotate furniture |
| ADK suggestion | **Suggest a new layout**: compare current and proposed positions, read the explanation, **Apply suggested layout** |
| Save and update | **Save room**, then move a piece and **Save changes** |
| Plan versions | **Versions and print → Save plan version**, **View version**, **Print moving plan** |
| Reopen and delete | **My saved layouts → Open / Delete** |
| Analytics dashboard | **Analytics** (team accounts only) |

## Evidence

**Real Google Photos import (October 27, deployed).** Two independent accounts signed in, gave separate Photos consent, picked a newly uploaded image, and the backend retrieved it.

<img alt="Photos import with a school account" src="https://raw.githubusercontent.com/LinnKhantCho2002/CS651-Project2/main/docs/evidence/sprint-1/live-edu-real-photo-import.png" />

<img alt="Photos import with a personal account" src="https://raw.githubusercontent.com/LinnKhantCho2002/CS651-Project2/main/docs/evidence/sprint-1/live-personal-real-photo-import.png" />

**Sign-out clears the session.** Photos and the saved layout disappear from the screen after signing out.

<img alt="Signed out, state cleared" src="https://raw.githubusercontent.com/LinnKhantCho2002/CS651-Project2/main/docs/evidence/sprint-1/live-signout-state-cleared.png" />

**Save, update and recover (November 5, deployed).**

<img alt="Project saved" src="https://raw.githubusercontent.com/LinnKhantCho2002/CS651-Project2/main/docs/evidence/sprint-2/live-project-saved.png" />

<img alt="Project updated" src="https://raw.githubusercontent.com/LinnKhantCho2002/CS651-Project2/main/docs/evidence/sprint-2/live-project-updated.png" />

<img alt="Recoverable error shown" src="https://raw.githubusercontent.com/LinnKhantCho2002/CS651-Project2/main/docs/evidence/sprint-2/live-project-recoverable-error.png" />

<img alt="Project recovered" src="https://raw.githubusercontent.com/LinnKhantCho2002/CS651-Project2/main/docs/evidence/sprint-2/live-project-recovered.png" />

**Gemini photo and audio analysis in production (November 24).** Cloud Logging shows a photo analysis completing in 13.7 s and the audio analysis of the same request in 2.7 s, and ADK layout calls running. See [[Analytics and logging|Analytics-Logging]].

## Photo-first check (November 30)

A Chrome session uploaded one sample living-room photo from the device and skipped the voice memo, typed goal and measurements. Against real Vertex AI and Firestore, one Gemini photo call took 11.8 seconds and found eight pieces (sofa, side table, coffee table, armchair, bookshelf, desk, desk chair, floor lamp). The editor opened an estimated 4.8 × 4 m draft; the tester resized, moved and rotated a piece, opened the 3D view, saved, refreshed and reopened the same room. A separate check added the typed goal "Leave the window accessible", which survived analysis and saving. On the deployed site, the Project 1 homepage's **Plan my room** button reached the Cloud Run sign-in. [Test notes](https://github.com/LinnKhantCho2002/CS651-Project2/blob/main/docs/evidence/sprint-2/local-verification/2026-11-30-photo-first.md)

## Release checks (November 29)

- Cloud Run served revision `roomwise-main-cf474464537c` (GitHub main `cf47446`) with 100% of traffic. The health endpoint reported sign-in, Photos, database, model and analytics configured.
- 55 backend and 34 layout tests passed. Chrome and WebKit passed the desktop and mobile browser suite with zero page errors.
- Deployed pages (home, About, Contact, Privacy, sign-in, example editor, analytics) loaded in Chrome with no failed requests.
- A signed-in Safari session rotated a side table, saved, reopened it and saw the change.
- A localhost run against real Vertex AI and Firestore analyzed photos with WebM and MP4 audio, then created, reopened, updated and deleted the projects.

## Still to record

The final video adds live runs by two team members with their own accounts, a newly added photo and a new voice brief that change the result, and the professor's sign-in.

[Full verification notes](https://github.com/LinnKhantCho2002/CS651-Project2/blob/main/docs/sprint-2.md)
