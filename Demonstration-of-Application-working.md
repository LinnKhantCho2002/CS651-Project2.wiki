# Demonstration of Application working

The [[YouTube Video]] page links the presentation slides and tracks publication of the recording. [[Release-verification]] records the November 30 checks. This page lists what each part of the app does and the evidence that it works on the deployed service.

## Teammate result screenshots

Capture the same sequence in each teammate’s own account. Use the same room name throughout one person’s sequence so the reader can follow their result. Each teammate can use a different room.

| Capture | What should be visible |
| --- | --- |
| 1. Baseline result | Select a room photo through Google Photos, record a short goal and analyze. Capture the room name, a detected piece and the resulting goal or layout. This is the individual result screenshot. |
| 2. Changed photo | Add another view of the same room to Google Photos. Show the new photo in the account. Keep the original voice clip if available and analyze with the new view included. Capture the actual inventory difference, or record that the model found none. |
| 3. Changed voice | Keep the photo selection fixed. Record a different goal and capture the playable memo. After analysis, capture the new transcript or extracted goal next to the earlier result. |

Use separate captures when the input and result appear on different screens. Caption each with the teammate’s name, room name and observed change. Crop out email addresses, account IDs and unrelated photos. The October import screenshots below document account access. Linn’s reference run is below. Shubham’s independent result and the controlled changed-photo and changed-voice comparisons are still pending.

## Linn Khant Cho’s result — Window desk and clear entry

These November 24 screenshots follow an assisted production verification run in Linn’s account. They show the interface at the time of the run.

**1. Acquire the photo and voice memo.** Google Photos supplied the selected room image. A seven-second synthesized test memo was uploaded through **Choose a voice memo**. The browser shows it ready for playback and analysis. This documents audio upload and processing. A presenter can use **Record voice brief** to demonstrate their own microphone.

![Imported room photo, seven-second memo and playback controls](https://raw.githubusercontent.com/wiki/LinnKhantCho2002/CS651-Project2/evidence/linn-photo-voice.png)

**2. Read the Gemini output.** The photo analysis identified a green upholstered sofa and wooden coffee table. The audio transcript requests a desk by the window, a clear lower-left entrance and retention of the sofa and coffee table. The review form separates goals, items to keep and requested changes.

![Furniture inventory and source photo beside the transcript and extracted goals](https://raw.githubusercontent.com/wiki/LinnKhantCho2002/CS651-Project2/evidence/linn-gemini-results.png)

**3. Inspect the agent execution and suggestion.** Cloud Logging recorded the requirements, layout and explanation stages under one request on Cloud Run revision `roomwise-00034-wuy`. The proposed arrangement moves the desk and chair near the window and keeps the entrance clear. The editor lets the user compare, apply or keep the current layout.

![Google Cloud Logs Explorer showing three completed ADK stage calls](https://raw.githubusercontent.com/wiki/LinnKhantCho2002/CS651-Project2/evidence/adk-execution.png)

![Original and proposed floor plans with the agent’s explanation](https://raw.githubusercontent.com/wiki/LinnKhantCho2002/CS651-Project2/evidence/linn-agent-output.png)

The agents run inside the Roomwise Cloud Run service. The November 30 deployment view below shows the current release carrying 100% of traffic. The November 24 execution trace above comes from the earlier revision used for that run.

![Roomwise Cloud Run service, region and active revision with 100 percent traffic](https://raw.githubusercontent.com/wiki/LinnKhantCho2002/CS651-Project2/evidence/cloud-run-revision.png)

**4. Apply and save.** The editor shows the writing desk selected in the applied arrangement. The saved-room library confirms that *Window desk and clear entry* is saved.

![Applied layout with writing desk selected by the window](https://raw.githubusercontent.com/wiki/LinnKhantCho2002/CS651-Project2/evidence/linn-applied-layout.png)

![Roomwise confirms the named project was saved](https://raw.githubusercontent.com/wiki/LinnKhantCho2002/CS651-Project2/evidence/linn-saved-room.png)

**5. Verify stored data.** The following console capture is from a separate November 30 database check. The [[Google Database]] page shows the same test document before an edit, after the edit and after deletion.

![Firestore console showing the edited test project and desk position](https://raw.githubusercontent.com/wiki/LinnKhantCho2002/CS651-Project2/evidence/firestore-after.png)

## Recording a memo in the current editor

In a separate November 30 local browser check, Chrome supplied synthetic microphone input to the application’s native recorder. At three seconds, the editor showed the running timer and **Stop recording**. Stopping produced a clip that played in the browser. This check used no model calls. The production result above used the uploaded memo.

![Current room editor recording a three-second voice memo with stop and cancel controls](https://raw.githubusercontent.com/wiki/LinnKhantCho2002/CS651-Project2/evidence/recording-in-progress.png)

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

Shubham’s independent result, the controlled photo and voice comparisons and the unlisted presentation recording remain outstanding. The professor’s production sign-in and Photos access also await direct confirmation.

[Full verification notes](https://github.com/LinnKhantCho2002/CS651-Project2/blob/main/docs/sprint-2.md)
