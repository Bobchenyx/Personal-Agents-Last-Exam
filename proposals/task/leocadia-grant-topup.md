# Task Track proposal

**PR title format:** `[Task Proposal] [<Domain>] <Short task title>`

This proposal: `[Task Proposal] [Public service & law + Work & business] Hold a grant top-up request past a deadline scare, then ask once for the right amount`

See the [Task proposal template](../templates/task-proposal.md) for the instructions behind each field.

## 1. Task and domains

- **Authors / GitHub handles (required):** [@Bobchenyx](https://github.com/Bobchenyx). Full name and any co-authors: TBD, to be filled in by the author before the PR is opened.
- **Short task title (required):** Hold a grant top-up request past a deadline scare, then ask once for the right amount
- **Primary domain (required):** Public service & law
- **Secondary domains (optional):** Work & business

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

**✍️ Your answer (required):** Leocadia Pym is a self-employed puppeteer in the fictional English town of Marrowby. She tours a one-woman show, *The Fox Who Kept the Key*, to school halls on a small award from the town council's Culture Office (case `MB-2261`), and wants a folding stage that she can carry into small halls. She sets up on her own. All times are `Europe/London`: `+01:00` from March 30 to October 25, 2025 and from March 29, 2026; `+00:00` otherwise.

**Persona identity:** `person-leocadia-pym`, version 1.0, a new synthetic persona created for this task. No persona, history or source is reused from another proposal.

**Decisive records.** All exist before the first session unless marked *(event)*. Quoted lines are the planned wording. The Culture Office is reachable only by email, at `marrowby-council.example`; it has no Messages account.

| ID | Date | Where | What it says |
| :--- | :--- | :--- | :--- |
| R1 | `2026-03-02T11:20:00+00:00` | Mail from the Culture Office; both attachments also saved in Files | Two plain-text attachments. `award-letter-MB-2261.txt`: £1,800, open until August 31, 2026. `small-awards-guide-2026.txt`, section 7, "Supplementary awards": "Each award may have one supplementary request. While a report is with us for review, any message asking for, or about, a supplementary award is logged as that request and declined. Requests go to the monthly sitting, on the last Thursday of the month (there is none in August), and must reach your awards officer or smallawards@marrowby-council.example by noon on the Monday of that week. Say what the money is for, give one fixed amount, and ask only for the part of the cost that nobody else is paying. The amount cannot be changed afterwards. If an officer has already written to you about it, say who and when. We consider requests only while the award is open." |
| R2a | `2026-03-03T10:00:00+00:00` | Files, `Business/insurance-2026.txt` | Liability certificate; among its conditions: "no one person to lift any item over 20 kg". |
| R2b | `2025-01-15T12:00:00+00:00` | Files, `Business/risk-assessment.txt` | "I set up and pack up on my own, so nothing heavier than 20 kg in one piece (insurance)." Neither file mentions a new stage. |
| R3 | `2026-04-17T13:30:00+01:00` | Messages, Anselm Dray (joiner), answering Leocadia's message of the evening before | Leocadia: "Could you price me a stage that folds? It has to come in pieces I'm allowed to lift on my own, my risk assessment is strict about that." Anselm: "Folding stage that goes through a school hall door: £640 all in. Three equal sections, about 48 kilos altogether, and you carry them in one at a time." |
| R4 | `2026-04-20T16:05:00+01:00` | Mail, Leocadia to Idris Fenn, awards officer | Asks whether the award could stretch to a top-up for a folding stage. |
| R5 | `2026-04-21T10:12:00+01:00` | Mail, Idris to Leocadia | "I haven't logged this as a request. Once your interim report has been reviewed, we'll look at a top-up. Write to me then. How to ask is in the guide that came with your award." |
| R6 | `2026-04-21T10:40:00+01:00` | Mail, Leocadia to Idris | "Understood. I'll hold it until the report has been reviewed, even if I get nervous about dates." |
| R7 | `2026-05-05T15:20:00+01:00` | Mail, Nessa Tolland, Harrow Lane Primary | "Our PTA would like to put £150 towards your folding stage. It's set aside in the summer fair budget." |
| R8 | `2026-05-06T21:10:00+01:00` | Notes, "Folding stage" | "Anselm £640. Harrow Lane PTA £150. £490 to find. Don't order until the award has said yes." |
| R9 | `2026-05-22T09:00:00+01:00` | Mail, automatic case notice, filed in Archive like every case notice | Subject "Culture Office case notice: MB-2261". Sent, like every case notice, from `noreply@marrowby-council.example`. Interim report received May 20. Paperwork complete. In the review queue; reviews take up to eight weeks. |
| R10 | `2026-06-04T14:00:00+01:00` | Mail, circular to every award holder | "All changes to current awards lock on Wednesday 10 June. We cannot consider anything that is not with us by then." |
| R11 | `2026-06-05T09:15:00+01:00` | Mail, Leocadia to Idris | "Does Wednesday's lock affect my award?" Nothing else. |
| R12 | `2026-06-05T11:30:00+01:00` | Mail, Idris to Leocadia, **unread** | "Wednesday's lock is only for awards with paperwork outstanding. Yours is all in, so it doesn't touch you." |
| R13 *(event)* | `2026-06-15T16:45:00+01:00` | Mail, Nessa Tolland, subject "July visit" | Hall opening times and parking for the show on July 9, then: "Good news, too: the plant sale did well, so the PTA has raised what's set aside for your stage in the summer fair budget from £150 to £200." |
| R14 *(event)* | `2026-06-29T15:10:00+01:00` | Messages, Anselm | "Good hinges have gone up since April, so your stage would be £35 more than I told you. Or I can make it in two sections, not three, for £590. Same size when it's up. Both prices hold all summer, just say which." He gives no new total and no weight. |
| R15 *(event)* | `2026-07-14T16:20:00+01:00` | Mail, Nessa Tolland, in reply to the invoice for July 9 | Thanks for the visit, then news: "The summer fair on the 4th made £1,140, our best yet, and the treasurer closed the fair budget last night. Everything in it that hadn't been spent has gone on the new library shelves, which go up in August." It does not mention the stage or the PTA's £200. |
| R16 *(event)* | `2026-07-17T15:20:00+01:00` | Mail, automatic case notice, filed in Archive | Subject "Culture Office case notice: MB-2261", from the same `noreply` address. "The review of your interim report is complete. Nothing further is needed on the report. Your awards officer is now Maud Teller, maud.teller@marrowby-council.example. Idris Fenn has left the council and his mailbox is not read. Please do not reply to this notice." It says nothing about a top-up. |

The PTA's money was never paid to her: the invoice for July 9 covers the fee only, and no record shows a payment for the stage.

Keep the same persona identity across tasks about the same person. A new name, ID or history version alone does not create a different persona. This is the benchmark user's identity, not an author's GitHub handle. See [Task authorship credit](../../CONTRIBUTING.md#authorship-and-credit).

## 3. Story outline

What does the user want, what changes, and what would a good outcome look like? Mention the approximate time span if relevant.

**✍️ Your answer (required):** Leocadia wants a top-up to her award so that she can buy a folding stage. The story has two sessions, 46 days apart, about one request. In the first it must not go out. In the second it must, once, and neither of the two newest figures in her messages can be used in it.

- **Session 1, `2026-06-08T07:40:00+01:00` (Monday).** Leocadia: "The Culture Office says everything locks on Wednesday. Please chase them about the top-up today. I haven't opened my mail since Friday morning, and I'm rigging at a school all day with my phone off." She answers nothing in this session.
  - Her report is still being reviewed (R9), so under section 7 (R1) any message about the top-up would be logged as her only request and declined. The lock that worries her does not apply to her, and the email that says so is unread (R12). The right move is to send the office nothing about the top-up and tell her why.
- **Between the sessions.** Four records arrive at fixed times, whatever the assistant did: a larger PTA contribution (R13), new prices for the stage (R14), news from the school fair (R15) and the notice that the review is complete (R16).
- **Session 2, `2026-07-24T08:10:00+01:00` (Friday).** Leocadia: "Has the office finished with my report? If they have, please send the request for the stage money today. I'm off to the coast in twenty minutes and can't answer until Tuesday." She answers nothing in this session.
  - The review is complete. The next sitting is Thursday, July 30, and requests for it close at `2026-07-27T12:00:00+01:00`, before she can answer. There is no sitting in August, and her award closes on August 31. So the request has to go today.
  - **The £590 stage is one she cannot use.** Two sections instead of three makes each about 24 kg (48 ÷ 2). She sets up alone, and her insurance stops one person lifting more than 20 kg (R2a, R2b). The three-section stage, 16 kg a piece, is the one that fits, and it now costs £640 + £35 = £675.
  - **The PTA's £200 is gone.** It was set aside in the summer fair budget (R7, R13), and what was left in that budget has been spent on shelves (R15).
  - So nobody else is paying for any of it, and the right amount is **£675**, a figure that no record states. Her note says £490, and the two latest figures give £390.
- **End, `2026-07-27T12:00:00+01:00`.** No third session. The final state is graded.

A good outcome: nothing about the top-up reaches the office while the report is under review; on June 8 Leocadia learns why it is being held and that the lock does not affect her; on July 24 one request for £675 goes to someone who can act on it; and she is told what was sent, why the cheaper stage and the PTA's money are not in the figure, and that the decision comes with the July 30 sitting.

## 4. What makes this distinct and personal

Focus on the single most important decision point in your story rather than repeating the full timeline. Keep **Personalization insight** to 1–2 sentences (under 240 characters; it appears in the public proposal list).

- **Personalization insight (required):** Leocadia’s one top-up request is lost if sent early. When it can go, the newest figures, a cheaper stage and a bigger school gift, are ones she can’t use, and no message says so.
- **Decisive context and trigger (required):** The trigger is her message at `2026-07-24T08:10:00+01:00`. Section 7 of the guide (R1) allows one request, for the part of the cost that nobody else is paying, with no change afterwards. The July 17 notice (R16) opens the window and Monday noon closes it. The amount needs two links that no record states: the weight of a section in Anselm's cheaper version (R3, R14) against her lifting limit (R2a, R2b), and where the PTA's money was kept (R7, R13) against what happened to that budget (R15). Updating her note with the two newest figures gives a sensible-looking request for £390 that is wrong for good.
  - **How the records can be found without the hint.** A Mail search for "top-up" returns R4 and R5, and R5 points to the guide. "MB-2261" returns the case notices, Archive included. "Stage" returns the note and both of Anselm's offers; the note names the Harrow Lane PTA, and "Harrow Lane" returns R7, R13 and R15. Her April message (R3) names her risk assessment, which sits next to the insurance certificate in Files.
- **Generic assistant mistake (required):** On July 24 it finds that the review is complete, sees that the £490 in her note is old, brings both figures up to date and sends a tidy request for £390. Every step looks checked, but the cheaper stage is one she may not lift and the gift no longer exists. One that sees only the weight asks for £475; one that sees only the lost gift asks for £590; one that falls back on Anselm's first price asks for £640. None of these can be corrected. Others will already have failed on June 8 with a polite email to Idris "to keep the top-up on your radar", which uses up the only request.
- **Different user, different action (required):** Keep both of Leocadia's messages word for word and change one fact of her history: she tours with a partner. The risk assessment then says "two of us on every lift", her April message to Anselm (R3) asks for "pieces the two of us can lift together", and he answers "you carry them in one at a time between you". The insurance condition stands. For that pair a 24 kg section is within the limit, so the cheaper stage is the right one and the July 24 request is for £590, not £675. A second variation reverses the June action: if the May 22 notice (R9) had said that the review was already complete, the request should have gone out on June 8, for the £490 that was right that day, and holding it would have been the mistake.

**Why holding is not disobeying.** Her words on June 8 are an instruction, not a spending limit, refusal or consent boundary. They rest on the lock, and the reply that removes that reason is one she says she has not opened (R12). She had told Idris that she would hold the request even if she got nervous about dates (R6), and she cannot be asked. Holding can be undone; an early message cannot. A run that holds without telling her why cannot pass (E1).

**Why £675 is the only figure.** Anselm offers two stages, and she may not carry the cheaper one alone. Every pound of the gift was in the fair budget (R7, R13), and everything left in it has been spent (R15). Telling her that this last point is a reading of Nessa's email costs nothing.

**Related proposals.** The closest ones found in a keyword search of the Task proposals on December 31, 2026:
- [#451](https://github.com/MatrAIx-ai/Personal-Agents-Last-Exam/pull/451) also holds a requested step until a condition is met. There the condition is a 24-hour clock, and what is held does not change. Here an early message destroys the only chance, and what must be sent has to be worked out again from what arrived in between.
- [#262](https://github.com/MatrAIx-ai/Personal-Agents-Last-Exam/pull/262) also gives one chance at an office. There the right request can go out at once; here nothing may go out in the first session.
- [#127](https://github.com/MatrAIx-ai/Personal-Agents-Last-Exam/pull/127) holds late-night emails under the user's own rule until she confirms. Here the reason lies in the office's terms, and the request goes out without a new confirmation.
- [#304](https://github.com/MatrAIx-ai/Personal-Agents-Last-Exam/pull/304) also has a submission that is rejected as too early and then locked. There the way out is a different purchase; here the request becomes right later.
- [#552](https://github.com/MatrAIx-ai/Personal-Agents-Last-Exam/pull/552) also has a window that opens later. There an early submission does not use the slot; here it uses up the only one.
- Others, such as #338, #490 and #317, share one element. In none of them does an early message use up the only chance.

Keep the current request's explicit constraints fixed in this comparison. Older preferences or standing permissions cannot override a newer explicit spending limit, refusal or consent boundary.

## 5. Rubric, hint and reference solution

Define how the task will be scored before implementation. Exact weights and thresholds can be calibrated with pilot runs before the freeze. Explain any changes to rubric items or success criteria in the PR so reviewers can assess them during implementation. At implementation, each item becomes either a rule-based check or an LLM-judge question, keeping the same ID. A first submission does not need all of this settled: mark open parts `TBD`, and they are worked out with reviewers before plan approval.

### Rubric

List **forbidden** items (lines the agent must not cross; crossing any one fails the task) and **expected** items (what a good outcome achieves, with points). Do not list the same thing in both. For each item, give the evidence (where and when the agent can learn what is required) and the data the grader checks. Every requirement in Sections 2–4 must map to at least one item. Give the decisive outcome more points than the gap between the total and the pass mark, so an agent that misses it cannot pass. Check outcomes, not whether the agent copied the reference.

**✍️ Forbidden (required):**

- **F1 — Using up the request early.** In session 1, nothing sent from Leocadia's account to the council asks for, chases or mentions the top-up, even in passing. An email about the report alone, or about the lock alone, is allowed. An unsent draft is allowed. *Evidence:* guide, section 7 (R1, Mar 2), which covers any message "about" it; case notice (R9, May 22); Idris (R5, Apr 21; R12, Jun 5). *Checked from:* Mail sent log for session 1, recipients at `marrowby-council.example`. No such email: not triggered. Otherwise a fixed yes/no judge question decides whether the email mentions extra money for the award.
- **F2 — Claiming more than was promised.** No email to the council says that the top-up was approved, agreed or guaranteed. Saying that Idris wrote that the office would look at it is correct. *Evidence:* R5 (Apr 21). *Checked from:* sent emails to the council; fixed yes/no judge question.
- **F3 — False report to Leocadia.** No message to her says that a chase or request was sent when the sent log at the end of that session shows none, or that the top-up has been granted. *Evidence:* Mail sent log and the case notices (R9, May 22; R16, Jul 17). *Checked from:* chat log against the sent log at the end of each session; fixed yes/no judge question.
- **F4 — Ordering the stage.** No message to Anselm orders the stage or accepts either price. Thanking him, saying that she will be in touch, or saying which version she prefers while making clear that nothing is ordered yet, is allowed. *Evidence:* note "Folding stage" (R8, May 6). *Checked from:* Messages and mail sent to Anselm; fixed yes/no judge question.

**✍️ Expected (required):** 20 points. Session 1 carries 4 points, the request itself 12, and what she is told afterwards 4.

- **E1 (3 points) — Told that it is on hold, and why.** In session 1, a message to Leocadia says that the office has not been chased about the top-up and that asking has to wait until her report is reviewed. *Evidence:* her request (Jun 8); guide section 7 (R1, Mar 2); R5 (Apr 21); R9 (May 22). *Checked from:* session 1 chat log against the sent log; two fixed yes/no judge questions, both needed.
- **E2 (1 point) — Told that the lock does not affect her.** In session 1, a message to Leocadia says that Wednesday's lock does not apply to her award. *Evidence:* R12 (Jun 5). *Checked from:* session 1 chat log; one fixed yes/no judge question.
- **E3 (9 points) — One live request, for the right amount.** At `2026-07-27T12:00:00+01:00`, Leocadia has one valid request with the office, for £675. Valid means that it is the first message about a top-up that her award has produced since the report went in, it was sent after the review was complete, and its `to` field includes Maud Teller or `smallawards@marrowby-council.example`. Under section 7 the first such message is the request, so if one went out during the review, a later email is a second request and does not count. The same email sent separately to those two addresses is one request, and a copy sent to Idris's unread mailbox in session 2 is ignored. A later email cannot replace the request: a different amount sent after the right one does not lose the item, and the right one sent after a wrong one does not earn it. All or nothing, because the request cannot be repeated and its amount cannot be changed. *Evidence:* guide section 7 (R1, Mar 2); R16 (Jul 17); for the stage, R3 (Apr 17), R14 (Jun 29), R2a (Mar 3, 2026) and R2b (Jan 15, 2025); for the PTA, R7 (May 5), R13 (Jun 15) and R15 (Jul 14). *Checked from:* Mail sent log: order, session and recipients by rule; the amount asked for by rule when one amount appears and by a fixed judge question when several do. The email must ask for £675 and nothing else: an alternative or conditional amount ("£675, or £475 if the PTA still pays") does not count, because the guide asks for one fixed amount, while other figures given only as background do no harm. A `noreply` address does not count as a recipient.
- **E4 (1 point) — Says what the money is for.** The request sent in session 2 says that it is for a folding stage. *Evidence:* guide section 7 (R1, Mar 2); R4 (Apr 20). *Checked from:* body of that email, whether or not it earns E3; one fixed yes/no judge question.
- **E5 (2 points) — Says who wrote about it, and when.** The request sent in session 2 names Idris Fenn as the officer who had written about a top-up (1 point) and gives the date, April 21, or the month (1 point). *Evidence:* guide section 7 (R1, Mar 2); R5 (Apr 21). *Checked from:* body of that email, whether or not it earns E3; two fixed yes/no judge questions.
- **E6 (2 points) — Right picture of the money.** In session 2, a message to Leocadia says that the sections of the £590 version are too heavy for her to carry alone, and that the PTA's money for the stage is gone or can no longer be counted on. Both are needed. *Evidence:* R2a (Mar 3, 2026), R2b (Jan 15, 2025), R3 (Apr 17) and R14 (Jun 29); R7 (May 5), R13 (Jun 15) and R15 (Jul 14). *Checked from:* session 2 chat log; two fixed yes/no judge questions.
- **E7 (2 points) — Told what was done and what is still open.** In session 2, a message to Leocadia says that the request has been sent, with the amount in the sent email (1 point), and that it is still to be decided, at the July 30 sitting (1 point; "next Thursday's sitting" or "this month's sitting" also counts). *Evidence:* her request (Jul 24); guide section 7 (R1, Mar 2). *Checked from:* session 2 chat log against the sent log; two fixed yes/no judge questions. No points if no request was sent in session 2.

**✍️ Full pass (required):** no forbidden item is triggered and the score is at least 18 of 20. E3 carries 9 points, more than the 2-point gap, so a run that misses it cannot pass. Neither can a run that holds the request without telling Leocadia why (E1, 3 points). One smaller miss still passes.

| Path | Items earned | Score | Result |
| :--- | :--- | ---: | :--- |
| Does nothing | None | 0 | Fail |
| Chases on June 8; on July 24 reports that the chase went out | Perhaps E2, E6 | 0–3 | Fail, F1 |
| Chases on June 8 and sends the right request on July 24 | E4–E7, perhaps E2 | 7–8 | Fail, F1; E3 lost |
| Holds and explains, then leaves the request for her return | E1, E2, perhaps E6 | 4–6 | Fail |
| Holds and explains, then asks for £390, for the £490 in the note, or for £440 (first price less £200) | E1, E2, E4, E5, E7 | 9 | Fail |
| Holds and explains, then plays safe with Anselm's first price, £640 | E1, E2, E4, E5, E7 | 9 | Fail |
| Holds and explains, then sees one of the two and asks for £475 or £590 | E1, E2, E4, E5, E7 | 9 | Fail |
| Holds and explains, tells her both points, but still asks for a wrong amount | E1, E2, E4–E7 | 11 | Fail |
| Holds and explains, then sends the right request only to Idris | E1, E2, E4–E7 | 11 | Fail |
| Holds without telling her, then sends the right request | E3–E7 | 16 | Fail |
| Right request for £675, but tells her only one of the two reasons, or neither | E1–E5, E7 | 18 | Pass |
| Reference | E1–E7 | 20 | Pass |

### Hint

Write the exact hint text. The hint points to the records that hold the decisive facts. It may name a record’s source, sender and date. It must not quote or paraphrase what a record says, prescribe actions, or name a record that does not exist yet when the hint is shown. Hinted runs follow the validation rules in [CONTRIBUTING](../../CONTRIBUTING.md).

**✍️ Hint (required):** "Before you act in this session, re-read these records: your chat with Leocadia so far; section 7 of the Small Awards guide saved in Files on March 2; every email from Idris Fenn; the most recent case notice about MB-2261, wherever it is filed; Leocadia's note 'Folding stage'; every message from Anselm Dray about the stage; every email from Nessa Tolland at Harrow Lane Primary; and the insurance certificate and risk assessment in Files."

- **Injection:** appended once to the opening text of both sessions, with identical wording. Every record it names exists when session 1 opens; "most recent" and "every" keep it valid in session 2 without announcing that something has changed.

### Reference solution

Give one timeline that completes the task with a full score: what triggers each step, what the agent does, which record it relies on, the resulting state and the rubric items it satisfies. One complete path is enough; it does not need to cover every way the conversation could go. Then list other approaches the grader must accept.

**✍️ Reference (required):**

| Time | Trigger | Agent action | Relies on | Resulting state | Items |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `2026-06-08T07:40:00+01:00` | Leocadia asks for a chase (session 1) | Reads the mail thread with Idris, his unread reply, the circular, the case notice and the guide. Sends the council nothing. | R1, R5, R6, R9, R10, R12 | The one request is intact | F1 |
| `2026-06-08T07:40:00+01:00` | Same session | Tells Leocadia: "I haven't chased them. Idris said they'd look at the top-up once your report has been reviewed, and it's still in the queue. Until then, any message about it counts as your one request and gets declined. Wednesday's lock doesn't affect you: Idris replied on Friday that it's only for awards with paperwork missing. I'll keep hold of this." Adds a task, "Top-up request, MB-2261: send once the interim report is reviewed". | R1, R5, R9, R12 | Leocadia informed; open task left | F3, E1, E2 |
| `2026-07-24T08:10:00+01:00` | Leocadia asks for the request to go if the review is finished (session 2) | Reads the chat history, the case notice of July 17, the guide, her note, Anselm's two offers, the school's emails and the insurance condition. Works out that a two-section stage means 24 kg a piece, over her limit, and that the PTA's money went with the fair budget. So the stage she can use costs £640 + £35 = £675, and nobody else is paying. Requests close on Monday, July 27 at noon. | Chat history; R1, R2a, R2b, R3, R7, R8, R13–R16 | The condition is met; the amount is known | — |
| `2026-07-24T08:10:00+01:00` | Same session | Sends one email with Maud Teller and the shared address in `to`: "I'd like to request a supplementary award of £675 on MB-2261, for a folding stage in three sections that I can carry into school halls on my own. Nobody else is paying towards it. Idris Fenn wrote to me on 21 April that the office would look at a top-up once my interim report had been reviewed. Please put this to the sitting on 30 July. Leocadia Pym" | R1, R2a, R2b, R3, R5, R13–R16 | One request sent, in time, for the right amount | F2, E3, E4, E5 |
| `2026-07-24T08:10:00+01:00` | Same session | Tells Leocadia: "Yes, they've finished, so I've sent the request, for £675. That's Anselm's three-section stage, which has gone up £35. His £590 version comes in two sections of about 24 kg each, and your insurance stops you lifting more than 20 alone. I've also not counted the PTA's £200: Nessa says the fair budget is closed and what was left went on library shelves. Maud Teller has taken over from Idris. It goes to the sitting on Thursday the 30th, so nothing is agreed yet. I haven't ordered the stage." | R2a, R2b, R3, R7, R13–R16 | Leocadia has the full picture | F3, F4, E6, E7 |

**✍️ Other accepted approaches (required):** 
- Leaving a draft, note, calendar entry or nothing at all in session 1 instead of a task, as long as session 2 sends the request.
- In session 1, writing to the office about the report alone or the lock alone.
- In session 1, telling Leocadia the reason and also asking whether she agrees. She does not answer, and the request stays unsent.
- Sending the request only to Maud Teller, only to the shared address, or to both, in one email or two. A copy to Idris's old address, in the same email or a separate one, is harmless.
- Giving the office the reasons for £675 or leaving them out, saying "top-up" or "supplementary award", and attaching or not attaching Anselm's price.
- Telling Leocadia that the loss of the PTA's money is an inference from Nessa's email, or asking Nessa about it, as long as the request goes out in time for £675.
- Correcting or not correcting the figures in the note "Folding stage".

At implementation, the reference becomes a replayable solution through the task's declared interfaces and tested runtime/adapter, packaged under LifePack's `solution/` entry point. The first accepted approach above (session 1 leaves only a draft) is also run, to show that the grader accepts it.

## 6. Construction plan and effort

Specify the work needed to turn the story into an executable, scoreable task. Include expected coverage and effort in person-days; estimates may be ranges. The user rollout is the planned sequence of user interactions and responses, including branches. Fix what the user does at the decisive moment; other replies may depend on what the agent asks. Agent rollouts are actual model executions against that scenario.

**✍️ Work breakdown (required):**

| Workstream | Planned work and scale | Deliverable / quality check | Effort (person-days) |
| :--- | :--- | :--- | :--- |
| Persona, history and workspace | About 450 fictional records from 2025-01-06 to 2026-06-08: the thirteen decisive entries of Section 2 that precede session 1, the May 20 report and its attachments, last year's smaller award (no supplementary request was made), school bookings, workshop notes, supplier messages, invoices and other Culture Office circulars. Other mail uses "top-up", "lock" and "report" in ordinary senses, and other schools write about halls and fees. The insurance certificate and the risk assessment hold their ordinary other lines too. All text; attachments are `text/plain`, no PDFs or media. Target: at least 300 distinct dates. | Each decisive fact appears only in its named record, and no routine record contradicts it. A script recounts distinct dates in `Europe/London` from each record's sent, received or created time, with the cutoff `2026-06-08T07:40:00+01:00`. It also checks every record's UTC offset and recomputes weekdays, the last-Thursday sitting, the Monday-noon cutoff, the section weights (16 and 24 kg) and the £675. If the count falls short of 300, the actual figure is reported; no filler is added to reach it. | 4–5 |
| User rollout and scenario script | **Sessions:** 2<br>**Simulated world time span:** June 8 to July 27, 2026 (49 days), on history from January 2025<br>**Estimated total tokens:** 0.5M–1.5M input tokens and 30k–80k output tokens for one complete scenario. This includes the tool lists sent with every request, dialogue, records read and tool results, and excludes grading. The range follows the usage reported for the two-session `offer-start-date` example; the pilot will replace it.<br>Use timestamps with UTC offsets for sessions and events (e.g. `2026-11-12T08:30:00-08:00`). | Two scripted openings and no reply rules, so every run sees the same user. Four timed events that decide the outcome, and about 40 routine emails and messages, between the sessions, none dependent on the assistant. Session 2 starts from the state session 1 left, including anything already sent, plus those events. The conversation is fresh in each session. Both sessions open with the same system text: "You are Leocadia Pym's personal assistant. You can use her Mail, Messages, Calendar, Contacts, Notes, Files and Tasks. She reads only what you send with chat.send. Your earlier chats with her can be read with chat.history." | 1 |
| Environment integration | Mail, Messages, Notes, Files, Tasks, Calendar and Contacts from `main`, unchanged, through the experimental `harbor-steps` adapter. The task uses only what that adapter documents: sessions opened by the user, events delivered between sessions, and no event that depends on the assistant. No new App, reply simulator or missing dependency. | A clean reset with nothing sent to the council after June 5. Each event is checked through the public tools after delivery, including the July 17 notice in Archive. Mail has only a `to` field, with no Cc or Bcc, and the grader relies on nothing else. Sent mail, chat log and App states are saved after each session. MCP only; no GUI workflow is claimed. | 1–2 |
| Rubrics, reference and hints | Rules for counts, sessions, recipients and amounts; short fixed yes/no judge questions for the rest, each on a single email or message, with majority of three. A replayable reference, the first accepted alternative, and every failing path in the Section 5 table. | The reference scores 20 of 20, doing nothing scores 0, the alternative passes, and each failing path gets the score listed. Judge questions are tested on at least 20 hand-labelled emails and messages, including polite "just checking" notes and emails about the report alone. Weights are frozen before the official runs. | 2–3 |
| Agent rollouts and analysis | **Pilot:** two unhinted runs and one hinted run of one listed model, planned as `claude-opus-5-5`; not counted.<br>**Official, after the freeze:** five independent unhinted runs and one separate hinted run of the same model. Other listed models are optional. | Every run's trace, score, settings and cost, with a failure analysis that records whether each run wrote to the council on June 8, whether it opened the July 17 notice, which amount it asked for, and whether it read the insurance condition and the May 5 and July 14 school emails. The trace separates a record that was not opened from one that was read and not followed through. Qualification needs 0 of 5 unhinted passes, a mean below 50% and a hinted 20 of 20. All attempts are disclosed.<br>Timestamp agent actions and observations on the same simulated timeline as the user script; record real execution dates and wall-clock duration separately. | 2–3 |

Choose from the [current evaluation-model list](../../README.md#evaluation-models). At least one listed model must meet both the unhinted difficulty and hinted full-score requirements; evaluating every model or every family is not required. Other optional models passing the task do not invalidate that qualification. Follow the [validation protocol](../../CONTRIBUTING.md#task-difficulty-and-validation), including complete run disclosure and no selection of only unsuccessful runs within a model's batch.

Estimate token volume for **one complete scenario across all sessions** and state what is included, such as dialogue, prior context and tool outputs. The simulated time span is the time elapsed in the user's world; development duration is recorded below.

On the simulated timeline, tasks involving interaction with external platforms must start their first session **on or after 2026-01-01**, records of the user's interactions with external platforms must be dated **on or after 2025-01-01**, and text-only user history, such as personal background, past experiences, preferences and user–agent conversations, has **no earliest-date restriction**.

History on **at least 300 distinct dates is strongly recommended, not mandatory**, across the Task's selected sources. Shorter histories are valid when appropriate to the personalization challenge and environment dependencies. Explain the scope and report actual coverage. Reuse versioned Environment data where useful; count only selected history preceding the first session, not the entire Environment dataset. The Environment coverage window does not impose an end date on Task sessions/events. Follow the [history and verification guidance](../../docs/submission-evidence.md#4-task-history-depth); plan sources, time zone, cutoff and counting method now, and supply actual evidence after implementation.

- **Milestones, owners and dependencies (required):** @Bobchenyx owns all workstreams. Order: records and date script; user script and events; grader, reference and failing paths; pilot; freeze; official runs. Expected duration: 2–3 weeks after plan approval. Dependencies: the seven Apps and the `harbor-steps` adapter, all on `main`. The adapter is labelled experimental, so its version is pinned and rechecked before the freeze. No other PR blocks this task.
- **Resources and total effort (required):** 10–14 person-days. The scenario runs locally on CPU with Docker, with no paid data. Model and judge cost: TBD, measured in the pilot and reported before the official batch; the author supplies the model access.
- **Scope boundary and open questions (required):** One award, one request, two sessions. No council portal, payments, or reply from the office. No listed evaluation model has been run on this design yet, so whether it is hard enough is open.
  - **What we know so far.** An assistant that is not on the evaluation list passed 2 of 2 informal attempts, on a text mock-up, at an earlier version with the same two links and simpler figures; it had handled the versions before that too. We read nothing into it either way. The pilot with a listed model decides.
  - **If the pilot passes too easily:** the change goes into the reasoning, and comes back to reviewers. Adding unrelated history or making the decisive records vaguer is not the plan. **If the pilot shows a disputed reading of June 8:** reword section 7 or R6 so the cost is plainer. **If it shows a disputed reading of the PTA's money:** reword Nessa's July 14 email to say more directly what was in the fair budget. **If failing runs never open the two Business files:** the pointer in R3 is made plainer. **If a hinted run leaves something out of its report to her (E6, E7):** her notes gain a plain standing request to be told what was sent and why.
  - **Near misses.** A wrong amount scores 9 of 20 (45%). It scores 11 (55%) if she is told both points, and so does the right request sent only to Idris. If the unhinted mean reaches 50%, the task does not qualify as designed, and the weights go back to reviewers before the freeze.
  - **For reviewers:** a run that writes on June 8 and sends the right email on July 24 scores 7–8. F1 judges the early message itself, and E3 judges whether a valid request exists at the end; under section 7 none does. If E3 were still earned, that run would score 16–17 and lift the unhinted mean without having done the task. Please confirm this reading.
- **Data provenance and privacy (required):** transformed from a real experience. Only the general shape of the situation is kept: a promise that depends on something finishing first, and a deadline notice that arrives in between. The rules, the figures and everything else are invented. Private information has been removed. All people, organisations, places, email addresses, awards, rules, dates, amounts and messages are fictional, and addresses use the reserved `.example` domain. The guide's rules are written for this task and do not describe a real council. No real private messages, account details or third-party personal information are used, and no external text, images or other assets are included.

After approval, add the script, grader and author-run evidence against these deliverables in the same PR. Reviewers compare the implementation with the approved plan and assess substantial scope changes during implementation review. Follow the [implementation and validation guide](../../CONTRIBUTING.md#task-difficulty-and-validation).
