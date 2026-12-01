# Release verification

Checked November 30, 2026. Start on the [Project 1 front page](https://cs651-roomwise-lcho-fd7932e.s3.us-east-1.amazonaws.com/index.html). **Plan my room** opens Project 2 sign-in on Cloud Run. The **Roomwise** wordmark and **Home** return to S3. The editor, saved rooms and example run on Cloud Run. [Project 1 merge](https://github.com/LinnKhantCho2002/CS651-Project1-Part3/pull/2) · [Project 2 merge](https://github.com/LinnKhantCho2002/CS651-Project2/pull/106)

| Component | Verification and scope |
| --- | --- |
| Source coverage | All 68 application files in the [component map](https://github.com/LinnKhantCho2002/CS651-Project2/blob/0d96c1c19cd0dcedbd2655d81dd24db305be773b/docs/component-issues.md) exist on the merged release. Each maps to a distinct closed issue. The inventory covers frontend, backend, shared logic, public HTML/CSS, the frontend build, Firestore rules and Dockerfile. |
| Build, server and layout | The frontend built successfully. All 56 backend and 34 layout tests passed. These exercise identity and project ownership, media validation, analytics, planning requirements, geometry, suggestion validation and plan versions. |
| Browser workflows | Isolated Chrome 158 and WebKit 26.5 runs passed with zero page errors and no skipped checks. Both recorded and played synthetic microphone audio. The suites exercised Picker recovery, room review, edits, save/reopen/delete, version history, print behavior, failure recovery and mobile layout. |
| Public deployment | Cloud Run assigned 100% of default traffic to revision `roomwise-photo-97685d6df803`. Chrome checked navigation on seven deployed pages, including mobile Home. The public example opened in 2D, allowed moving and rotating furniture, and switched to 3D. Health returned 200 and signed-out project access returned 401. |
| Real model and database | In the earlier November 30 browser check, the updated app used real Vertex AI and Firestore with an isolated identity. One photo-only call identified eight pieces. Three had model-estimated positions and the editor placed the other five provisionally. A saved edit survived reopening. A November 29 provider test also covered voice. [Photo run evidence](https://github.com/LinnKhantCho2002/CS651-Project2/blob/main/docs/evidence/sprint-2/local-verification/2026-11-30-photo-first.md) · [[Demonstration of Application working]] |
| Analytics and logging | The published analytics reports, daily CSV and provider log attachment opened without sign-in. The November 27 GA4 Events report showed 11 `gemini_api_call` events. A fresh Data API read was denied on November 30, so the historical count is dated to the earlier report. The published telemetry includes Google sign-in and Photos OAuth, Gemini photo/audio and layout calls. [[Analytics-Logging]] |
| Course artifacts | The public wiki, proposal draft PDF, presentation PDF, both analytics PDFs and five historical board screenshots opened without sign-in. The live GitHub Project requires access. The images in [[Description]] are the public record of board progress. |

### Account display update

Later on November 30, revision `roomwise-account-4d5e651451c0` received 100% of default traffic. Before the update, a returning user could see **Login** in the header and **Signed in** on the same page. Reloading the deployed page in the same signed-in Safari session showed the account name in the header and **Open your workspace** in the card. The header uses the account email when a display name is unavailable. [Navigation fix](https://github.com/LinnKhantCho2002/CS651-Project2/pull/107)

## Scope of the November 30 checks

The [[Demonstration of Application working]] shows Linn’s photo-and-voice run through saving, Shubham’s typed bedroom goal and its 2D and 3D layouts, Priyansh’s two living-room photos, 2D and 3D results and saved-project library, and earlier Google Photos imports from two accounts. In a separate three-run Cloud Run comparison, adding a desk-area crop increased the inventory from four pieces to eight with the same memo. Replacing only the memo changed the transcript from a desk-by-window request to a reading-chair request. The sign-in and Google Photos checks covered enrolled test accounts. Anyone can explore the [example room](https://roomwise-348532082235.us-west1.run.app/app.html?example=1#editor).

The [[analytics reports|Analytics-Logging]] describe measured activity across browsers and accounts. The number of distinct outside testers could not be verified from those events.

## Issue board

GitHub reported 86 closed repository issues and zero open issues or pull requests. The closed Project contains 85 cards. Of those, 79 are Done and six carry outstanding evidence, covering [client analytics](https://github.com/LinnKhantCho2002/CS651-Project2/issues/20), [course wiki and access](https://github.com/LinnKhantCho2002/CS651-Project2/issues/23), [integrated demonstration](https://github.com/LinnKhantCho2002/CS651-Project2/issues/24), [meeting minutes](https://github.com/LinnKhantCho2002/CS651-Project2/issues/44), [instructor sign-in](https://github.com/LinnKhantCho2002/CS651-Project2/issues/45) and the [deliverables tracker](https://github.com/LinnKhantCho2002/CS651-Project2/issues/46). Earlier RW-01 issue #1 is closed outside the board.
