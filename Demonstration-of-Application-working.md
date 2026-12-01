# Demonstration of Application working

Roomwise used a room photo and a spoken goal to suggest a furniture arrangement. The screenshots follow the inputs, Gemini results, agent suggestion and saved layout. [[Release-verification]] describes the deployed service and the browser checks.

## Linn Khant Cho’s result — Window desk and clear entry

These November 24 screenshots follow an assisted production verification run in Linn’s account. They show the interface at the time of the run.

**1. Photo and voice input.** Google Photos supplied the selected room image. A seven-second synthesized test memo was uploaded through **Choose a voice memo**. The browser shows it ready for playback and analysis.

![Imported room photo, seven-second memo and playback controls](https://raw.githubusercontent.com/wiki/LinnKhantCho2002/CS651-Project2/evidence/linn-photo-voice.png)

**2. Gemini results.** The photo analysis identified a green upholstered sofa and wooden coffee table. The audio transcript requests a desk by the window, a clear lower-left entrance and retention of the sofa and coffee table. The review form separates goals, items to keep and requested changes.

![Furniture inventory and source photo beside the transcript and extracted goals](https://raw.githubusercontent.com/wiki/LinnKhantCho2002/CS651-Project2/evidence/linn-gemini-results.png)

**3. Agent execution and suggested layout.** Cloud Logging recorded the requirements, layout and explanation stages under one request on Cloud Run revision `roomwise-00034-wuy`. The proposed arrangement moves the desk and chair near the window and keeps the entrance clear. The editor lets the user compare, apply or keep the current layout.

![Google Cloud Logs Explorer showing three completed ADK stage calls](https://raw.githubusercontent.com/wiki/LinnKhantCho2002/CS651-Project2/evidence/adk-execution.png)

![Original and proposed floor plans with the agent’s explanation](https://raw.githubusercontent.com/wiki/LinnKhantCho2002/CS651-Project2/evidence/linn-agent-output.png)

The agents run inside the Roomwise Cloud Run service. The November 30 deployment view below shows the revision carrying 100% of traffic when the screenshot was taken. The November 24 execution trace above comes from the earlier revision used for that run.

![Roomwise Cloud Run service, region and active revision with 100 percent traffic](https://raw.githubusercontent.com/wiki/LinnKhantCho2002/CS651-Project2/evidence/cloud-run-revision.png)

**4. Applied and saved layout.** The editor shows the writing desk selected in the applied arrangement. The saved-room library confirms that *Window desk and clear entry* is saved.

![Applied layout with writing desk selected by the window](https://raw.githubusercontent.com/wiki/LinnKhantCho2002/CS651-Project2/evidence/linn-applied-layout.png)

![Roomwise confirms the named project was saved](https://raw.githubusercontent.com/wiki/LinnKhantCho2002/CS651-Project2/evidence/linn-saved-room.png)

**5. Stored room data.** The following console capture is from a separate November 30 database check. The [[Google Database]] page shows the same test document before an edit, after the edit and after deletion.

![Firestore console showing the edited test project and desk position](https://raw.githubusercontent.com/wiki/LinnKhantCho2002/CS651-Project2/evidence/firestore-after.png)

## Shubham Malviya’s bedroom layout

Shubham used Roomwise on Cloud Run with a bedroom photo and a typed goal. He wanted to orient his bed toward the window and move his workspace away from the clutter. The voice recorder is idle in this capture. The sidebar identifies Shubham’s verified account. His email address is redacted.

![Shubham’s bedroom photo and typed goal in the room editor](https://raw.githubusercontent.com/wiki/LinnKhantCho2002/CS651-Project2/evidence/shubham-brief.png)

The 2D plan shows the bed on the right, the desk and office chair on the left, and the door area in the upper-left corner. The displayed plan measures 4.8 m by 4.0 m. These are the editor’s dimensions. The screenshots do not establish the room’s measured size.

![Bedroom floor plan with the bed, desk, office chair and door area](https://raw.githubusercontent.com/wiki/LinnKhantCho2002/CS651-Project2/evidence/shubham-floor-plan.png)

In the 3D view, the desk is selected and its rotation control reads 90°. Both views let the user inspect the furniture arrangement from a different angle.

![Bedroom in 3D with the desk selected and its rotation control visible](https://raw.githubusercontent.com/wiki/LinnKhantCho2002/CS651-Project2/evidence/shubham-3d-layout.png)

## Priyansh Patel’s living-room layout

**First room.** In Priyansh’s signed-in Cloud Run session, the editor shows the first photo and the status **Reading your room photos…**. The photo shows a gray sofa, a low coffee table with an irregular outline and pink upholstered seating.

![First living-room photo with analysis in progress](https://raw.githubusercontent.com/wiki/LinnKhantCho2002/CS651-Project2/evidence/priyansh-first-photo.png)

The 2D plan labels the three-seater sofa and coffee table. Its simplified footprints approximate their shapes. The 2D and 3D inspectors both place the selected sofa at X = 1.20 m and Y = 2.16 m with 0° rotation.

![First floor plan with the three-seater sofa selected](https://raw.githubusercontent.com/wiki/LinnKhantCho2002/CS651-Project2/evidence/priyansh-floor-plan.png)

![Same sofa and coordinates in the 3D inspector](https://raw.githubusercontent.com/wiki/LinnKhantCho2002/CS651-Project2/evidence/priyansh-3d-layout.png)

**Second room.** A different photo shows seating around a fireplace. Its floor plan labels a leather sofa and an upholstered sofa on opposite sides, a leather pouf and a coffee table with clipped corners. The selected upholstered sofa faces left at 90°.

![Second living-room photo shown during analysis](https://raw.githubusercontent.com/wiki/LinnKhantCho2002/CS651-Project2/evidence/priyansh-second-photo.png)

![Second floor plan with two facing sofas and the upholstered sofa selected](https://raw.githubusercontent.com/wiki/LinnKhantCho2002/CS651-Project2/evidence/priyansh-second-floor-plan.png)

**Saved projects.** Priyansh’s library lists two projects, named **2** and **1**, each with **History**, **Open** and **Delete** controls.

![Two projects listed in Priyansh’s saved-layout library](https://raw.githubusercontent.com/wiki/LinnKhantCho2002/CS651-Project2/evidence/priyansh-saved-rooms.png)

## Changing the photos and voice memo

On November 30, Linn used the deployed editor to analyze the same sample room three times. Google Photos supplied two crops of one sample image, one showing the seating area and one showing the desk. Each run used an uploaded synthesized voice memo. The room dimensions were left at their defaults.

![Google Photos Picker with the seating-area and desk-area crops selected](https://raw.githubusercontent.com/wiki/LinnKhantCho2002/CS651-Project2/evidence/input-comparison-picker.png)

| Run | Selected photos | Spoken request | What Roomwise returned |
| --- | --- | --- | --- |
| 1 | Seating area | Move the desk near the window, keep the entrance clear and retain the sofa and coffee table. | Four pieces: sofa, coffee table, side table and floor lamp. |
| 2 | Seating area and desk area | Same seven-second memo as run 1. | Eight pieces. The review added a bookshelf, desk, desk chair and armchair. |
| 3 | Same two photos as run 2 | Move the reading chair next to the bookcase and keep the desk in place. | Eight pieces. The transcript reflected the new four-second memo, and the requested change became moving the reading chair next to the bookcase. |

**Run 1.** The review shows the seating photo, four detected pieces and the desk-by-window transcript. The desk appears in the spoken goal before it appears in the photos.

![Single-photo review with four pieces and the first memo’s transcript and goals](https://raw.githubusercontent.com/wiki/LinnKhantCho2002/CS651-Project2/evidence/input-comparison-one-photo.png)

**Run 2.** The review now shows both photo filenames and eight pieces. The transcript still requests a desk near the window. The floor plan labels all eight items.

![Two-photo review with eight pieces and the unchanged desk-by-window transcript](https://raw.githubusercontent.com/wiki/LinnKhantCho2002/CS651-Project2/evidence/input-comparison-two-photos.png)

![Floor plan labeling all eight pieces, including the bookshelf, desk, desk chair and armchair](https://raw.githubusercontent.com/wiki/LinnKhantCho2002/CS651-Project2/evidence/input-comparison-eight-items.png)

**Run 3.** The two photo filenames remain visible alongside the new transcript: “Move the reading chair next to the bookcase. Keep the desk where it is.” Roomwise flagged uncertainty about the room boundaries. These three runs illustrate how the editor responded to these inputs. The floor plans use estimated geometry.

![Same two photo filenames with the new reading-chair transcript](https://raw.githubusercontent.com/wiki/LinnKhantCho2002/CS651-Project2/evidence/input-comparison-new-memo.png)

## Recording a memo in the current editor

In a separate November 30 local browser check, Chrome supplied synthetic microphone input to the application’s native recorder. At three seconds, the editor showed the running timer and **Stop recording**. Stopping produced a clip that played in the browser. This check used no model calls. The production result above used the uploaded memo.

![Current room editor recording a three-second voice memo with stop and cancel controls](https://raw.githubusercontent.com/wiki/LinnKhantCho2002/CS651-Project2/evidence/recording-in-progress.png)

## Application features

| Feature | Where it appears in Roomwise |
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

[Full verification notes](https://github.com/LinnKhantCho2002/CS651-Project2/blob/main/docs/sprint-2.md)
