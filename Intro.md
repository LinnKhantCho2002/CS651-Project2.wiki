# Intro

**Roomwise** is a photo and voice guided room planner, built by Sean, Priyansh, Shubham and Linn for CS651 Project 2.

People usually want to rearrange the furniture they already have, not buy new things. Roomwise lets a user pick photos of their room from Google Photos, describe what they want in a short voice recording, and get an editable floor plan and 3D view with suggested moves and the reasons behind them.

**How it works, in one line:** sign in with Google → pick room photos from Google Photos → record a voice brief → Gemini reads both → review and confirm measurements → build an editable layout → ask the ADK agents for a suggestion → save the room and plan versions to Firestore.

**Technology:** ERN (Express, React, Node.js) · Google Cloud Run · Firebase Authentication · Google Photos Picker API · Gemini on Vertex AI · Google ADK · Cloud Firestore · Google Analytics 4 · Cloud Logging

**Try it:**
- [Live application](https://roomwise-348532082235.us-west1.run.app)
- [Example room, no sign-in needed](https://roomwise-348532082235.us-west1.run.app/app.html?example=1#editor)
- [Source code](https://github.com/LinnKhantCho2002/CS651-Project2)

Roomwise grows out of our Project 1 static site, which reused Sean's Launchpad starter and is hosted on AWS S3. Project 2 keeps the original React room editor and adds sign-in, photo and voice input, AI analysis, agent suggestions and persistent storage.

Google sign-in and Google Photos are in OAuth **Testing** mode, so only accounts added as test users can sign in. The example room works for anyone.
