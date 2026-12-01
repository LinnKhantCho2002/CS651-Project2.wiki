# Roomwise proposal

**[Download the proposal (PDF, 11 pages)](https://github.com/user-attachments/files/35638681/Roomwise-Project2-Proposal.pdf)** · Dated October 11, 2026 · Team: Sean Farmer ~ sean10203040, Priyansh Patel ~ priyanshpatel-ux, Shubham Malviya ~ Decoy-Devil, Linn Khant Cho ~ LinnKhantCho2002

This October 11 draft documents the original design. It covers the app's purpose, Google sign-in and Google Photos access, Gemini photo and audio processing, the three-agent ADK design, the Firestore structure, reuse of the Project 1 frontend, three interface mockups, the system diagram and the flow of control.

## Purpose

Roomwise helps people rearrange the furniture they already own. The user selects photos of a room from Google Photos and records a short spoken description of what they want, for example: *"Keep my sofa and desk, make more room near the door, and give me a quieter work corner."* Gemini analyzes the photos and the recording, the user confirms measurements, and an ADK workflow proposes an editable arrangement with reasons and warnings. Roomwise works with still photos and short voice recordings only, not video.

## Proposed system architecture

![Original proposal diagram showing the React frontend, Express, Google Photos, Gemini, the three ADK agents and Firestore](https://raw.githubusercontent.com/wiki/LinnKhantCho2002/CS651-Project2/evidence/proposed-system.png)

Figure from page 8 of the linked proposal PDF. The [[Description]] page diagrams the deployed implementation, including the optional voice brief and device uploads.

## Interface mockups

The PDF contains one mockup per screen:

- **Screen A: Connect and describe.** Google Photos connect and select controls, photo thumbnails, microphone recording and playback.
- **Screen B: Review and confirm.** Detected furniture and the spoken brief beside the photos; the user corrects them and confirms room dimensions and door/window positions.
- **Screen C: Edit and save.** The Project 1 room editor with the suggested layout, reasons, validation warnings and project history.

## What was achieved

| Proposed | Delivered |
| --- | --- |
| ERN stack reusing the Project 1 React editor | Yes. Express and React served from one Cloud Run service |
| Google sign-in through Firebase; Express verifies ID tokens | Yes |
| Separate Google Photos OAuth consent and Photos Picker | Yes |
| Fresh microphone recording with playback | Yes. Since November 30 the voice brief is optional: a single photo is enough, and a goal can be typed instead |
| Photos from Google Photos | Yes, and photos can also be uploaded from the device |
| Gemini analysis of photos and audio (not a browser transcript) | Yes, two separate model calls on Vertex AI |
| ADK workflow: Requirements, Layout and Explanation agents with a geometry validation tool | Yes (issues [#41](https://github.com/LinnKhantCho2002/CS651-Project2/issues/41)–[#43](https://github.com/LinnKhantCho2002/CS651-Project2/issues/43)) |
| Firestore projects, analyses and plan history with full CRUD | Yes |
| GA4 (client and server) and Cloud Logging | Yes; see [Analytics+Logging](https://github.com/LinnKhantCho2002/CS651-Project2/wiki/Analytics-Logging) |
| Launch from the Project 1 AWS site | The Project 1 front page is hosted on Amazon S3. **Plan my room** opens the Project 2 sign-in on Cloud Run. [Original integration](https://github.com/LinnKhantCho2002/CS651-Project1-Part3/pull/1) · [Updated navigation](https://github.com/LinnKhantCho2002/CS651-Project1-Part3/pull/2) |
| Raw media in private Cloud Storage if retention were needed | Not needed. Photos and recordings are processed in memory and never stored |

For image understanding, the proposed design uses Gemini on Vertex AI. Its furniture observations, estimated positions and uncertainty feed the review screen and the planning agents. The course brief also lists the Google Vision API. Roomwise uses Gemini for this part of the workflow.
