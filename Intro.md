# Intro

**Roomwise** is a photo and voice guided room planner, built for CS651 Project 2 by Sean Farmer ~ sean10203040, Priyansh Patel ~ priyanshpatel-ux, Shubham Malviya ~ Decoy-Devil, Linn Khant Cho ~ LinnKhantCho2002.

Roomwise helps people plan with the furniture they already own. They can pick photos of their room from Google Photos or upload them from their device, optionally say or type what they want to change, and get an editable floor plan and 3D view with suggested moves and the reasons behind them. A single photo is enough to start.

**How it works, in one line:** sign in with Google → choose room photos (Google Photos or device) → optionally record a voice brief or type a goal → Gemini reads them → get an estimated draft layout → review and confirm measurements → ask the ADK agents for a suggestion → save the room and plan versions to Firestore.

**Technology:** ERN (Express, React, Node.js) · Google Cloud Run · Firebase Authentication · Google Photos Picker API · Gemini on Vertex AI · Google ADK · Cloud Firestore · Google Analytics 4 · Cloud Logging

**Try it:**
- [Live application](https://roomwise-348532082235.us-west1.run.app)
- [Example room, no sign-in needed](https://roomwise-348532082235.us-west1.run.app/app.html?example=1#editor)
- [Source code](https://github.com/LinnKhantCho2002/CS651-Project2)

## From Project 1 to Project 2

| Stage | What ran there |
| --- | --- |
| Project 1, Part 1 | The React website and room editor grew out of Sean Farmer’s Launchpad starter. [Website source](https://github.com/sean10203040/CS651-Website-Project) |
| Project 1, Part 2 | An Apache container served the compiled website on an EC2 instance. The deployment repository records the demonstration and identifies the instance as stopped. [EC2 and Docker deployment](https://github.com/LinnKhantCho2002/CS651-Project1-Part2) |
| Project 1, Part 3 | S3 serves the compiled static files. **About**, **Contact** and **Explore an example** stay on the S3 site. **Plan my room** opens the Cloud Run sign-in page. [S3 front page](https://cs651-roomwise-lcho-fd7932e.s3.us-east-1.amazonaws.com/index.html) |
| Project 2 | Cloud Run serves the React workspace and Express API from one Docker image. Google sign-in takes place on this site. Express verifies the Firebase ID token and uses its user ID to access saved rooms. [[Description]] shows the media and planning services. |

Google sign-in and Google Photos are in OAuth **Testing** mode, so only accounts added as test users can sign in. The example room works for anyone.
