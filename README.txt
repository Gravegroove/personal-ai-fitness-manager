Original version (v0.1)
- Created the website foundation, 26-page navigation, profile, dashboard and initial planning interfaces.
- Added local data storage and JSON backup import/export.

v0.2
- Added an editable weekly workout planner with expandable daily schedules.

v0.3
- Implemented workout session management, exercise library, training cycles, workout history and rest timer.

v0.3.1
- Refined the weekly planner, separated elapsed session timing from rest timing and improved workout controls.
- Added guidance for professionally reviewed exercise programs.

v0.4
- Added two-month cycle archives, weekly routine snapshots and session-to-cycle associations.
- Improved training data validation.

v0.4.1
- Refined elapsed session and rest countdown displays, pause/resume/reset controls and timer status feedback.

v0.5
- Added post-workout reviews, weekly reports, cycle reports and long-term historical observations.

v0.5.1
- Added exercise-specific history filtering and session-by-session timelines.
- Improved weekly and cycle report selection.

v0.6
- Implemented nutrition planning, recipe management, meal preparation, grocery lists and food journal notes.
- Added nutrition data validation; photo recognition remained unconnected.

v0.7
- Added manual ChatGPT request preparation, recommendation review and scientific reference management.

v0.7.1
- Integrated four user-supplied scientific references and citation requirements into prepared AI requests.
- Added duplicate DOI checks for the supplied reference collection.

v0.7.2
- Improved recommendation review controls and status updates.

v0.7.3
- Refined recommendation status persistence and recorded review timestamps.

v0.8
- Introduced a local Python backend for optional OpenAI API requests, with request approval and server-side credentials.

v0.8.1
- Corrected local server routing, changed the server port and added a health-check endpoint and diagnostic logging.

v0.8.2
- Adapted the website for static GitHub Pages hosting while retaining local browser storage and manual AI functionality.

v0.8.3
- Introduced a Cloudflare Worker backend for optional remote AI integration.

v0.8.4
- Added Cloudflare Access token verification and a protected AI request window with explicit approval.

v0.8.5
- Added authentication diagnostic codes to identify configuration, token and verification failures.

v0.8.6
- Improved verification-key retrieval diagnostics, including redirect, HTTP and response-format checks.

v0.8.7
- Added live AI configuration checks, rate limiting and OpenAI Responses API integration.

v0.8.8
- Added privacy-conscious API error logging with restricted diagnostic metadata.

v0.8.9
- Added configured-model verification, minimal connection tests and standard-parameter tests using nonpersonal diagnostic input.

v0.8.10
- Refined API diagnostics, structured error reporting and response parsing.
- Live generation testing identified an exhausted API credit balance; paid integration was subsequently paused.

v0.9.0
- Added manual ChatGPT and fictional simulation modes as alternatives to paid API integration.
- Preserved recommendation review and approval without automatic plan changes.

v0.9.1
- Integrated Europe PMC scientific literature search and Crossref bibliographic verification.
- Added manual research appraisal, reference selection and citation integration into prepared AI requests.

v0.9.2
- Consolidated scientific reference management and improved duplicate detection.
- Prevented overlapping new training cycles and added custom exercise editing and deletion.
- Added rest timer persistence, backup validation, startup recovery safeguards and preservation of unsaved appraisal edits.
- Removed unreachable legacy code.

v0.9.3
- Combined workout and meal planning into a single seven-column weekly planner with editable daily details.
- Consolidated initial setup and profile navigation.
- Removed recipe library, recipe details, grocery list, food journal and exercise details from normal navigation while retaining stored records.
- Added a separate elapsed timer reset control.

v0.9.4
- Added independent start/resume, pause and reset controls for elapsed session timing.
- Made reset stop the timer at zero and added persistent elapsed timer states.

v0.9.5
- Integrated individual set tracking with automatic session timing and a configurable 90-second rest countdown.
- Added set timestamps, automatic rest reset when starting another set and session duration recording.

v0.9.6
- Introduced the ChatGPT-inspired dark theme and Model 3 workout execution dashboard.
- Added current exercise and set display, planned set counts, automatic exercise transitions, exercise queue and overall progress bar.
- Retained persistent timers, existing records and the combined weekly planner.

v0.9.7
- Increased font weights and improved responsive browser layouts.
- Aligned workout, meal and editing rows across the seven-day planner.
- Reduced unnecessary panel height and added independent scrolling for the exercise queue.
- Retained existing timer logic and storage format.
