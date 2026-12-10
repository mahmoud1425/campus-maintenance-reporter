# Real-User Feedback (Sprint 3)

Five real-user sessions (not team members) test the live site: https://mahmoud1425.pythonanywhere.com
Each tester: (1) log in as a Reporter and report a problem with a photo, (2) follow the ticket as it is assigned and fixed, (3) rate the experience 1–5 and comment honestly.

## User 1 — Tester: Mohamed Osama's user
- Name: Ahmed Mohamed
- Date: 10/12/2026
- Tasks completed (yes/no): yes — registered a Reporter account, logged in, reported a maintenance issue with a photo (ticket #4 "fan is fired"), viewed my reports
- Rating (1–5): 5
- What was easy: Everything was easy
- What was confusing: Nothing
- Bugs or issues found: None reported

## User 2 — Tester: Hisham Magdy's user
- Name: Mohamed Omar and Ahmed Samih (two sessions recorded under this tester)
- Date: 09/12/2026 (both sessions)
- Tasks completed (yes/no): yes — Mohamed Omar: used the live site as Reporter, created a ticket with an image; Ahmed Samih: registered as Reporter via /register, created a ticket with an image
- Rating (1–5): 5 (both sessions)
- What was easy: Mohamed Omar: "soo easy"
- What was confusing: Not recorded for either session
- Bugs or issues found: None recorded for either session
- Comment: Mohamed Omar: "soo easy"; Ahmed Samih: "beautiful"

## User 3 — Tester: Mahmoud Ashour's user
- Name: Mazen
- Date: 10/12/2026
- Tasks completed (yes/no): yes — registered a Reporter account, logged in, created a ticket, no photo
- Rating (1–5): 4
- What was easy: Login
- What was confusing: The ticket
- Bugs or issues found: None reported
- Comment: "كل حاجة كويسة بس مش مية في المية"

## User 4 — Tester: Mahmoud Ashour's user (second session)
- Name: University student (fellow student, outside the team)
- Date: 10/12/2026
- Tasks completed (yes/no): yes — looked through the live site (reporter view) on Mahmoud Ashour's device
- Rating (1–5): 5
- What was easy: Not recorded
- What was confusing: Not recorded
- Bugs or issues found: None reported
- Comment: "كل حاجة والتجربة كويسة وجميلة"

## Changes made based on feedback
- Four testers rated the app 5/5. One tester, Mazen, rated it 4/5 and found the ticket/report step confusing ("everything is good but not 100%"). Changes made from this testing round: (1) Self-registration was added (PR #18, CMR-38) so real users could create their own Reporter accounts for the tests. (2) The "Create a reporter account" link on the login page rendered invisibly; its styling was fixed (PR #24, PR #27) and deployed, so new users can now find registration. (3) A short guidance line was added to the New Ticket page explaining the report steps, in response to Mazen's feedback that the ticket step was confusing.
