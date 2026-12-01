# Analytics+Logging

There are two versions of our Analytics & Logging report, kept separate and dated. **Version 1** was read on November 27 and plots daily values for November 18 to 26. **Version 2** is Sean's GA4 dashboard report, read on November 29, with 30-day and 7-day totals. The implementation described is the same in both.

- [Version 1: November 27 reading, daily values](#version-1-report-read-november-27-2026-daily-values-november-18-to-26)
- [Version 2: November 29 reading, 30-day and 7-day totals](#version-2-report-read-november-29-2026-30-day-and-7-day-totals)

## Version 1: report read November 27, 2026 (daily values, November 18 to 26)

### Google Analytics

Roomwise switched to standalone GA4 property `565181923`, web stream `16371078052`, measurement ID `G-CBN54L7TCT` on November 18, 2026. The property reports in Pacific time. Roomwise initializes Google's `gtag.js` in the browser and sends server events from Express using GA4 Measurement Protocol and Node's `fetch`. The Measurement Protocol secret comes from Secret Manager as `GA4_API_SECRET`. The Cloud Run service account has property-level Viewer access for the Data API.

The live **Analytics** dashboard is restricted to authorized team accounts. Firebase verifies the signed-in identity before Roomwise grants access. Express requests read-only GA4 reports through the runtime service account. The charts and reports below are public.

The dashboard shows Roomwise activity recorded by Cloud Run separately from Google Analytics reports. Firestore stores date buckets with counts of successful actions and no user or project identifiers. Counts begin at deployment, group by UTC day, and include any verification actions performed on the live app. GA4 historical totals follow the property time zone and realtime event counts cover the last 30 minutes. A GA4 reporting error does not remove the Roomwise counts or appear as zero Google Analytics traffic.

![Roomwise dashboard showing application counters, GA4 totals and realtime events on November 18](https://raw.githubusercontent.com/wiki/LinnKhantCho2002/CS651-Project2/evidence/analytics-dashboard-nov18.png)

In this November 18 dashboard capture, Roomwise had recorded two project saves. The GA4 realtime panel showed 17 page views in the preceding 30 minutes. The 61 active users reported later come from the October 31–November 29 reporting window in Version 2.

Client instrumentation covers sanitized page visits, signed-in workspace usage, selected-photo imports, completed recordings, analysis starts/failures, reviewed layouts, and save starts. Server instrumentation records workflow milestones and emits `gemini_api_call` for each attempted photo, audio, or ADK model call, with its operation and outcome. Server GA4 delivery uses valid browser client and session IDs. A browser blocking analytics therefore also prevents that session's correlated server events. Roomwise still records structured Cloud Logging entries for those provider calls.

[Download the four-page Analytics&Logging report](https://github.com/user-attachments/files/35638684/Analytics.Logging.pdf) · [Daily figures transcribed from GA4](https://github.com/user-attachments/files/35638685/ga4-daily-2026-11-18_to_26.csv)

The report plots daily active users, completed analyses, and project saves over November 18–26, 2026, Pacific time. These were the complete dates in the November 27 GA4 reading. On November 24 the property recorded 56 active users, one completed analysis, and one save. A second save occurred November 18. GA4 does not identify who received an invitation. The team’s recruited-user count remains unverified. The PDF provides the interpretation and limitations for each metric and the frontend and backend log examples below. [Course analytics rubric](https://borg.csueastbay.edu/~grewe/CS651/Projects/Project1_Analytics.html)

![Daily GA4 active users, completed analyses and project saves, November 18–26, Pacific dates](https://raw.githubusercontent.com/wiki/LinnKhantCho2002/CS651-Project2/evidence/ga4-daily.png)

#### 1.1 Daily active users

**1.1.a Graph.** Page 1 of the PDF plots distinct GA4 active users per Pacific date.
**1.1.b Trend.** GA4 recorded 4 active users on November 18, 3 on November 19 and 56 on November 24. The remaining days in the window recorded zero.
**1.1.c Limitations.** Users can recur across dates or devices. The spike establishes a day of activity, while identifying invited participants requires a separate recruitment record.

#### 1.2 Completed analyses

**1.2.a Graph.** Page 2 plots daily `analysis_completed` event counts.
**1.2.b Trend.** November 24 had the only recorded completion. One observed completion establishes successful processing during that day's traffic spike.
**1.2.c Limitations.** Failed attempts and sessions without GA4 identifiers can be absent. With one completion, the data cannot establish where other visitors stopped.

#### 1.3 Project saves

**1.3.a Graph.** Page 2 plots daily `project_saved` event counts.
**1.3.b Trend.** One save occurred on November 18 and one on November 24. An existing room can be updated independently of a new analysis.
**1.3.c Limitations.** First saves, edits, and repeat saves share the event, so its count cannot establish distinct people or an analysis-to-save conversion rate.

### Google Logging

Roomwise sends structured application logs to Google Cloud Logging. React reports browser failures to Express, and Express records request results and external API calls. The server writes one JSON object per line to stdout. Cloud Run collects those lines and makes the fields searchable under `jsonPayload` in Logs Explorer. This uses Cloud Run's built-in logging integration. [Cloud Run logging documentation](https://docs.cloud.google.com/run/docs/logging#writing_container_logs)

#### 2.1 Frontend implementation

After sign-in, React installs error handlers for browser runtime errors and unhandled promise rejections. Failed workspace operations also call `reportFailure` with a workflow stage such as `projects` or `analysis`. The reporter skips cancelled requests, avoids sending the same error object twice, and limits reports to five per installation. The authenticated API call sends only the failure category and stage, keeping error messages, stack traces, and room content out of the report. [Browser error handling](https://github.com/LinnKhantCho2002/CS651-Project2/blob/cf474464537c943b7e964f64380691e73adfc309/frontend/src/telemetry.js#L33-L45) · [React authentication and API client](https://github.com/LinnKhantCho2002/CS651-Project2/blob/cf474464537c943b7e964f64380691e73adfc309/frontend/src/auth.jsx#L39-L77)

```js
// frontend/src/auth.jsx, inside the signed-in React effect
return installErrorReporting((kind, stage) =>
  apiRequest('/api/client-errors', {
    method: 'POST',
    headers: {'Content-Type': 'application/json'},
    body: JSON.stringify({kind, stage}),
  })
);
```

Express validates the category and stage, rate-limits the authenticated endpoint, and writes a `frontend_error` with a request ID before returning HTTP 204. The browser report and the log for the POST share that request ID. [Express error-report endpoint](https://github.com/LinnKhantCho2002/CS651-Project2/blob/cf474464537c943b7e964f64380691e73adfc309/backend/src/app.js#L100-L110)

**Production result, November 5, 2026.** These entries came from Cloud Run revision `roomwise-00006-pas`. Times are UTC. [Frontend Cloud Logging export](https://github.com/LinnKhantCho2002/CS651-Project2/blob/cf474464537c943b7e964f64380691e73adfc309/docs/evidence/sprint-2/client-error-logging.json)

| Time (UTC) | Log event | Result |
| --- | --- | --- |
| 18:52:41.875 | `api_request` | `GET /projects/:id` returned 404 in 179 ms. |
| 18:52:42.099 | `frontend_error` | React reported `kind=operation`, `stage=projects`. |
| 18:52:42.100 | `api_request` | `POST /api/client-errors` returned 204 in 117 ms. |
| 18:52:54.913 | `api_request` | `GET /projects` returned 200 in 131 ms. |

The 404 came from attempting to open a stale saved project. The `frontend_error` entry shows that React captured the failure, and the 204 shows that Express accepted the report. The subsequent 200 confirms that the project list could still be loaded.

#### 2.2 Backend implementation

Express assigns a request ID and logs the HTTP method, route template, status, and duration when the response finishes. The external-call records show a different part of the request. They identify the provider and operation and record the outcome and elapsed time. Google Sign-In and Google Photos use the timing wrapper below for OAuth token exchanges. Photos Picker and image retrieval also record HTTP status. Photo and audio analysis and the ADK planning stages go through the Gemini service, which records the outcome and duration of each attempted model call. These entries exclude credentials, media, prompts, and transcripts. [Request and provider logging](https://github.com/LinnKhantCho2002/CS651-Project2/blob/cf474464537c943b7e964f64380691e73adfc309/backend/src/services/telemetry.js) · [Google Sign-In](https://github.com/LinnKhantCho2002/CS651-Project2/blob/cf474464537c943b7e964f64380691e73adfc309/backend/src/services/google-signin.js#L38-L43) · [Google Photos](https://github.com/LinnKhantCho2002/CS651-Project2/blob/cf474464537c943b7e964f64380691e73adfc309/backend/src/services/photos.js#L68-L85) · [Gemini](https://github.com/LinnKhantCho2002/CS651-Project2/blob/cf474464537c943b7e964f64380691e73adfc309/backend/src/services/gemini.js#L34-L46) · [ADK model adapter](https://github.com/LinnKhantCho2002/CS651-Project2/blob/cf474464537c943b7e964f64380691e73adfc309/backend/src/services/planner.js#L23-L36)

```js
// backend/src/services/telemetry.js, reformatted for the report
export async function logExternalCall(provider, operation, requestId, call) {
  const started = Date.now();
  let outcome = 'failed';
  try {
    const result = await call();
    outcome = 'completed';
    return result;
  } finally {
    logEvent('external_api', {
      provider, operation, requestId, outcome,
      durationMs: Date.now() - started,
    });
  }
}
```

The `finally` block writes the entry whether the provider call succeeds or throws. That lets us filter for failures and compare their elapsed times with successful calls. The request ID, when present, links a provider operation to the application request.

**Production results, November 24, 2026.** These samples came from two deployed Roomwise revisions. Times are UTC. [Backend Cloud Logging export](https://github.com/user-attachments/files/35638686/backend-provider-logging.json) · [Logs Explorer](https://console.cloud.google.com/logs/query?project=roomwise-cs651-lcho)

| Time (UTC) | Provider and operation | Outcome | Duration |
| --- | --- | --- | ---: |
| 19:01:29 | Gemini `room_layout` (ADK) | Failed | 41,657 ms |
| 19:01:57 | Gemini `room_layout` (ADK) | Completed | 2,689 ms |
| 20:26:21 | Google Sign-In `oauth_token_exchange` | Completed | 196 ms |
| 20:28:33 | Google Photos `oauth_token_exchange` | Completed | 163 ms |
| 20:28:38 | Google Photos `create_session` | HTTP 200 | 369 ms |
| 20:29:27 | Google Photos `image` | HTTP 200 | 484 ms |
| 20:30:33 | Gemini `photo_analysis` | Completed | 13,664 ms |
| 20:30:36 | Gemini `audio_analysis` | Completed | 2,720 ms |
| 20:31:51 | Gemini / ADK `room_requirements` | Completed | 2,802 ms |
| 20:31:57 | Gemini / ADK `room_layout` | Completed | 5,741 ms |
| 20:32:04 | Gemini / ADK `room_explanation` | Completed | 7,445 ms |

![Cloud Logs Explorer entries for requirements, layout and explanation with the duration of each call](https://raw.githubusercontent.com/wiki/LinnKhantCho2002/CS651-Project2/evidence/adk-execution.png)

The final three rows share a request on revision `roomwise-00034-wuy`. In this example, the explanation took the longest of the three stages. [Sanitized Cloud Logging export](https://raw.githubusercontent.com/wiki/LinnKhantCho2002/CS651-Project2/evidence/adk-execution.json) · [[Demonstration of Application working]]

The OAuth, Picker, and image entries show that authentication and photo retrieval completed in the sampled flow. Photo analysis took about 13.7 seconds in that flow, compared with 2.7 seconds for audio analysis. The failed layout call spent about 41.7 seconds before reporting failure. A separate layout call completed in about 2.7 seconds. These entries identify the slow operation and its outcome. Establishing the cause or a typical latency would require additional evidence.

The November 27 GA4 Events report showed 11 `gemini_api_call` events. This confirms receipt in GA4 separately from HTTP delivery in Cloud Logging.

## Version 2: report read November 29, 2026 (30-day and 7-day totals)

**[Download the Version 2 report (PDF, 10 pages)](https://github.com/user-attachments/files/35638683/Analytics.Logging-10-page-2026-11-29.pdf)**

This version is Sean's GA4 dashboard report. It uses GA4 totals read from the Roomwise analytics dashboard on November 29, 2026. The 30-day window is October 31 to November 29 and the 7-day window is November 23 to 29 (Pacific). The 7-day window sits inside the 30-day window, so the two are not separate samples. Daily GA4 values were not shown on the dashboard, so this version has no daily trend line.

| GA4 metric | Last 30 days | Last 7 days |
| --- | ---: | ---: |
| Active users | 61 | 56 |
| Sessions | 70 | 61 |
| Page views | 244 | 219 |

![GA4 counts for the nested 30-day and 7-day reporting windows ending November 29](https://raw.githubusercontent.com/wiki/LinnKhantCho2002/CS651-Project2/evidence/ga4-overlapping-windows.png)

### Metric 1: Active users
**Graph:** page 3 of the PDF. **Trend:** GA4 measured 56 of the 61 active users (91.8%) in the final week. The reports do not identify what brought those users to Roomwise. **Limitations:** this is not retention; the same person can appear in both windows, and cookies, privacy settings and multiple devices affect the count. These counts do not show how many invited people used the app.

### Metric 2: Sessions
**Graph:** page 4. **Trend:** 61 of 70 sessions (87.1%) began in the last week; about 1.15 sessions per active user over 30 days. **Limitations:** overlapping, unequal windows cannot show week-over-week growth, and 70 sessions are not 70 people. Team testing is mixed with outside traffic.

### Metric 3: Page views
**Graph:** page 5. **Trend:** 219 of 244 views (89.8%) were in the last week; about 3.49 views per session. **Limitations:** reloads and repeat visits add views; actions inside the React editor are not page views; no per-page or daily breakdown was available.

### Supporting app activity (Firestore counters)
The dashboard recorded 56 successful actions in November (UTC): 1 analysis, 5 project saves, 35 project opens, 4 layout suggestions, 11 plan-version saves. November 24 and 25 hold 44 of them. These counters are separate from GA4.

### Logging in this version
The report shows two `frontend_error` entries from November 24 and the same backend provider samples as Version 1: photo analysis 13,664 ms and audio analysis 2,720 ms for one request, a `room_layout` call that failed after 41,657 ms and later ones that completed in about 3 seconds, and an `analytics_delivery` record marked `sent`.
