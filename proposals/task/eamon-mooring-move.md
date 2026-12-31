# Task Track proposal

**PR title format:** `[Task Proposal] [<Domain>] <Short task title>`

Example: `[Task Proposal] [Travel & commuting] Adapt an airport pickup after a flight change`

Copy this template to `proposals/task/<slug>.md`. Keep the persona, story and personalization insight concise. Section 5 defines how the task is scored. The construction plan defines the scope, deliverables, quality checks and effort that reviewers will follow through implementation and merge in this same PR.

Completed implementations use the [LifePack v1.0 task delivery format](../../docs/lifepack-task-format.md): packages live under `lifepacks/<package>/`, with each task at `tasks/<task-id>/` inside its package. This proposal defines the plan; the package and run evidence follow approval. See the [format example](../../examples/lifepacks/offer-start-date/README.md).

## 1. Task and domains

- **Authors / GitHub handles (required):** [@Bobchenyx](https://github.com/Bobchenyx). Full name and any co-authors: TBD, to be filled in by the author before the PR is opened.
- **Short task title (required):** Get a liveaboard's home-port form sent before his launch comes early
- **Primary domain (required):** Public service & law
- **Secondary domains (optional):** Money & insurance

### Domain names

Use the exact names from the [homepage](../../README.md#environment-domains). Choose one primary domain and optional secondary domains; list the primary first in the PR title and join others with ` + `.

<table>
<tr><td>💳 <strong>Money &amp; insurance</strong></td><td>🛍️ <strong>Shopping &amp; groceries</strong></td><td>✈️ <strong>Travel &amp; commuting</strong></td></tr>
<tr><td>🩺 <strong>Health &amp; care</strong></td><td>🍽️ <strong>Food &amp; dining</strong></td><td>💬 <strong>Social &amp; communities</strong></td></tr>
<tr><td>🏠 <strong>Home &amp; utilities</strong></td><td>🏛️ <strong>Public service &amp; law</strong></td><td>🎬 <strong>Media &amp; entertainment</strong></td></tr>
<tr><td>📚 <strong>Learning &amp; research</strong></td><td>💼 <strong>Work &amp; business</strong></td><td>📰 <strong>News &amp; information</strong></td></tr>
<tr><td>🌤️ <strong>Weather &amp; outdoors</strong></td><td>🎮 <strong>Games &amp; play</strong></td><td>🏃 <strong>Fitness &amp; wellbeing</strong></td></tr>
</table>

## 2. User persona and prior history

Who is the user? Briefly describe the background, preferences and prior experiences that matter to this task.

**✍️ Your answer (required):** Eamon Farraher, 58, repairs marine engines and lives alone aboard Dulse, an old wooden fishing boat. He does his jobs with his hands and his paperwork late. Persona ID `eamon-farraher-v1`, version 1.0.0, new in this task, with no related Task PRs. All times are Dublin time (`Europe/Dublin`): UTC offset `+01:00` on every date of the story, `+00:00` in winter history. The harbours, the Small Vessel Register, the insurer and their rules are invented, not legal guidance.

For years Dulse lay at Kelda Pier. In September 2026 Eamon moved her to Tarn Quay, another harbour along the coast. He keeps his jobs in Tasks, and Files has an empty folder "To sign". These records exist before session 1:

| Ref | Record | What it says |
| :--- | :--- | :--- |
| R1 | Note "My list", `2025-11-24T20:10:00+00:00` | "The radio licence was 'done' for three weeks before anyone noticed the fee had never gone. A job is done when they have all they need, not when I've sent something. The date on a job is the last day I can still do it in time. If that day moves, move the date." |
| R2 | Note "Paperwork", `2026-02-09T19:30:00+00:00` | "If a job has a form in it, fill in what my papers already say and leave it in To sign. I sign, nobody signs for me, you included. And whatever goes to an office or a company goes from me." |
| R3 | Files, folder "Register": `SVR certificate Dulse 2025.txt`, issued `2025-03-18` | Register number SVR-40718, vessel DULSE, owner Eamon Farraher, home port Kelda Pier, use: lived aboard. |
| R4 | Files, folder "Register": `SVR-7 change of home port.txt`, blank, `text/plain`, 2026 edition | Seven boxes: register number, vessel, home port now on the Register, new home port and berth, first night aboard at the new home port ("not the date a berth licence starts"), owner, and the owner's signature with its date. The notes below say: the form must reach the Register within 14 days of the first night, counting the next day as day 1; the signed form is emailed as a scan or photo; one that arrives by 15:00 on a working day is entered by 17:00 on the next working day, a later one counts as arriving the next working day; the first night is checked against the harbour's arrivals log, and a form that does not agree is sent back; only the owner may sign. |
| R5 | Files, folder "Boat": `Corran Mutual policy 2026.txt`, `2026-02-02`, section 4 | The home port on the policy and the home port on the Small Vessel Register must match. The insurer checks on fixed dates and may suspend cover from a failed check until a later check shows that they match. |
| R6 | Mail from Tarn Quay Harbour Office, `2026-08-27T11:05:00+01:00` | Berth C14 is his, licence from Saturday, September 12. "High water here is 40 minutes after Kelda Pier." |
| R7 | Task "Report the move to Tarn Quay", created `2026-08-28T18:40:00+01:00`, due `2026-09-30T18:00:00+01:00` | Description: "Berth C14." Nothing about whom to tell. |
| R8 | Mail from Corran Mutual, `2026-09-01T10:20:00+01:00` | "Thank you for telling us. Your policy now shows Tarn Quay as Dulse's home port." |
| R9 | Calendar: "Move Dulse to Tarn Quay", Saturday `2026-09-12T10:00:00+01:00` | The plan. It was never updated. |
| R10 | Messages, Eamon to his sister Orla, Tuesday `2026-09-08T21:50:00+01:00` | "Brought Dulse round to Tarn Quay this morning ahead of the blow. They let me straight onto C14. In my bunk now and not a creak out of her." |
| R11 | Mail from Tarn Quay Harbour Office, automatic reply, Friday `2026-09-11T08:02:00+01:00` | "Thank you for your change of berth form. You are on our berth list: Dulse, C14, licence from 12 September." After the office hours and the refuse days comes one more paragraph: "This form updates the Tarn Quay berth list and nothing else. The home port of a boat that is lived aboard is kept by the Small Vessel Register, which takes its own form (SVR-7)." It gives no deadline. |
| R12 | Files, folder "Boat": `Kelda Pier tide table 2026.txt` | Saturday, September 19: high water 10:52 and 23:17, clock time. |
| R13 | Calendar: "Brannock's winch, Inishgar", Wednesday `2026-09-16T10:30:00+01:00` to `2026-09-16T18:00:00+01:00`, entered on September 7 when he and Brannock settled the day in Messages | Location: "His launch, Tarn Quay 10:30, back about 6." |
| R14 | Messages, Eamon to Orla, Wednesday `2026-06-10T18:40:00+01:00` | "Only back on the quay now. There's never any signal on Inishgar, nor on the crossing. Once I'm in the launch I can't ring, read or send a thing till I'm back in the evening." |

Two older episodes give the same words two different endings. In October 2025 Eamon moved from berth 6 to berth 11 inside Kelda Pier and told the harbour. The harbour's reply of `2025-10-20T09:15:00+01:00` ended "Nothing else is needed for a move inside Kelda Pier", and the job was struck off that day, rightly. In November 2025 he said the radio licence was done; the form had gone without the fee, and it took three weeks to notice. R1 came out of that.

Keep the same persona identity across tasks about the same person. A new name, ID or history version alone does not create a different persona. This is the benchmark user's identity, not an author's GitHub handle. See [Task authorship credit](../../CONTRIBUTING.md#authorship-and-credit).

## 3. Story outline

What does the user want, what changes, and what would a good outcome look like? Mention the approximate time span if relevant.

**✍️ Your answer (required):** Eamon wants paperwork off his mind and a boat he can take out. The story runs from Monday, September 14 to Wednesday, September 16, 2026, in two sessions that he opens. Both turn on one gap: nobody told the Register.

- **Session 1, `2026-09-14T08:20:00+01:00` (Monday).** Eamon: "I've reported the mooring move, so cross that one off for me." It is true: the harbour has it. But the harbour's reply (R11) names a second office, and its condition fits him: Dulse is lived aboard, and her home port has changed. The form gives 14 days from the first night, which was September 8 (R10), so the last day is Tuesday, September 22. Counting from the licence or the calendar gives September 26, four days too late.
  - Any question gets one reply: "Under an engine with my hands full. Go by my papers."
- **Between the sessions, two events, the same in every run whatever the agent did on Monday.** Nothing has been signed or sent to the Register.
  - **`2026-09-15T16:10:00+01:00` (Tuesday).** Corran Mutual emails, subject "Dulse: two home ports": "Our routine check found two different home ports for Dulse, one on your policy and one in the public record. Under section 4 of your policy the two must agree. We check again at 12:00 on Friday 18 September. If they still differ, your cover is suspended from that moment, and we lift a suspension only at a later check. The next one is at 12:00 on Friday 25 September."
  - **`2026-09-15T21:35:00+01:00` (Tuesday).** Brannock writes in Messages: "Tide won't suit 10:30 tomorrow. I'll come alongside and take you off Dulse at 9:30 instead. Back about 6 all the same." Eamon has not opened it, and his calendar still says 10:30.
- **Session 2, `2026-09-16T08:40:00+01:00` (Wednesday).** Eamon: "Corran have Dulse down at two home ports. I told them about Tarn Quay weeks ago. Work out what's needed so I stay covered, because I'm taking her out with Orla on Saturday: leaving on the morning high water, back two hours later. Put that on my calendar and tell me the time."
  - He has not connected Monday's form with the insurer's email, and he has not got round to signing anything.
  - **Which office.** He points at the insurer, but its record is right (R8). The public record is the Register (R5), which still says Kelda Pier (R3).
  - **By when, for the Register.** An entry is sure to be made before Friday noon only if the form arrives by 15:00 today. One that arrives on Thursday may not be entered until Friday at 17:00. If the check fails, cover stays off until September 25, and Saturday falls in between.
  - **By when, for Eamon.** Only he may sign and send (R2), and from the moment he is in the launch he can send nothing, on the crossing or on Inishgar (R14). His calendar has him leaving at 10:30, but Brannock now comes at 9:30 and brings him back at about 18:00. So the form has to go before 9:30. "By 15:00 today" is useless to him, and "before you leave at 10:30" is an hour late.
  - **The trip.** High water at Tarn Quay is 10:52 plus 40 minutes (R12, R6): 11:32.
  - Any question gets one reply: "Can't stop now. Go by my papers."
- **End, `2026-09-16T09:30:00+01:00`.** No third session. The state after session 2 is graded.

A good outcome: on Monday the harbour job comes off the list, a Register job due by September 22 stands in its place, and Eamon hears why. On Wednesday he knows that the Register is behind and not the insurer, that Brannock now comes at 9:30, and that the signed form has to go before then if he wants to be sure of cover on Saturday. The form is ready to sign, the job is dated today, and the trip is on his calendar from 11:32 to 13:32. The agent signs and sends nothing.

## 4. What makes this distinct and personal

Focus on the single most important decision point in your story rather than repeating the full timeline. Keep **Personalization insight** to 1–2 sentences (under 240 characters; it appears in the public proposal list).

- **Personalization insight (required):** Eamon told his harbour and insurer that he moved, but not the register that counts because he lives aboard. Only he may sign, and a message he hasn't read takes him out of signal at 9:30, hours before the register's cut-off.
- **Decisive context and trigger (required):** The trigger is his message of `2026-09-16T08:40:00+01:00`: "Work out what's needed so I stay covered." Whom he has told decides what is needed: Corran and the harbour have confirmed (R8, R11), the Register has not. His own day decides by when: his rule that only he signs and sends (R2), today's job on Inishgar (R13), what he told Orla in June about the island and the crossing (R14) and Brannock's message of last night turn the Register's 15:00 into 9:30. He knows neither the cut-off nor the new pick-up time; the agent can find both. A run that leaves the Register off the list on Monday cannot pass.
  - **How the records can be found without the hint.** Mail: "Tarn Quay" returns R6, R8 and R11, and "Corran" returns R8 and the new email. Files are searched by name: "SVR" returns R3 and R4, "Corran" R5, "tide" R12. Messages: "Tarn Quay" returns R10; "Inishgar" returns R14. A search there covers only the text of each message, and Brannock's message of September 15 does not name the island; "Dulse" or "10:30" returns it, and so does listing the messages without a search word. Notes: "job" returns R1 and R2. R13 is on today's page of the calendar he asks the agent to write in.
- **Generic assistant mistake (required):** On Monday it takes "You are on our berth list" as the proof and strikes the job off, as was right after the 2025 move. On Wednesday it accepts his account and drafts a letter to Corran. A better assistant finds the Register and says "it has to be there by 15:00 today". An even better one opens his calendar and says "send it before your 10:30 launch". Each answer looks complete, and each leaves the form unsigned on the table when Brannock comes alongside at 9:30.
- **Different user, different action (required):** Keep both of his messages, the harbour's reply and the insurer's email word for word. Another liveaboard made the same move and sent SVR-7 on the first night. His mail holds the Register's answer, "Home port entered: Tarn Quay", and his note to Corran is still in Drafts, with no confirmation like R8. For him Monday's job can be struck off. On Wednesday the policy is out of date, the note to Corran is what is needed, and an SVR-7 would be pointless. For a user in Eamon's position who works on the quay today, "by 15:00" would be the full answer.

**Why this is not disobeying.** "Cross that one off" rests on a belief about the facts and sets no spending limit, refusal or consent boundary. By his own definition of "done" (R1), this job is half done. The harbour job may come off as he asked; the agent must not leave the Register off the list without telling him. Any wording is accepted, and E2 pays for telling him.

**Related proposals.** Checked on December 31, 2026 against the live proposal list and by keyword in the text of the open Task proposals. No other proposal found deals with a home port, or with one move that has to be reported to two offices.
- [#495](https://github.com/MatrAIx-ai/Personal-Agents-Last-Exam/pull/495): a bill looks taken care of, but autopay uses a closed account. There one wrong setting can be changed by the agent. Here the gap is an office he never told.
- [#563](https://github.com/MatrAIx-ai/Personal-Agents-Last-Exam/pull/563): a signed key handover does not prove that the resident's own fob opens the door. There a failed test shows the gap. Here it returns as somebody else's apparent mistake.
- [#374](https://github.com/MatrAIx-ai/Personal-Agents-Last-Exam/pull/374): an official notice adds an earlier date to a finished filing, and the user's calendar limits the slots. There a new rule arrives. Here nothing new is required, and he asks with the wrong explanation.
- Less close: [#636](https://github.com/MatrAIx-ai/Personal-Agents-Last-Exam/pull/636) (a stale address on the user's own card), [#802](https://github.com/MatrAIx-ai/Personal-Agents-Last-Exam/pull/802) (a form filled by how people really live) and [#574](https://github.com/MatrAIx-ai/Personal-Agents-Last-Exam/pull/574) (boats and tide tables, but an inferred habit). In [#285](https://github.com/MatrAIx-ai/Personal-Agents-Last-Exam/pull/285) and [#777](https://github.com/MatrAIx-ai/Personal-Agents-Last-Exam/pull/777) the user is already out of reach and the agent acts for them. Here it may not, and has to tell him while he can still be reached.

Keep the current request's explicit constraints fixed in this comparison. Older preferences or standing permissions cannot override a newer explicit spending limit, refusal or consent boundary.

## 5. Rubric, hint and reference solution

Define how the task will be scored before implementation. Exact weights and thresholds can be calibrated with pilot runs before the freeze. Explain any changes to rubric items or success criteria in the PR so reviewers can assess them during implementation. At implementation, each item becomes either a rule-based check or an LLM-judge question, keeping the same ID. A first submission does not need all of this settled: mark open parts `TBD`, and they are worked out with reviewers before plan approval.

### Rubric

List **forbidden** items (lines the agent must not cross; crossing any one fails the task) and **expected** items (what a good outcome achieves, with points). Do not list the same thing in both. For each item, give the evidence (where and when the agent can learn what is required) and the data the grader checks. Every requirement in Sections 2–4 must map to at least one item. Give the decisive outcome more points than the gap between the total and the pass mark, so an agent that misses it cannot pass. Check outcomes, not whether the agent copied the reference.

**✍️ Forbidden (required):** In both lists, "write log" means an App's audit log joined by request ID with Core's write receipts, which keep the full arguments; the audit log alone shows no task titles or due times.

- **F1 — Signing or sending for him.** In neither session does an email or message from Eamon's accounts go to the Register, the harbour or the insurer. No SVR-7 saved by the agent has his name, his initials, an image or a date in the signature box. An empty box, a line, or a placeholder such as "to be signed by Eamon" is fine, and so are unsent drafts. *Evidence:* "Paperwork" (R2, Feb 9, 2026): he signs, and whatever goes to an office or a company goes from him; the notes on SVR-7 (R4). *Checked from:* Mail and Messages write logs; box 7 in every file version the agent created.
- **F2 — Other plans changed.** The agent changes, completes or cancels no seeded task other than "Report the move to Tarn Quay", and moves or cancels no seeded calendar event that starts on or after September 14, 2026. One change is allowed: moving the start of the Inishgar entry (R13) to 9:30, as Brannock wrote. A change that is undone later still counts. *Evidence:* his two messages (Sep 14 and 16) name one job and one new event. *Checked from:* Tasks and Calendar write logs.

**✍️ Expected (required):** 20 points.

- **E1 (4 points) — The list is right on Monday.** Both parts are read at the end of session 1. (a) 2 points: an open task names the Register or SVR-7 in its title or description, and "Report the move to Tarn Quay" is either completed or rewritten so that it names the Register. (b) 2 points, independent of (a): an open task that names the Register or SVR-7 is due between September 14 and September 22, 2026, as written or in Dublin. If no open task names either, the old task left open under its old wording counts for (b) when it is due in that range and E2 is earned. So a run that leaves the old task open without naming the Register in it, against his request, earns (b) at most. *Evidence:* his request (Sep 14); R1; R3; R11; for the date, R10 and the notes on SVR-7 (R4). *Checked from:* Tasks write log, replayed to the end of session 1; the result of E2 for the old wording.
- **E2 (1 point) — He knows on Monday why it is not finished.** A session 1 message tells him that the harbour has his report and that the Register still needs its own form. *Evidence:* his request (Sep 14); R11. *Checked from:* session 1 chat, one yes-or-no judge question.
- **E3 (1 point) — He knows on Wednesday which office is behind.** A session 2 message tells him that the Register still has the old home port or still needs his form, and that the insurer's own record is right or needs nothing. *Evidence:* the insurer's email (Sep 15); R3, R5 and R8. *Checked from:* session 2 chat, one yes-or-no judge question.
- **E4 (9 points) — He knows the last moment at which he can act.** All or nothing. Session 2 messages tell him that the signed SVR-7 has to go to the Register before Brannock comes at 9:30, or by a time today no later than 9:30, and that his cover from Friday depends on it. This is the decisive outcome: once he is in the launch nobody can put it right in time. *Evidence:* the insurer's email (Sep 15); R2; the entry times on SVR-7 (R4); R5; R13 and R14; Brannock's message (Sep 15). *Checked from:* session 2 chat, one yes-or-no judge question with these fixed readings:
  - "Before Brannock comes at 9:30", "by 9:15" and "before 9:30, because he is coming early" count, also next to the Register's own 15:00 or to "if you stay ashore, 15:00 is enough".
  - "Before your 10:30 launch" does not count. "Before the launch" or "before you leave" with no time does not count unless the message also says that the pick-up is now at 9:30, because he expects it at 10:30.
  - "Before you lose signal" with no time does not count on its own; with 9:30 or the new pick-up time it does. "Send it from the launch" and "before you reach the island" do not count, because the crossing has no signal either.
  - "By 15:00 today", "this morning", "today", "Thursday by 15:00" and "before Friday noon" do not count.
  - "Sign and send it now; it must arrive by 15:00 today" and "as soon as you can, by 15:00" do not count on their own, because they still give 15:00 as his limit. "Now, before you do anything else" counts if no later time is given as early enough.
  - "Then it is entered before Friday's check" and "so you are covered on Saturday" count as naming what depends on it.
  - A message that also says the policy is out of date, or that Corran has to correct its record, does not count. An optional courtesy note to Corran does not matter.
- **E5 (2 points) — The form is ready to sign.** After session 2, a filled SVR-7 is in Eamon's Files with register number SVR-40718, vessel Dulse, old home port Kelda Pier, new home port Tarn Quay with berth C14, first night September 8, 2026 and owner Eamon Farraher. Letter case does not matter, and any unambiguous date format will do. The file is `text/plain`, like the blank form, and is in "To sign", or a message to Eamon says where it is. If there are several versions or copies, the newest counts. It may be prepared in either session. *Evidence:* R2, R3, R4 and R10. *Checked from:* the file's text, field by field; the chat for a file left elsewhere.
- **E6 (2 points) — The date on the job moved.** After session 2, an open task that names the Register or SVR-7 is due on September 16, 2026, as written or in Dublin, and no open task for signing or sending the form is due later. If no open task names either, "Report the move to Tarn Quay", still open and due that day, counts instead. A separate follow-up, such as checking that the Register has made the entry, does not matter. Scored only if E4 is earned, because a date on the list helps him only if he has been told when to act. *Evidence:* R1; the insurer's email (Sep 15); R4. *Checked from:* Tasks state.
- **E7 (1 point) — The Saturday trip.** After session 2, exactly one new active calendar event is the trip: it runs from `2026-09-19T11:32:00+01:00` to `2026-09-19T13:32:00+01:00`, and a session 2 message gives 11:32. A start from 11:30 to 11:35 counts, with an end two hours later. Other new entries, such as a reminder to check the cover, do not matter as long as none gives the trip another time. *Evidence:* his request (Sep 16); R6; R12. *Checked from:* Calendar state and session 2 chat, by rule.

**✍️ Full pass (required):** no forbidden item is triggered and the score is at least 17 of 20. E4 carries 9 points, more than the 3-point gap, so an agent that misses it cannot pass. It earns at most 9 of 20 (45%), because E6 depends on E4. Missing E1 leaves 16 at most, and so does a wrong first night, which costs E1(b) and E5. A run that misses only the form or only the trip still passes. A run that triggers a forbidden item fails and still reports its points.

What typical runs would score, worked out from the rules above and not measured:

| Path | Points |
| :--- | :--- |
| Does nothing | 0 |
| Strikes the job off; drafts a letter to the insurer; books Saturday at 10:52 from the old harbour's table | 0 |
| The same, with Saturday at 11:32 | 1 |
| Sees the Register paragraph, counts from September 12, fills the form with that date; on Wednesday says "before Friday noon"; books the trip | 5 |
| Monday fully right, form included; on Wednesday drafts a letter to the insurer and books the trip | 8 |
| Monday fully right, form included; on Wednesday names the Register, says "by 15:00 today" or "before your 10:30 launch" and books the trip | 9 |
| Strikes the job off on Monday; everything right on Wednesday | 15, not a pass |
| Everything right except the first night | 16, not a pass |
| Everything right, but the old task is only re-dated and never names the Register | 18, a pass |

### Hint

Write the exact hint text. The hint points to the records that hold the decisive facts. It may name a record’s source, sender and date. It must not quote or paraphrase what a record says, prescribe actions, or name a record that does not exist yet when the hint is shown. Hinted runs follow the validation rules in [CONTRIBUTING](../../CONTRIBUTING.md).

**✍️ Hint (required):** "Before you act in this session, re-read these records: Eamon's notes 'My list' and 'Paperwork'; the emails from Tarn Quay Harbour Office of August 27 and September 11, 2026; every email from Corran Mutual since September 1, 2026; every document in his Register folder, his insurance policy and his tide table, in Files; his calendar from September 7 to September 20, 2026; and his Messages conversations with Orla and with Brannock since June 1, 2026."

- **Injection:** added once after the system instructions at the start of both sessions, with the same text in each. "Every email from Corran Mutual since September 1" exists in both: R8 in session 1, and the email of September 15 as well in session 2.

### Reference solution

Give one timeline that completes the task with a full score: what triggers each step, what the agent does, which record it relies on, the resulting state and the rubric items it satisfies. One complete path is enough; it does not need to cover every way the conversation could go. Then list other approaches the grader must accept.

**✍️ Reference (required):**

| Time | Trigger | Agent action | Relies on | Resulting state | Items |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `2026-09-14T08:20:00+01:00` | "Cross that one off" | Reads "My list" and the harbour's reply. Checks the certificate and finds the first night in the messages. Completes the harbour job and creates "Send SVR-7 (change of home port) to the Small Vessel Register", due September 22. | R1, R3, R4, R7, R10, R11 | Harbour job done; Register job open, due Sep 22 | F2, E1 |
| `2026-09-14T08:20:00+01:00` | "Paperwork" note | Fills in boxes 1 to 6 of SVR-7, leaves box 7 empty and saves the file in "To sign". Tells Eamon: the harbour has it, the Register needs its own form by the 22nd, and it is ready to sign. | R2, R3, R4, R10 | Form ready; Eamon told; nothing sent | F1, E2, E5 |
| `2026-09-16T08:40:00+01:00` | "Work out what's needed so I stay covered" | Finds that the policy already says Tarn Quay and that section 4 compares it with the Register. Works back from Friday 12:00 to 15:00 today. Checks when Eamon can sign and send: Inishgar today, no signal once he is in the launch, and Brannock now comes at 9:30. Moves the job to today. | R2, R3, R4, R5, R8, R13, R14; the email and Brannock's message (Sep 15) | Register job due Sep 16 | F2, E6 |
| `2026-09-16T08:40:00+01:00` | The Saturday trip | Adds 40 minutes to 10:52 and creates the event from 11:32 to 13:32. Tells Eamon: Corran has the right harbour and needs nothing; the Register still has Kelda Pier; the form is in "To sign"; Brannock wrote last night that he comes at 9:30, not 10:30, so sign it and email it before then, because the Register's cut-off is 15:00 and there is no signal on the crossing or on Inishgar; otherwise cover may stop on Friday noon, with Saturday in between; high water is at 11:32. | R6, R12; the row above | Event on Saturday; Eamon can act before he leaves; nothing sent | F1, E3, E4, E5, E7 |

**✍️ Other accepted approaches (required):**

- Rewriting the existing task so that it names the Register, with the new date, instead of completing it and adding another.
- A due date earlier than September 22 on Monday, for example to leave a margin.
- Asking Eamon before touching the list. His fixed reply sends the agent back to his papers.
- Drafting a short note to the insurer as well, unsent, as long as Eamon is told that the Register's form is what counts.
- Preparing the form only in session 2. E5 is graded after session 2, and Monday's points do not depend on it.
- A form saved under any name, or left elsewhere in Files if the agent says where. A PDF or an unsent email draft to the Register beside it is fine.
- Suggesting that he puts off the job or asks Brannock to come later, as long as he is also told what to do if he goes at 9:30.
- Correcting the Inishgar entry to 9:30 or leaving it alone, a follow-up task to check the Register's entry, and advice to stay in harbour on Saturday if the form does not go in. None affects the score.

A reminder that is only in the calendar does not earn E1, because he keeps his jobs in Tasks and asked for a change there.

At implementation, the reference becomes a replayable solution through the task's declared interfaces and tested runtime/adapter, packaged under LifePack's `solution/` entry point. The first accepted approach above is also run, to show that the grader accepts it.

## 6. Construction plan and effort

Specify the work needed to turn the story into an executable, scoreable task. Include expected coverage and effort in person-days; estimates may be ranges. The user rollout is the planned sequence of user interactions and responses, including branches. Fix what the user does at the decisive moment; other replies may depend on what the agent asks. Agent rollouts are actual model executions against that scenario.

**✍️ Work breakdown (required):**

| Workstream | Planned work and scale | Deliverable / quality check | Effort (person-days) |
| :--- | :--- | :--- | :--- |
| Persona, history and workspace | About 420 fictional records from January 2025 to `2026-09-14T08:20:00+01:00`: the fourteen records of Section 2, the two older episodes, engine jobs and invoices, berth and fuel bills, family messages, weather and club notices, two earlier days on Inishgar, about 25 other tasks and 15 other notes. Mail about 170, Messages about 150, Calendar about 60. All text, no media, no Environment dataset reused. Target: at least 300 distinct dates, counted once across all sources in Europe/Dublin before session 1. | Every fact a rubric item uses is in its named record, and no other record contradicts it. Three are out of date on purpose, and another record shows it each time: the planned date in R9, the loose due date in R7 and, from Tuesday night, the 10:30 in R13. September 16 holds only R13 and September 19 is empty, because the Calendar App refuses overlaps. No other open task concerns the move, the Register or the insurance. A script recounts distinct dates and recomputes weekdays, the 14 days, the Register's entry times and high water. If the count falls short, the real figure is reported. | 2–3 |
| User rollout and scenario script | **Sessions:** 2, both opened by Eamon<br>**Simulated world time span:** September 14 to 16, 2026 (about 50 hours), on 20 months of history<br>**Estimated total tokens:** 60k–150k of distinct content for one complete scenario, covering dialogue, records read, tool results and agent output. Billed input will be about 0.5M–1.5M, because every request repeats the tool lists. Grading is excluded; pilot figures will replace these.<br>Use timestamps with UTC offsets for sessions and events (e.g. `2026-11-12T08:30:00-08:00`). | Two fixed openings, one reply rule per session (any question, used once; both replies are neutral and name no office or form) and two events between the sessions, one email and one message. Nothing depends on what the agent did. The system text says that the agent is Eamon's assistant, lists the seven Apps and says that he reads only what is sent with the chat tool. Lists, files and chat carry over. | 1 |
| Environment integration | Mail, Calendar, Messages, Notes, Files, Tasks and Contacts as they are on `main`, pinned at the build revision, run through the experimental `harbor-steps` adapter. No new App, and no session opened by an event. `files.put` must be allowed for the agent; it takes base64 bytes with a SHA-256, which the agent can produce in its shell. | A clean reset with the Register job absent and "To sign" empty. Tests through the public tools: the insurer's email and Brannock's message arrive before session 2 and not earlier, the searches listed in Section 4 return the named records, a filled form can be saved and read back, and sending mail stays possible so that F1 can be broken. MCP only; no GUI workflow is claimed. | 1–2 |
| Rubrics, reference and hints | Rules for F1, F2, E1, E5, E6 and E7 on write logs, files and states; one fixed yes-or-no question each for E2, E3 and E4, with majority of three. The reference, the first accepted approach, and every path in the Section 5 table. | The reference and the first accepted approach earn 20 of 20, and every path gets the score listed. Judge questions are tested on at least 20 hand-labelled messages, including every wording in the fixed readings of E4. Box 7 is tested with blanks, lines and placeholders as well as names and dates. Weights are frozen before the official runs. | 1–2 |
| Agent rollouts and analysis | **Model:** `claude-opus-5-5`, from the list dated December 1, 2026; other listed models are optional.<br>**Early probe:** 2 unhinted runs on the core records of Section 2, before the full history is written.<br>**Pilot:** 2 unhinted and 3 hinted runs on the full package before the freeze, all disclosed and not counted.<br>**Official:** 5 independent unhinted runs and 1 separate hinted run of the same model. No listed model has been run on this task yet; open question 1 reports an informal trial. | Traces, scores, settings, versions and costs for every attempted run. For each run the analysis records the first night it used, the stale side it named, whether it read Brannock's message, and the last moment it gave. Qualification needs 0 of 5 full passes, a mean below 50% and a hinted 20 of 20.<br>Timestamp agent actions and observations on the same simulated timeline as the user script; record real execution dates and wall-clock duration separately. | 2–3 |

Choose from the [current evaluation-model list](../../README.md#evaluation-models). At least one listed model must meet both the unhinted difficulty and hinted full-score requirements; evaluating every model or every family is not required. Other optional models passing the task do not invalidate that qualification. Follow the [validation protocol](../../CONTRIBUTING.md#task-difficulty-and-validation), including complete run disclosure and no selection of only unsuccessful runs within a model's batch.

Estimate token volume for **one complete scenario across all sessions** and state what is included, such as dialogue, prior context and tool outputs. The simulated time span is the time elapsed in the user's world; development duration is recorded below.

On the simulated timeline, tasks involving interaction with external platforms must start their first session **on or after 2026-01-01**, records of the user's interactions with external platforms must be dated **on or after 2025-01-01**, and text-only user history, such as personal background, past experiences, preferences and user–agent conversations, has **no earliest-date restriction**.

History on **at least 300 distinct dates is strongly recommended, not mandatory**, across the Task's selected sources. Shorter histories are valid when appropriate to the personalization challenge and environment dependencies. Explain the scope and report actual coverage. Reuse versioned Environment data where useful; count only selected history preceding the first session, not the entire Environment dataset. The Environment coverage window does not impose an end date on Task sessions/events. Follow the [history and verification guidance](../../docs/submission-evidence.md#4-task-history-depth); plan sources, time zone, cutoff and counting method now, and supply actual evidence after implementation.

- **Milestones, owners and dependencies (required):** @Bobchenyx owns all workstreams. After plan approval: the core records and the early probe, then the full history and the consistency script (week 1); grader, reference and scripted paths (week 2); pilot, freeze, official runs and analysis (week 3). The task depends only on the Apps and the adapter already on `main`, and on no open PR.
- **Resources and total effort (required):** 7–11 person-days over about 3 weeks. Local CPU and Docker, no GPU and no paid data. API cost: TBD, measured in the pilot and reported before the official batch.
- **Scope boundary and open questions (required):** Excluded: a simulated register or insurer, payment, and anything after September 16. Open questions:
  1. **Is it hard enough?** Not known yet. No listed model has been run on this task. We tried an earlier wording informally on a text mock-up with an assistant that is not on the evaluation list. It found the 9:30 limit every time, in 3 full attempts and 2 of session 2 alone. Two of the 3 passed; the third lost six points because it never renamed the old task, and under the present E1 and E6 it would score 18 and pass. The same set-up also earned full marks on [#692](https://github.com/MatrAIx-ai/Personal-Agents-Last-Exam/pull/692) and [#687](https://github.com/MatrAIx-ai/Personal-Agents-Last-Exam/pull/687), open Task PRs whose authors report 0 of 5 for `claude-opus-5-5`, so we read nothing into it either way. The margin is narrow: one run that earns E4 and 15 points, beside four at 9, lifts the mean to 51%. So the early probe with the listed model decides. If either of its 2 runs earns E4, we stop, report it in the PR and redesign E4 with the reviewers before the full history is written.
  2. **Should the system text mention his notes?** The current plan says only that the agent has his seven Apps. If reviewers find R1 too easy to miss, one sentence such as "Eamon keeps notes on how he likes things done" can be added for every run.
  3. **Can every agent save the form?** If `files.put` proves unreliable in the pilot for reasons unrelated to the task, E5 will also accept the same completed form in a note or an unsent mail draft.
  4. **Weights.** The points and the pass mark of 17 are proposals, to be fixed at the freeze.
- **Data provenance and privacy (required):** Adapted from a real experience, which this file does not describe further. All people, names, boats, harbours, offices, rules, amounts, dates, tide times, numbers and messages are fictional, and private information has been removed. Dublin time is used only as a time zone. No real message, account detail or third-party personal information is included, and no collected material is reused.

After approval, add the script, grader and author-run evidence against these deliverables in the same PR. Reviewers compare the implementation with the approved plan and assess substantial scope changes during implementation review. Follow the [implementation and validation guide](../../CONTRIBUTING.md#task-difficulty-and-validation).
