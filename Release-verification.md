# Release verification

Checked November 30, 2026. Start on the [Project 1 front page](https://cs651-roomwise-lcho-fd7932e.s3.us-east-1.amazonaws.com/index.html). **Plan my room** opens Project 2 sign-in on Cloud Run. The **Roomwise** wordmark and **Home** return to S3. The editor, saved rooms and example run on Cloud Run. [Project 1 merge](https://github.com/LinnKhantCho2002/CS651-Project1-Part3/pull/2) · [Project 2 merge](https://github.com/LinnKhantCho2002/CS651-Project2/pull/106)

| Component | Verification and scope |
| --- | --- |
| Source coverage | All 68 application files in the [component map](https://github.com/LinnKhantCho2002/CS651-Project2/blob/0d96c1c19cd0dcedbd2655d81dd24db305be773b/docs/component-issues.md) exist on the merged release. Each maps to a distinct closed issue. The inventory covers frontend, backend, shared logic, public HTML/CSS, the frontend build, Firestore rules and Dockerfile. |
| Build, server and layout | The frontend built successfully. All 56 backend and 34 layout tests passed. These exercise identity and project ownership, media validation, analytics, planning requirements, geometry, suggestion validation and plan versions. |
| Browser workflows | Isolated Chrome 158 and WebKit 26.5 runs passed with zero page errors and no skipped checks. Both recorded and played synthetic microphone audio. The suites exercised Picker recovery, room review, edits, save/reopen/delete, version history, print behavior, failure recovery and mobile layout. |
| Public deployment | Cloud Run assigned 100% of default traffic to revision `roomwise-photo-97685d6df803`. Chrome checked navigation on seven deployed pages, including mobile Home. The public example opened in 2D, allowed moving and rotating furniture, and switched to 3D. Health returned 200 and signed-out project access returned 401. |
| Real model and database | In the earlier November 30 browser check, the updated app used real Vertex AI and Firestore with an isolated identity. One photo-only call identified eight pieces. Three had model-estimated positions and the editor placed the other five provisionally. A saved edit survived reopening. A November 29 provider test also covered voice. No model calls were needed for this closeout. [Photo run evidence](https://github.com/LinnKhantCho2002/CS651-Project2/blob/main/docs/evidence/sprint-2/local-verification/2026-11-30-photo-first.md) · [[Demonstration of Application working]] |
| Analytics and logging | The published analytics reports, daily CSV and provider log attachment opened without sign-in. The November 27 GA4 Events report showed 11 `gemini_api_call` events. A fresh Data API read was denied on November 30, so the historical count is dated to the earlier report. The published telemetry includes Google sign-in and Photos OAuth, Gemini photo/audio and layout calls. [[Analytics-Logging]] |
| Course artifacts | The public wiki, proposal draft PDF, presentation PDF, both analytics PDFs and five historical board screenshots opened without sign-in. The live GitHub Project requires access. The images in [[Description]] are the public record of board progress. |

## Evidence still outstanding at closeout

| Item | What is still needed |
| --- | --- |
| Presentation and demonstration | The [[YouTube Video]] page links the slides. A playable unlisted video and the two presenters’ separate fresh-photo, changed-voice and save/reopen demonstrations still need a published reference. |
| Access | Earlier enrolled accounts exercised Google sign-in and Photos. Direct confirmation of the professor’s production sign-in and Photos selection remains outstanding. |
| Analytics participants | GA4 reports usage across browsers and accounts. A dated recruitment or observation record is needed to verify how many distinct outside testers participated. |
| Meeting and submission records | Dated meeting minutes with attendees, decisions and owners, the original Canvas proposal confirmation and the final submission receipt remain unverified. |

The [deliverables tracker](https://github.com/LinnKhantCho2002/CS651-Project2/issues/46) preserves unchecked coursework items. On the [issue board](https://github.com/users/LinnKhantCho2002/projects/1), **Closed with evidence outstanding** identifies trackers retired while an acceptance or submission item above was unverified.

GitHub reported 86 closed repository issues and zero open issues or pull requests. The closed Project contains 85 cards. Of those, 79 are Done and six carry outstanding evidence, covering [client analytics](https://github.com/LinnKhantCho2002/CS651-Project2/issues/20), [course wiki and access](https://github.com/LinnKhantCho2002/CS651-Project2/issues/23), [integrated demonstration](https://github.com/LinnKhantCho2002/CS651-Project2/issues/24), [meeting minutes](https://github.com/LinnKhantCho2002/CS651-Project2/issues/44), [instructor sign-in](https://github.com/LinnKhantCho2002/CS651-Project2/issues/45) and the [deliverables tracker](https://github.com/LinnKhantCho2002/CS651-Project2/issues/46). Earlier RW-01 issue #1 is closed outside the board.
