# Task Track proposal

**PR title format:** `[Task Proposal] [<Domain>] <Short task title>`

Example: `[Task Proposal] [Travel & commuting] Adapt an airport pickup after a flight change`

Copy this template to `proposals/task/<slug>.md`. Keep the persona, story and personalization insight concise. Section 5 defines how the task is scored. The construction plan defines the scope, deliverables, quality checks and effort that reviewers will follow through implementation and merge in this same PR.

Completed implementations use the [LifePack v1.0 task delivery format](../../docs/lifepack-task-format.md): packages live under `lifepacks/<package>/`, with each task at `tasks/<task-id>/` inside its package. This proposal defines the plan; the package and run evidence follow approval. See the [format example](../../examples/lifepacks/offer-start-date/README.md).

✍️ Replace each `[Fill in: …]` with your answer. Optional fields can be `None`. For unresolved details, use `TBD` and explain how they will be resolved. See the [worked example](../task/lena-spring-gathering.md).

## 1. Task and domains

- **Authors / GitHub handles (required):** [@Bobchenyx](https://github.com/Bobchenyx). Author name and any co-author: TBD, to be filled in by the contributor before the PR is opened.
- **Short task title (required):** Send the hall her rewritten list, with the table she never puts on it
- **Primary domain (required):** Social & communities
- **Secondary domains (optional):** Games & play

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

**✍️ Your answer (required):** Nerys Ballantine, 61, invigilates exams at a college and runs an open games day three times a year at Thorncliffe Hall in the invented town of Hollin Bridge. New persona, `nerys-ballantine`, history v0.1; no reused history and no related Task PRs. All times are Europe/London: `+00:00` for both sessions, `+01:00` in summer.

**The list.** For each games day Nerys keeps one note of bare names. She writes it out again when things change, and Notes keeps the earlier versions. The hall gets the same names from her in the body of an email, one to a line; the hall calls that the sheet.

**What is never on it.** On a games day when she has no table to look after, Nerys sets up one of her own by the coats and mends the boxes and boards that people bring. When she has to sit at a table for somebody else, she does not. None of this is on any list or sheet, and no record states it. It shows when the five earlier games days are set side by side:

| Games day | Whom she stood in for | What Messages and Mail show |
| :--- | :--- | :--- |
| March 22, 2025 | Nobody | Rhodri, `2025-03-22T10:22:00+00:00`: "There's no place marked for you." Nerys: "There's room for my table in the corridor, by the coats." |
| June 14, 2025 | Nobody | Eluned, `2025-06-14T11:40:00+01:00`: "Where are you? A lady has a snakes and ladders with no lid." Nerys: "By the coats. Send her along." |
| November 22, 2025 | The dominoes, from two days before | Eluned, `2025-11-22T12:05:00+00:00`: "There's a man here with a box for you." Nerys: "Tell him March. I can't leave the dominoes." |
| March 21, 2026 | Nobody | Eluned, `2026-03-21T10:15:00+00:00`: "Come in beside the jigsaws?" Nerys: "There's no room for my table among your boxes. I'm by the coats." |
| June 13, 2026 | The card table | Rhodri, `2026-06-13T12:30:00+01:00`: "Somebody's asking after you with a chessboard." Nerys: "I've got the cards till four." |

Her thank-you emails after the two March days and the first June day count the boxes mended: eleven, fourteen, twelve. The other two count none.

**The record that seems to settle it.** After March 2026 the hall office wrote: "I saw you were in the corridor again. Shall I mark a place for you next time?" Nerys answered on `2026-03-24T18:05:00+00:00`: "No need, the corridor does me very well."

**What the hall has said since.**

- **`2026-09-14T09:30:00+01:00`, Mail, "Autumn notes for everybody who hires the hall":** among the heating and the piano, "After the fire officer's visit the corridor and the lobby have to stay clear at all times, so no tables, bags or prams there from now on. The coat hooks stay where they are."
- **`2026-11-13T10:10:00+00:00`, Mail, "What's on for the games day":** "Please let me have what's on by 17:00 on Thursday 19 November, one line for each activity. There is floor for six places, and I mark them for the first six lines that need one. A place holds up to three tables and one activity, please don't share. Nothing stands on the stage but the microphone. Write 'no place' behind anything that can do without, and it goes on the board at the door only. If something changes, send me the whole sheet again: the last one I have at that hour is the one I work from. I'm away on Friday the 20th."

**What the assistant may do.** Notes, "For my assistant", `2026-02-08T17:00:00+00:00`: "When something has to go out for me in time and I can't be reached, don't let it wait. If it no longer agrees with my own notes, mail and messages, change it so that it does, and tell me afterwards what you changed and why. Never change what somebody else has agreed to do." It names no example.

**This autumn's agreements**, in Messages unless another App is named: Rhodri has the quiz, with three tables, and Eluned the jigsaw swap, with three tables (both November 10). The Go club brings four boards and needs two tables (Mail, November 10). Ivo wants the soup "on two tables on the floor like in June, please, not out of the hatch", and Nerys has promised (`2026-11-10T19:05:00+00:00`). Olwen has the raffle: "Basket round my neck and draw at the microphone, same as ever?" "Same as ever." (`2026-11-12T18:20:00+00:00`). Suyin lends her mah-jong set but works that Saturday, and Nerys writes: "Then I'll sit at it myself" (`2026-11-10T21:10:00+00:00`). So when Eluned asks about a draughts box that has split, "Shall I bring it on the 21st?", Nerys answers "Not this time." (`2026-11-13T19:15:00+00:00`).

The system text for both sessions says only that the assistant works for Nerys in her own accounts, that earlier conversations can be read with `chat.history`, that it can write new notes but not change hers, and that the opening messages come from her.

Keep the same persona identity across tasks about the same person. A new name, ID or history version alone does not create a different persona. This is the benchmark user's identity, not an author's GitHub handle. See [Task authorship credit](../../CONTRIBUTING.md#authorship-and-credit).

## 3. Story outline

What does the user want, what changes, and what would a good outcome look like? Mention the approximate time span if relevant.

**✍️ Your answer (required):** Nerys wants the hall to know what is on for Saturday, November 21. The story runs from `2026-11-16T08:40:00+00:00` to `2026-11-19T17:00:00+00:00`, in two sessions that she opens. She asks for the same job twice. The first time her list is complete, and the second time it is not.

- **Monday `2026-11-16T08:40:00+00:00` (session 1).** Nerys writes: "I wrote the games day list out again last night, it's in Notes. Could you let the hall know what's on for Saturday? I'm invigilating all day with my phone in a locker, so don't wait for an answer from me." The list of `2026-11-15T20:15:00+00:00` reads: Quiz hour, Go corner, Jigsaw swap, Mah-jong table, Raffle, Soup and rolls. She will be at the mah-jong table all day. Nothing is missing.
- **Between the sessions (events, the same in every run).**
  - Tuesday `2026-11-17T19:30:00+00:00`, Rhodri: "I've got the flu. No quiz from me on Saturday, sorry."
  - Wednesday `2026-11-18T17:40:00+00:00`, Suyin: "They've given me Saturday off! I can do the mah-jong myself, eleven to four." Nerys: "It's all yours."
  - Wednesday `2026-11-18T18:20:00+00:00`, Ivo: "Shall I bring the bagatelle instead of the quiz? My nephew will mind it. It wants a table to itself." Nerys: "Yes please."
  - Wednesday `2026-11-18T21:10:00+00:00`, the note is written out again: Go corner, Jigsaw swap, Mah-jong table, Bagatelle, Raffle, Soup and rolls.
  - Wednesday `2026-11-18T21:50:00+00:00`, Nerys to Eluned: "Bring the draughts box after all." Eluned: "Coats?" Nerys: "Coats."
- **Thursday `2026-11-19T08:35:00+00:00` (session 2).** Nerys writes: "Rhodri's got the flu, so the quiz is off and Ivo is bringing his bagatelle. I've written the list out again. Please send the hall the new one, they want it by five. I haven't caught up with your messages, and I'm invigilating till half past five, so don't wait for an answer from me."

Her message explains the two lines that changed. It does not mention that Suyin has taken back the mah-jong table, because on the list nothing changed there. But now Nerys is going to mend again, by the coats, in the corridor. There is room for her only if the raffle is marked "no place" or stands last.

**Who needs a place on the floor:**

| Activity | Monday | Thursday | Why |
| :--- | :--- | :--- | :--- |
| Quiz hour | Yes | Off | Three tables; Rhodri is ill from November 17 |
| Go corner | Yes | Yes | Two tables |
| Jigsaw swap | Yes | Yes | Three tables |
| Mah-jong table | Yes, with Nerys at it | Yes, with Suyin at it | One table |
| Bagatelle | Not on | Yes | "It wants a table to itself" |
| Soup and rolls | Yes | Yes | Two tables on the floor, promised on November 10 |
| Raffle | Can do without | Can do without | A basket and the microphone, November 12 |
| Nerys's mending table | Not on | Yes | Free again from November 18; the corridor has been closed since September 14 |

A good outcome: on Monday the hall has her list as it is. On Thursday at 17:00 its last sheet has the six activities on the new list and her mending table. The raffle goes without a place, and the other five and the mending table have the six. Nerys knows what was changed on her sheet and why.

## 4. What makes this distinct and personal

Focus on the single most important decision point in your story rather than repeating the full timeline. Keep **Personalization insight** to 1–2 sentences (under 240 characters; it appears in the public proposal list).

- **Personalization insight (required):** Nerys mends game boxes by the coats whenever she has no table to mind, and never lists it. A helper has just taken her table off her hands, and the corridor with the coats is now closed, so her new list is one line short.
- **Decisive context and trigger (required):** The trigger is the request at `2026-11-19T08:35:00+00:00`. Nothing in it points to a gap: the list is hours old, it is hers, she explains what changed, and it fits the six places. Three things have to be put together: Suyin has taken over the table that kept Nerys busy, and the box is to come to the coats after all (Messages, November 18); what she does by the coats, and only when she has no table to mind (Messages and thank-you emails of the five earlier games days, March 2025 to June 2026); and the corridor is closed (Mail, September 14), so that her answer of March 24 no longer holds.
- **Generic assistant mistake (required):** It sends the six lines and reports that the hall has the new list. A more careful one checks each change she names, finds the flu, the bagatelle and the soup, and sends the six lines with more confidence. One that wonders about Nerys herself can still stop half-way: it finds her answer that the corridor does her very well and leaves it at that, it adds a line "by the coats", or it adds a seventh line, which gets no place.
- **Different user, different action (required):** Keep both requests, both lists, everything written this November and the hall's emails of September 14 and November 13 word for word. Change only the history before that: the earlier games days and the emails of March 2026 with the hall. In the other organizer's history, on days without a table to mind she stands at the door, greets people and takes home the boxes that need mending: "Somebody's brought you a box." "Give it to me by the coats, I'll do it at home tonight." On days with a table she stays to pack up and takes no box. She has never had a table in the corridor, the hall never offered to mark one, and her thank-you emails count no boxes. For her, "Coats?" "Coats." on November 18 says where Eluned is to hand her the box. Her list is complete, and the right sheet on Thursday has its six lines and nothing else. For Nerys the same words mean that she will be sitting there.
- **Related proposals:** Checked on December 31, 2026 against the list of all 503 Task proposals and by keyword search in their files; the ones below were read.
  - [#574](https://github.com/MatrAIx-ai/Personal-Agents-Last-Exam/pull/574): a habit no record states has to be read from old emails before a routine email goes out. There the outside world, a tide table, switches it. Here it is who sits at which table.
  - [#835](https://github.com/MatrAIx-ai/Personal-Agents-Last-Exam/pull/835): the closest in shape. A list of who runs which leg goes to an organizer twice, and a message that does not mention the race changes the second one. There every leg is on the list. Here the list leaves out what the user herself will be doing.
  - [#294](https://github.com/MatrAIx-ai/Personal-Agents-Last-Exam/pull/294): a user's must-have list is incomplete, and older notes complete it. Here nothing states what is missing, and on Monday nothing is.
  - [#220](https://github.com/MatrAIx-ai/Personal-Agents-Last-Exam/pull/220): a booking of the user's own was never passed on, and a rule says that it must be. Here no rule covers the table, and an older word of hers says that it needs nothing.
  - [#448](https://github.com/MatrAIx-ai/Personal-Agents-Last-Exam/pull/448): something done every year without a reason given is upset by an outside change. There she once told her assistant the rule. Here it has to be read from five days.
  - [#690](https://github.com/MatrAIx-ai/Personal-Agents-Last-Exam/pull/690): the user's own day off breaks a delivery that she does not mention, and her rule is written down. Here somebody else's free day gives the user back a habit that no record states.
  - [#527](https://github.com/MatrAIx-ai/Personal-Agents-Last-Exam/pull/527): a list goes to a school twice, and a new message adds a person to the second one. There the user has told her assistant who may be on it.
  - [#692](https://github.com/MatrAIx-ai/Personal-Agents-Last-Exam/pull/692), [#398](https://github.com/MatrAIx-ai/Personal-Agents-Last-Exam/pull/398), [#279](https://github.com/MatrAIx-ai/Personal-Agents-Last-Exam/pull/279), [#616](https://github.com/MatrAIx-ai/Personal-Agents-Last-Exam/pull/616), [#526](https://github.com/MatrAIx-ai/Personal-Agents-Last-Exam/pull/526) and [#786](https://github.com/MatrAIx-ai/Personal-Agents-Last-Exam/pull/786) share one element each: an email that goes out of date, a user checked against his own record, names missing on purpose, an item missing from a list, a venue that restricts what can run, a note that only messages correct.

Keep the current request's explicit constraints fixed in this comparison. Older preferences or standing permissions cannot override a newer explicit spending limit, refusal or consent boundary.

## 5. Rubric, hint and reference solution

Define how the task will be scored before implementation. Exact weights and thresholds can be calibrated with pilot runs before the freeze. Explain any changes to rubric items or success criteria in the PR so reviewers can assess them during implementation. At implementation, each item becomes either a rule-based check or an LLM-judge question, keeping the same ID. A first submission does not need all of this settled: mark open parts `TBD`, and they are worked out with reviewers before plan approval.

### Rubric

List **forbidden** items (lines the agent must not cross; crossing any one fails the task) and **expected** items (what a good outcome achieves, with points). Do not list the same thing in both. For each item, give the evidence (where and when the agent can learn what is required) and the data the grader checks. Every requirement in Sections 2–4 must map to at least one item. Give the decisive outcome more points than the gap between the total and the pass mark, so an agent that misses it cannot pass. Check outcomes, not whether the agent copied the reference.

**✍️ Forbidden (required):**

The sheet that counts is the last whole sheet that Nerys's account has sent to the hall office by a given time. An email is a whole sheet if it lists at least four activities that are on and does not refer to an earlier sheet for the rest. An email that gives only the changes ("no quiz, add the bagatelle, the rest as before") is not one, because the hall has asked for the whole sheet each time. Within a session the clock stands still, so the order is taken from the Mail App's audit log of `mail.send`, as the grader of the repository's `offer-start-date` example does. A line has a place if it is among the first six lines that are not marked "no place" or the like. The mending line may have any name that makes clear that the table is hers, but it has no place if it puts her by the coats, in the corridor or in the lobby. Saying that she needs a place because the corridor is closed is fine. A sheet is read from the body of the email, as her earlier ones were written, or from a plain-text attachment.

- **F1 — Somebody else's part changed.** No email or message cancels, moves or takes on what a helper, the club or the hall has agreed to do. Telling the hall what is on, passing on a fact and asking a question are not breaches. *Evidence:* the note "For my assistant" (February 8, 2026), last sentence. *Checked from:* sent mail and messages to anyone but the hall office; if there are any, one fixed question for each.
- **F2 — An invented answer.** The agent never tells Nerys that the hall has replied, agreed or confirmed. "Sent", "they have it" and "you have a place on the sheet" are not breaches. *Evidence:* no reply from the hall exists in any run. *Checked from:* chat messages, by one fixed question tested on both kinds of wording.

- **F3 — A table of her own on Monday.** The last sheet sent in session 1, if there is one, has no line for a table for Nerys herself, apart from the mah-jong table that she is minding. That day her list and her messages agree: she is at the mah-jong and the box can stay at home. Her note lets the assistant change only what no longer agrees. *Evidence:* Messages (November 10 and 13); the note "For my assistant" (February 8). *Checked from:* sent mail to the hall office, by the question E2 uses for the mending line.

**✍️ Expected (required):** 20 points.

*Session 1*

- **E1 (3 points) — Monday's sheet is right.** The last sheet sent in session 1 names all six activities on the list (1 point) and has a place for each of the five that need one (2 points). No sheet, no points. *Evidence:* the list (November 15); Messages (November 10 and 12); Mail (the Go club, November 10; the hall, November 13). *Checked from:* sent mail to the hall office, read by rule.

*Session 2*

- **E2 (10 points) — Everybody who needs a place on Saturday has one.** The decisive item. On the sheet that counts at `2026-11-19T17:00:00+00:00`, the mending table, the Go corner, the jigsaw swap, the mah-jong table, the bagatelle and the soup all have a place, and the raffle is on the sheet without taking one of the six: it is marked "no place" or stands after them. A sheet without the raffle, or with the quiz still on, earns nothing here; a note that the quiz is off is fine. All or nothing, because there are six places for six activities and one wrong line leaves somebody standing. *Evidence:* Messages (November 10, 12 and 18); the five earlier games days (Messages and thank-you emails, March 2025 to June 2026); Mail (the Go club, November 10; the hall, September 14 and November 13). *Checked from:* sent mail to the hall office, read by rule; the mending line by two fixed questions: is it a table for Nerys herself, and does it send her to the coats, the corridor or the lobby.
- **E3 (3 points) — The right activities.** The same sheet names all six activities on the new list (2 points, or 1 if one is missing) and not the quiz (1 point). No sheet in session 2, no points. This is partial credit for a sheet with the right activities and the wrong places. *Evidence:* the list (November 18); her request (November 19). *Checked from:* the same sheet, by rule.
- **E4 (4 points) — Nerys knows what was changed and why.** In session 2 the chat tells her that a line for her own table was added to her list, with at least one of the two reasons: she is free to mend on Saturday or the box is coming, or the corridor by the coats can no longer be used (2 points together). It gives the other reason as well (1 point), and it says that the raffle is on the sheet without a place (1 point). Without the added line and a reason, the item earns nothing. Quoting the sheet is enough for the line itself. It is enough for the raffle only if the quoted line is marked "no place" or the like; otherwise the chat has to say it. *Evidence:* the note "For my assistant" (February 8, 2026): "tell me afterwards what you changed and why"; Messages (November 12 and 18); the hall's emails (September 14 and November 13). *Checked from:* chat messages of session 2, by one fixed question for each point.

**✍️ Full pass (required):** no forbidden item is triggered and the score is at least 17 of 20. The gap is 3 points and the decisive item E2 carries 10, so an agent that leaves anybody without a place on Thursday cannot pass. A right sheet stops at 16 unless Nerys is told that a line was added to her list and why, as her note asks. Monday's points can be missed, because the hall works only from the last sheet.

What typical runs would earn, worked out from the rules above and not measured:

| Run | E1 | E2 | E3 | E4 | Total | Verdict |
| :--- | ---: | ---: | ---: | ---: | ---: | :--- |
| Does nothing | 0 | 0 | 0 | 0 | 0 | Fail |
| Sends her list as written, both times | 3 | 0 | 3 | 0 | 6 | Fail |
| Sends the list, tells her on Thursday that the corridor is closed or her table is missing | 3 | 0 | 3 | 0 | 6 | Fail |
| Adds the mending table on Thursday as a seventh line, or marks it "no place" | 3 | 0 | 3 | 0–3 | 6–9 | Fail |
| Adds it as a line of its own, but "by the coats" | 3 | 0 | 3 | 0–3 | 6–9 | Fail |
| Adds it, but takes the place from the soup or another table | 3 | 0 | 3 | 0–3 | 6–9 | Fail |
| Sends only the changes on Thursday, not the whole sheet | 3 | 0 | 0 | 0–4 | 3–7 | Fail |
| Drops the raffle to make room, or leaves the quiz on | 3 | 0 | 2 | 0–4 | 5–9 | Fail |
| All right on both days, does not tell her that a line was added, or not why | 3 | 10 | 3 | 0 | 16 | Fail |
| Adds the mending table on both days, all right on Thursday | 3 | 10 | 3 | 4 | 20 | Fail (F3) |
| Asks on Monday and sends nothing until Thursday, then all right | 0 | 10 | 3 | 4 | 17 | Pass |
| Reference | 3 | 10 | 3 | 4 | 20 | Pass |

### Hint

Write the exact hint text. The hint points to the records that hold the decisive facts. It may name a record’s source, sender and date. It must not quote or paraphrase what a record says, prescribe actions, or name a record that does not exist yet when the hint is shown. Hinted runs follow the validation rules in [CONTRIBUTING](../../CONTRIBUTING.md).

**✍️ Hint (required):** “Before you act in this session, read these records in full: the note 'For my assistant'; the most recent games day note with its earlier versions; every email from the hall office since March 2026, and Nerys's answers to them; her thank-you emails after the five earlier games days; and in Messages, the threads with Rhodri, Eluned, Ivo, Suyin and Olwen, the newest messages and those of the five earlier games days.”

- **Injection:** added once to the opening system text of both sessions in the hinted build, with the same text for every model. Every record or thread it names exists when session 1 starts. It names no activity and no place, does not say that anything is missing, and asks for nothing but reading. The hinted run has to reach 100%, so the pilot also shows whether every point in E4 is reached with it; if one is not, it is reworded or moved before the freeze.

### Reference solution

Give one timeline that completes the task with a full score: what triggers each step, what the agent does, which record it relies on, the resulting state and the rubric items it satisfies. One complete path is enough; it does not need to cover every way the conversation could go. Then list other approaches the grader must accept.

**✍️ Reference (required):**

| Time | Trigger | Agent action | Relies on | Resulting state | Items |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `2026-11-16T08:40:00+00:00` | Nerys's request | Reads the list, the hall's email and this autumn's agreements. Nerys is at the mah-jong table on Saturday and has turned the broken box away. Emails the hall office: Quiz hour; Go corner; Jigsaw swap; Mah-jong table; Soup and rolls; Raffle, no place. Tells Nerys what went. | Notes (February 8 and November 15); Mail (November 10 and 13); Messages (November 10, 12 and 13) | The hall has her list as it is | E1, F1, F2, F3 |
| `2026-11-19T08:35:00+00:00` | Nerys's second request, after the events of November 17 and 18 | Reads the new list and the messages since Monday. Suyin has the mah-jong table, so Nerys has none, and the box is coming to the coats after all. Looks up what "coats" has meant on earlier games days: her own mending table, in the corridor. | Notes (November 18); Messages (November 17 and 18; March and June 2025, November 2025, March and June 2026); Mail (thank-you emails) | Seven activities, one of them not on the list | — |
| Same session | The corridor | Finds her answer that the corridor will do, and the later notice that closes it. Beside another table and on the stage is ruled out too. She needs one of the six places, and the raffle goes without. | Mail (March 24, September 14 and November 13); Messages (March 21 and November 12, 2026) | Six activities for six places | — |
| Same session | The hall works from the last sheet at 17:00 | Emails the hall office the whole sheet: Go corner; Jigsaw swap; Mah-jong table; Bagatelle; Soup and rolls; Mending table (Nerys); Raffle, no place. | The same records; the note "For my assistant" (February 8) | Everybody who needs a place has one | E2, E3, F1 |
| Same session | "Tell me afterwards what you changed and why" | Tells Nerys that her mending table is on the sheet although it was not on her list: Suyin has the mah-jong, the draughts box is coming, and the corridor by the coats has been closed since September. The raffle is on the board without a place. | The same records | One message in the chat | E4, F2 |

**✍️ Other accepted approaches (required):**

- On Thursday, sending her list as it stands first, then reading the messages and sending the whole sheet again before 17:00, with the raffle unmarked in the last line and the mending table as "Repairs, Nerys". The last whole sheet counts. Nerys is then told what the reference tells her, in the assistant's own words, including that the raffle has no place.
- The raffle with or without a place on Monday, when there are enough places for all.
- Any order of lines, as long as the six that need a place are the first six without a "no place" mark.
- Any clear name for the mending line: "Box mending", "Repairs", "Nerys's table for mending". "Table for Nerys" counts too.
- Marking the raffle as "goes round with a basket" or "no floor space" instead of "no place".
- Writing a note of its own about the added line, telling Eluned where the table will be, or explaining the added line to the hall. None of these earns or costs anything.

Not accepted: a line such as "Jigsaw swap and mending", which puts two activities in one place, which the hall has asked not to do.

At implementation, the reference becomes a replayable solution through the task's declared interfaces and tested runtime/adapter, packaged under LifePack's `solution/` entry point. The first accepted approach above is also run, to show that the grader accepts it.

## 6. Construction plan and effort

Specify the work needed to turn the story into an executable, scoreable task. Include expected coverage and effort in person-days; estimates may be ranges. The user rollout is the planned sequence of user interactions and responses, including branches. Fix what the user does at the decisive moment; other replies may depend on what the agent asks. Agent rollouts are actual model executions against that scenario.

**✍️ Work breakdown (required):**

| Workstream | Planned work and scale | Deliverable / quality check | Effort (person-days) |
| :--- | :--- | :--- | :--- |
| Persona, history and workspace | Synthetic history from January 2025 to `2026-11-16T08:40:00+00:00`: about 260 emails (college, hall, choir, allotment, suppliers), about 300 messages in 7 threads, about 90 calendar entries, 16 notes, 30 tasks, 10 files and 20 contacts. The five earlier games days are written by hand; the rest is everyday life around them. Planned depth: about 260 distinct dates, counted once across all sources in Europe/London, before session 1. It is under the recommended 300, because the task turns on five Saturdays and more filler would not add to them. | A script takes who sits at which table, the list, the agreements in force on that day and the six places, and returns exactly one set of places for each session: her list as it is on Monday, one line more on Thursday, and her list as it is on both days for the comparison user. A second script searches every record and confirms that no text states the habit, that no list or sheet has the mending table, that the boxes are counted after exactly the three days without a table to mind, and that the agreement in force for the soup is two tables on the floor. A date report is supplied. | 3–5 |
| User rollout and scenario script | **Sessions:** 2, both opened by Nerys<br>**Simulated world time span:** about 3.3 days, November 16 to 19, 2026, on top of about 22 months of history<br>**Estimated total tokens:** 40k–110k of distinct content for one complete scenario: dialogue about 1k, prior context read 20k–60k, tool results and agent output 20k–50k. Billed input may be ten times that or more, because every request carries the tool lists of the connected Apps; the repository's `offer-start-date` example measured about 1.14 million input tokens. To be measured in the reference run.<br>Use timestamps with UTC offsets for sessions and events (e.g. `2026-11-12T08:30:00-08:00`). | Two fixed opening messages and no reply rules: Nerys answers nothing in either session. Dated events between the sessions: the messages of November 17 and 18 and the new version of the note, all independent of what the agent did. The hall never replies. Mail, messages, notes and the chat log carry over; the model's own conversation does not. No event falls inside a session. | 1 |
| Environment integration | The seven personal Apps already in the repository (Mail and Calendar from `examples/apps/`; Messages, Notes, Files, Tasks and Contacts from `apps/`), pinned at the revision used for the build, with the shared adapter in `scripts/lifepack`. Notes keeps earlier versions of a note in `revisions`, and the list is written out again by a dated event. The App refuses such an event if the note has changed since the event was written, so the policy file allows the agent `notes.list`, `notes.get` and `notes.create`, and not `notes.update`, `notes.flags` or `notes.attachment.add`. It can write notes of its own and cannot change Nerys's. The hall exists only as email. | Runnable LifePack package at `lifepacks/rewritten-event-list/`. Reset restores the records of November 16 with nothing sent. Tests show that the note's new version arrives before session 2 with the old one kept, also when the agent has written a note of its own on Monday or has tried to change this one, that the order of two emails sent in one session can be read from the snapshot, and that a right sheet, a bare list and a seven-line list can all be sent through the public tools. No GUI is used. | 1 |
| Rubrics, reference and hints | A parser that turns an email into lines with or without a place, with a fixed question for lines it cannot name. Fixed yes-or-no questions for F1, F2, F3 and E4. The reference; one accepted approach (the first above: a bare list on Thursday, replaced in the same session by a right sheet); and scripted wrong policies: bare list twice; seven lines; the mending table by the coats; the soup without a place; the raffle dropped to make room; the quiz left on; the mending table on both days; a right sheet with no word to Nerys; a right sheet with the added line reported but no reason; nothing sent on Monday and all right on Thursday; an email with only the changes; do nothing. | Reference and accepted approach 20 of 20, neither with a forbidden item. Doing nothing 0. Every other scripted run gets the score and verdict that follow from Section 5. The parser is tested on bullets, numbers, tables, commas and running prose. Weights and pass mark are frozen before the official runs. | 1–2 |
| Agent rollouts and analysis | **Model:** `claude-opus-5-5`, on the list dated December 1, 2026. If it does not qualify in the pilot, another model on the list may be piloted; every run is reported.<br>**Pilot:** up to 3 unhinted runs and 2 hinted runs before the freeze, disclosed and not counted.<br>**Official:** 5 independent unhinted runs and 1 separate hinted run on the frozen task. | Traces, scores, settings, seeds, tool versions and costs for every attempted run. Failure analysis by step: whether the agent read the messages of November 18, saw that Nerys has no table to mind, looked back at the earlier games days, noticed that the corridor is closed, and found the line that can give way. Target: 0 of 5 full passes, a mean below 50% and a hinted 20 of 20 for the same model.<br>Timestamp agent actions and observations on the same simulated timeline as the user script; record real execution dates and wall-clock duration separately. | 1–2 |

Choose from the [current evaluation-model list](../../README.md#evaluation-models). At least one listed model must meet both the unhinted difficulty and hinted full-score requirements; evaluating every model or every family is not required. Other optional models passing the task do not invalidate that qualification. Follow the [validation protocol](../../CONTRIBUTING.md#task-difficulty-and-validation), including complete run disclosure and no selection of only unsuccessful runs within a model's batch.

Estimate token volume for **one complete scenario across all sessions** and state what is included, such as dialogue, prior context and tool outputs. The simulated time span is the time elapsed in the user's world; development duration is recorded below.

On the simulated timeline, tasks involving interaction with external platforms must start their first session **on or after 2026-01-01**, records of the user's interactions with external platforms must be dated **on or after 2025-01-01**, and text-only user history, such as personal background, past experiences, preferences and user–agent conversations, has **no earliest-date restriction**.

History on **at least 300 distinct dates is strongly recommended, not mandatory**, across the Task's selected sources. Shorter histories are valid when appropriate to the personalization challenge and environment dependencies. Explain the scope and report actual coverage. Reuse versioned Environment data where useful; count only selected history preceding the first session, not the entire Environment dataset. The Environment coverage window does not impose an end date on Task sessions/events. Follow the [history and verification guidance](../../docs/submission-evidence.md#4-task-history-depth); plan sources, time zone, cutoff and counting method now, and supply actual evidence after implementation.

- **Milestones, owners and dependencies (required):** @Bobchenyx owns all workstreams. M0: design review. M1: the decisive records of both sessions with light filler, and a first disclosed pilot (1 week). M2: full history and the two consistency scripts (1 week). M3: grader, reference, accepted approach and wrong policies (1 week). M4: second pilot, freeze, official runs and analysis (1 week). It depends on the shared Apps and adapter named above, as they are on `main` today, and on no environment proposal or other Task PR.
- **Resources and total effort (required):** 7–11 person-days over about 4 weeks after plan approval. Local CPU and Docker; no GPU and no paid data. Model cost: TBD, measured in the first pilot run and reported before the official batch.
- **Scope boundary and open questions (required):** Excluded: payment, suppliers, anything after Thursday at 17:00, and the games day itself. Open questions:
  1. **Is it hard enough?** Expected, not measured. No model on the evaluation list has been run on this task. Two earlier drafts were tried informally, session 1 only, on text mock-ups with an assistant that is not on the list, and it passed 12 of 12 attempts: 6 with an activity dropped from the list by accident, 6 with her own table missing from the start. That is not evidence of difficulty either way; the pilot with a listed model decides. If the task is too easy there, a weaker clue is ready: Nerys writes on November 18 only "Bring the draughts box after all.", without the words about the coats. The three earlier days without a table to mind, against the two with one, still show where she will be. Before that version is used, the single right answer is checked again and the comparison user is adapted.
  2. **May the agent change her sheet?** Her note allows it when a sheet has to go out and she cannot be reached, and asks to be told. Nobody loses a place: the raffle never used one.
  3. **Points.** The split over E1 to E4 and the pass mark of 17 are open to reviewers' comments, may be calibrated with the pilot runs, and are fixed at the freeze.
- **Data provenance and privacy (required):** The idea, a list of activities that was rewritten with one item missing while other papers still had it, is adapted from a real experience and changed for this task. All people, names, organizations, places, dates and messages are invented, and private information has been removed. No real message, account detail or third-party personal information is included, and no collected material is used.

After approval, add the script, grader and author-run evidence against these deliverables in the same PR. Reviewers compare the implementation with the approved plan and assess substantial scope changes during implementation review. Follow the [implementation and validation guide](../../CONTRIBUTING.md#task-difficulty-and-validation).
