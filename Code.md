# Code

**Repository:** https://github.com/LinnKhantCho2002/CS651-Project2 (public)

The repository contains the application source, HTML, CSS, bundled room illustrations and example images, other shipped media, tests, build scripts, Dockerfile, Firestore rules and documentation. User-uploaded photos and voice recordings are runtime inputs. [Public pages and image assets](https://github.com/LinnKhantCho2002/CS651-Project2/tree/main/frontend/public) Credentials, OAuth tokens and user media are deliberately kept out of Git.

| Folder | What's in it |
| --- | --- |
| [`frontend/src/`](https://github.com/LinnKhantCho2002/CS651-Project2/tree/main/frontend/src) | React SPA: the reused Project 1 editor (`workspace.jsx`), sign-in (`auth.jsx`, `login.jsx`), photo import, voice recorder, review panel, 3D room preview, suggestions, saved layouts and plan history, analytics dashboard |
| [`backend/src/`](https://github.com/LinnKhantCho2002/CS651-Project2/tree/main/backend/src) | Express app and routes, Firebase token check, and services for Google sign-in, Google Photos, Gemini, ADK planning, Firestore, analytics and logging |
| [`shared/`](https://github.com/LinnKhantCho2002/CS651-Project2/tree/main/shared) | Layout geometry and validation used by both browser and server |
| [`agents/`](https://github.com/LinnKhantCho2002/CS651-Project2/tree/main/agents) | ADK requirements-agent material and fixtures |
| [`backend/test/`](https://github.com/LinnKhantCho2002/CS651-Project2/tree/main/backend/test) | Automated tests |
| [`docs/`](https://github.com/LinnKhantCho2002/CS651-Project2/tree/main/docs) | Architecture, API, deployment, setup and evidence |
| [`Dockerfile`](https://github.com/LinnKhantCho2002/CS651-Project2/blob/main/Dockerfile) | Builds one image with the React build, Express, Node.js and FFmpeg for Cloud Run |

Every application source file has its own GitHub issue: see the [component-to-issue map](https://github.com/LinnKhantCho2002/CS651-Project2/blob/main/docs/component-issues.md).

**Origin:** the frontend started from our Project 1 repository, [CS651-Project1-Part3](https://github.com/LinnKhantCho2002/CS651-Project1-Part3) (commit `62cbaa9`), which builds on Sean's Launchpad starter. [Source provenance](https://github.com/LinnKhantCho2002/CS651-Project2/blob/main/docs/project1-source.md)

**Run it:** see [Run locally](https://github.com/LinnKhantCho2002/CS651-Project2/blob/main/README.md#run-locally). **Deploy it:** see [Deployment](https://github.com/LinnKhantCho2002/CS651-Project2/blob/main/docs/deployment.md).
