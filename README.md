# Usability Testing & Analysis — Student Task Planner

A lightweight usability research toolkit for the Student Task Planner prototype.

## Live product under test
https://rahshmikasreesp.github.io/student-task-planner-prototype/

## Run the toolkit
1. Extract this folder.
2. Open `index.html` in Chrome, Edge, or Firefox.
3. Ask each participant to perform the five tasks listed on the page while you observe.
4. After each session, enter a unique participant code (P01, P02, P03...), date, task completion, rating, observations, and suggestions.
5. Export the collected sessions as CSV for analysis.

## Important data note
The toolkit starts empty. It does not contain fabricated participant feedback or results. You must conduct real sessions and enter actual observations. Sessions are stored in the current browser's local storage; they are not automatically uploaded or shared. Use the same browser/device for all sessions, or export each device's CSV and combine them.

## Research plan
- Method: moderated, task-based usability testing with think-aloud observation.
- Sample: 3–5 representative student users (convenience sample).
- Duration: about 10–15 minutes per participant.
- Product: Student Task Planner web prototype.
- Tasks: create, edit, complete, search a task, and start the focus timer.
- Metrics: task completion rate, time on task (record separately), error/help count, and post-test ease rating (1–5).
- Privacy: use participant codes, not names; participation is voluntary; do not collect sensitive personal information.

## Metric formulas
- Task completion rate = (number of tasks completed without help ÷ total task attempts) × 100.
- Average ease rating = sum of participant ease ratings ÷ number of participants.
- Error count = total observed errors across all sessions.
- Mean time on task = total time for a task ÷ number of participants who attempted it.

## Suggested report structure
1. Objective and research questions
2. Participants and method
3. Tasks and success criteria
4. Results table (actual data only)
5. Key observations and usability issues
6. Recommendations ranked by severity and impact
7. Limitations and next iteration

## Files
- `index.html`, `style.css`, `app.js`: data collection dashboard.
- `test-plan.md`: ready-to-use moderator plan and scenarios.
- `report-template.md`: report template; fill it with actual session data.
