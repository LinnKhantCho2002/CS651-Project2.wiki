# Roomwise: CS651 Project 2

Roomwise turns photos of a room into an editable room plan. A single photo from Google Photos or the user's device is enough to start; a spoken brief or a typed goal adds what the user wants to change. Gemini reads the photos and the recording, the user reviews the results, and a Google ADK workflow suggests and explains a new furniture arrangement. Rooms and saved plan versions are stored per account in Firestore.

**Team** (student name ~ GitHub username):

- Sean Farmer ~ [sean10203040](https://github.com/sean10203040)
- Priyansh Patel ~ [priyanshpatel-ux](https://github.com/priyanshpatel-ux)
- Shubham Malviya ~ [Decoy-Devil](https://github.com/Decoy-Devil)
- Linn Khant Cho ~ [LinnKhantCho2002](https://github.com/LinnKhantCho2002)

**Course:** CS651 Web Systems, California State University, East Bay

| | |
| --- | --- |
| Live application (Cloud Run) | https://roomwise-348532082235.us-west1.run.app |
| Sign in | https://roomwise-348532082235.us-west1.run.app/login.html |
| Example room (no sign-in) | https://roomwise-348532082235.us-west1.run.app/app.html?example=1#editor |
| Project 1 entry site (AWS S3) | https://cs651-roomwise-lcho-fd7932e.s3.us-east-1.amazonaws.com/index.html |
| Source code | https://github.com/LinnKhantCho2002/CS651-Project2 |
| Issue board | https://github.com/users/LinnKhantCho2002/projects/1 |
| Deliverables tracker | [#46](https://github.com/LinnKhantCho2002/CS651-Project2/issues/46) |

[[Release verification|Release-verification]] covers the deployed build, component tests, issue closeout and outstanding submission evidence.

The [[Description]] page shows the system and its ADK agents. [[Demonstration of Application working]] follows a saved room from photo and voice input to the applied layout. [[Google Database]] shows the corresponding types of data operations in the Firestore console.

## Required pages

| Page | Rubric points |
| --- | ---: |
| [[proposal]] | Proposal (20) |
| [[Intro]] | 5 |
| [[Description]] | 5 |
| [[Demonstration of Application working]] | 10 |
| [[Google Database]] | 15 |
| [[Code Styling and Comments]] | 20 |
| [[Code]] | 5 |
| [[YouTube Video]] | 25 |
| [Analytics+Logging](https://github.com/LinnKhantCho2002/CS651-Project2/wiki/Analytics-Logging) | Canvas rows total 45: implementation 15, visualization 5, interpretation 5, limitations 5, logging 15 |

Course requirements: [Project 2](https://borg.csueastbay.edu/~grewe/CS651/Project2New.html) · [Analytics](https://borg.csueastbay.edu/~grewe/CS651/Projects/Project1_Analytics.html)
