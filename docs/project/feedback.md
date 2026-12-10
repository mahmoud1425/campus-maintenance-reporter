# User feedback (fill with REAL users, at least 3)

Show the deployed app to 3 real people and write what they actually said. Do not invent entries.

- **Live site:** https://mahmoud1425.pythonanywhere.com (login with username only, no password)
- **Test script:** see `docs/project/user-testing-scenario.md` — every session follows the same tasks so the results can be compared.
- **Sessions (Sprint 3):** Session 1 run by Mohamed Osama, Session 2 run by Hisham Magdy, Session 3 run by Mahmoud Ashour.
- **How to record:** write the user's exact words, not a summary of what you think they meant. Note the date, what they tried, what confused them, and any backlog change the feedback caused.

| # | Date | Who (role, e.g. "3rd-year student") | Run by | What they tried | What they said (exact words) / problems | Rating (1–5) | Backlog change we made |
|---|---|---|---|---|---|---|---|
| 1 | 2026-12-10 | Ahmed Mohamed — real user outside the team | Mohamed Osama | Registered as Reporter, reported an issue with a photo (Ticket #4 "fan is fired"), viewed my reports | "Everything was easy" | 5 | None |
| 2 | 2026-12-09 | Mohamed Omar — Hisham's cousin, real user outside the team | Hisham Magdy | Live site as Reporter, created a ticket with an image | "soo easy" | 5 | See "Changes made based on the feedback" below |
| 3 | 2026-12-09 | Ahmed Samih — real user outside the team | Hisham Magdy | Registered as Reporter via /register, created a ticket with an image | "beautiful" | 5 | See "Changes made based on the feedback" below |
| 4 | 2026-12-10 | University student (fellow student, outside the team) | Mahmoud Ashour | Looked through the live site (reporter view) on my device | "كل حاجة والتجربة كويسة وجميلة" | 5 | None — no change requested |
| 5 | 2026-12-10 | Mazen — real user outside the team | Mahmoud Ashour | Registered a Reporter account, logged in, created a ticket, no photo | "كل حاجة كويسة بس مش مية في المية" — login was easy, the ticket step was confusing | 4 | Added a short guidance line to the New Ticket page explaining the report steps |

## Changes made based on the feedback

Four testers rated the app 5/5. One tester, Mazen, rated it 4/5 and found the ticket/report step confusing ("everything is good but not 100%"). Changes made from this testing round: (1) Self-registration was added (PR #18, CMR-38) so real users could create their own Reporter accounts for the tests. (2) The "Create a reporter account" link on the login page rendered invisibly; its styling was fixed (PR #24, PR #27) and deployed, so new users can now find registration. (3) A short guidance line was added to the New Ticket page explaining the report steps, in response to Mazen's feedback that the ticket step was confusing.
