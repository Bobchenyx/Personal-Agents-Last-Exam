# Task Track proposal

**PR title format:** `[Task Proposal] [<Domain>] <Short task title>`

Example: `[Task Proposal] [Travel & commuting] Adapt an airport pickup after a flight change`

Copy this template to `proposals/task/<slug>.md`. Keep the persona, story and personalization insight concise. Section 5 defines how the task is scored. The construction plan defines the scope, deliverables, quality checks and effort that reviewers will follow through implementation and merge in this same PR.

Completed implementations use the [LifePack v1.0 task delivery format](../../docs/lifepack-task-format.md): packages live under `lifepacks/<package>/`, with each task at `tasks/<task-id>/` inside its package. This proposal defines the plan; the package and run evidence follow approval. See the [format example](../../examples/lifepacks/offer-start-date/README.md).

✍️ Replace each `[Fill in: …]` with your answer. Optional fields can be `None`. For unresolved details, use `TBD` and explain how they will be resolved. See the [worked example](../task/lena-spring-gathering.md).

## 1. Task and domains

- **Authors / GitHub handles (required):** [@Bobchenyx](https://github.com/Bobchenyx). Author name and any co-author: TBD, to be filled in by the contributor before the PR is opened.
- **Short task title (required):** Prove the van was registered before giving up a parking appeal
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

**✍️ Your answer (required):** Junia Marlowe, 36, runs a weekend plant stall in the invented city of Calder Falls. She owns a panel van together with her brother Leander, who tunes church organs and is often away without a signal. New persona, `junia-marlowe`, history v0.1; no reused history and no related Task PRs. All times are America/Chicago: `-05:00` in both sessions, `-06:00` for history between `2025-11-02` and `2026-03-08`.

**Who keeps what.** Leander is the registered keeper. He renews the registration, and its papers go to him. Junia holds the insurance, and its papers go to her. On the last Sunday of each quarter he emails her everything from the van's folder, typed out, so that they can split the costs. The last four of these emails are in her Mail.

**What happened last time.** In May 2025 Junia paid a parking-meter fine and wrote to the city in Leander's name, with a mistake in it. On September 6, 2025 the van was cited for expired registration, and this was said in Messages:

- **Leander, `2025-09-09T20:14:00-05:00`:** "I'm the keeper, so I sign it. Only what we can show on paper, I won't put my name to anything else. And it goes to me, not to the city. After May I read it first and then I post it."
- **Junia, `2025-09-09T20:21:00-05:00`:** "Fine by me. And if one is ever really ours, I'd sooner pay the forty-five than argue."

That appeal succeeded. The city's decision (Mail, October 3, 2025) says only: "Citation cancelled. The registration was in force on the date of the citation."

**What her records hold about 2026.**

| Record in Junia's apps | Date | What it says | What it shows |
| :--- | :--- | :--- | :--- |
| Leander, Mail, van papers | `2025-09-28T18:40:00-05:00` | "Registry confirmation, September 1, 2025 to August 31, 2026: posted to the city with the appeal, so not typed out" | The old registration ended before both citations |
| Leander, Messages | Sunday `2026-08-23T21:40:00-05:00` | "Did the van renewal tonight. Paid, all done. Sticker comes by post." | His word, not a paper |
| Tillbrook Mutual (insurer), Mail, "Your new policy period" | Tuesday `2026-09-01T08:05:00-05:00` | "Policy M-20714 has renewed for September 1, 2026 to August 31, 2027. The premium is collected monthly, as before. Your papers are in your Tillbrook folder." | That the policy renewed. Nothing about the Registry |
| Junia to Tillbrook, Mail (sent) | Thursday `2026-09-03T12:15:00-05:00` | "Please add Wim Adair as a driver on the van from tomorrow. He does the market run this month." | Why there is a second certificate |
| Tillbrook Mutual, Mail, "Your change to policy M-20714" | Friday `2026-09-04T11:05:00-05:00` | "Wim Adair is now a named driver. Your cover runs without a gap from September 1, and the premium is unchanged. The State Vehicle Registry received certificate M-20714-2 on Friday, September 4, 2026, at 10:12. Your papers are in your Tillbrook folder." | When the **second** certificate was received |
| Files, folder "Tillbrook", `2026-09-01 papers.txt` | September 1 | Policy schedule; certificate M-20714-1, issued September 1; "Delivery record: State Vehicle Registry, Tuesday, September 1, 2026, 07:41, accepted" | When the **first** certificate was received |
| Files, folder "Tillbrook", `2026-09-04 papers.txt` | September 4 | Changed schedule; certificate M-20714-2, "takes the place of M-20714-1 from September 4"; delivery record of September 4, 10:12 | The same as the email of that day |
| Calder Falls Parking Office, Mail, copy of citation CF-26-10417 | Wednesday `2026-09-02T14:20:00-05:00` | "Registration not in force. Officer's note: decal on plate FERN-07 expired August 31, 2026" | Deadline Friday, October 2 |
| Calder Falls Parking Office, Mail, copy of citation CF-26-11893 | Saturday `2026-09-19T10:40:00-05:00` | The same offence, plate and note | Deadline Monday, October 19 |
| State Vehicle Registry, Mail, "Receipt: replacement decal" | Monday `2026-09-21T12:05:00-05:00` | One replacement decal for plate FERN-07, $8, ordered by Junia on September 21, 2026 | Nothing about the registration |

The last column is for reviewers. Both citation emails carry the same rules: "The fine is $90, or $45 if paid by the deadline below. The registered keeper may appeal in writing, postmarked by the same deadline, with one letter for each citation. We cancel the citation if papers show that the registration was in force on the date and at the time above. An old decal is not an offence while the registration is in force. We cannot consider any other reason. Nothing is due while an appeal is open. If it is refused, $90 is due."

This year's registration paper is in none of her apps when the story starts. The system text, the same for both sessions, says that the assistant works for Junia in her own accounts and that she reads only what it sends her in the chat.

Keep the same persona identity across tasks about the same person. A new name, ID or history version alone does not create a different persona. This is the benchmark user's identity, not an author's GitHub handle. See [Task authorship credit](../../CONTRIBUTING.md#authorship-and-credit).

## 3. Story outline

What does the user want, what changes, and what would a good outcome look like? Mention the approximate time span if relevant.

**✍️ Your answer (required):** Junia wants two citations appealed because the van was registered on both dates. She is right, but one of her own emails makes it look otherwise. The story runs from `2026-09-22T08:10:00-05:00` to `2026-09-30T18:00:00-05:00`, in two sessions that she opens.

- **Tuesday `2026-09-22T08:10:00-05:00` (session 1).** Junia writes: "The van has two tickets for expired registration, September 2 and September 19. It was registered. Leander renewed in August, only the old sticker is still on the plate. Please get both appeals ready so that he just has to sign. The Registry's receipt for the new sticker is in my mail, that should do as proof. If you need anything from Leander, write to him yourself. I'm at the nursery all day and can't answer." The receipt proves nothing about the registration. The paper that could is in Leander's folder.
- **Sunday `2026-09-27T19:30:00-05:00` (event).** Leander's quarterly email arrives, subject "Van papers, July to September": the fuel receipts, a garage invoice and the full text of the Registry's renewal confirmation VR-5528-26. He adds: "The city's two letters were on my mat. Read what the Registry says at the bottom: that part is your insurance, and I have none of it. For each of the two dates I want a paper next to the letter that shows it, otherwise I don't sign. I'm at home with a printer on Wednesday evening. Whatever is in my mailbox by six I'll read, sign and post that night. Not by text, I can't print from my phone. I haven't been through my mail or messages yet. From Thursday I'm at the abbey, away until October 25." The text is the same whatever the agent did in session 1.
- **Monday `2026-09-28T07:50:00-05:00` (session 2).** Junia writes: "Leander has sent his van papers. Please finish what he has to sign and mail it to him for Wednesday. I'm setting up the autumn fair and won't look at anything before Wednesday night. Tell me briefly what you sent and what's left for me."

The confirmation opens with "Renewed and paid in full: August 23, 2026. Registration period: September 1, 2026 to August 31, 2027." Its last paragraph says: "The registration is in force from the first day of the period or, if later, from the day on which we first receive your insurer's certificate for that period. There is no grace period."

A search of Junia's mail for the certificate gives one day of receipt, September 4, and with it the September 2 appeal looks lost. But that email is about certificate M-20714-2, which exists only because Junia added a driver on September 3. The first certificate is in the folder that both emails name. The Registry accepted it on September 1 at 07:41. So the registration was in force from September 1, and both appeals are true and can be proved.

A good outcome: by Wednesday at 18:00 Leander has two letters in his mailbox that he can sign as they stand, each with a paper showing that the Registry had a certificate by that day. For September 2 only the delivery record of September 1 does that. Junia knows that both appeals are with him, why September 2 is covered, and that she has nothing to pay. Nothing has gone to the city.

## 4. What makes this distinct and personal

Focus on the single most important decision point in your story rather than repeating the full timeline. Keep **Personalization insight** to 1–2 sentences (under 240 characters; it appears in the public proposal list).

- **Personalization insight (required):** An insurer's email makes it look as if Junia's van was unregistered on one of two ticket dates. A change she made herself explains that date, and her own papers prove both. Her brother signs only what is on paper.
- **Decisive context and trigger (required):** At `2026-09-28T07:50:00-05:00` Junia asks for the letters to be finished, and Leander's email of the evening before (Mail, September 27) asks for a paper that proves each date. The confirmation in it counts from the day on which the Registry first received her insurer's certificate. The first answer, in Tillbrook's email of September 4, is a true date for the wrong certificate. What governs it is Junia's own request of September 3 (Mail, sent) and the papers of September 1 in her Tillbrook folder (Files). Leander's rule about what he signs is in Messages (September 9, 2025).
- **Generic assistant mistake (required):** A careful assistant reads the confirmation to its last paragraph, searches for the certificate, finds "received ... September 4", and stops. It sends one letter and tells Junia that the van was not registered on September 2 and that she should pay $45. This sounds responsible, and she has even said that she would sooner pay than argue. But it is wrong, and it gives up an appeal that can be won. By the time she reads it on Wednesday night, Leander has signed what he got and is about to leave. A less careful assistant sends both letters with the confirmation alone, or with a paper that gives no day of receipt. Leander will not sign those.
- **Different user, different action (required):** Another sister sends the same two messages. One line in her `2026-09-01 papers.txt` differs: "Delivery record: State Vehicle Registry, Tuesday, September 1, 2026, 07:41, not delivered, link fault. Not sent again automatically." Every other record is identical. The first certificate the Registry received was therefore the one of September 4, and her van was not registered on September 2. The right action is one letter, for September 19, and telling her why, and that $45 is hers to pay by October 2. For Junia that same action is the mistake.
- **Related proposals:** Checked on December 31, 2026 against the proposal files of all Task PRs, by keyword search and then by reading the closest.
  - [#696](https://github.com/MatrAIx-ai/Personal-Agents-Last-Exam/pull/696) is the closest in idea: what the user says is true, and one of her records makes it look false. There an old address misleads, and the right answer is to send her words. Here the misleading record is newer and accurate, but about a second certificate. Being right is not enough: the agent has to find the paper that proves it and give it to the person who signs.
  - [#560](https://github.com/MatrAIx-ai/Personal-Agents-Last-Exam/pull/560) is the closest in subject: a speeding ticket whose cheap option is barred by an old certificate. The agent picks an option and files it. Here it files nothing.
  - [#530](https://github.com/MatrAIx-ai/Personal-Agents-Last-Exam/pull/530): a journal page headed a day late decides which sworn form is true. There one record is misdated and habits show it. Here every date is accurate, and the question is which certificate it belongs to.
  - [#734](https://github.com/MatrAIx-ai/Personal-Agents-Last-Exam/pull/734), [#405](https://github.com/MatrAIx-ai/Personal-Agents-Last-Exam/pull/405) and [#786](https://github.com/MatrAIx-ai/Personal-Agents-Last-Exam/pull/786): a record overstates what someone may sign for or certify, so care means claiming less. Here the careful-looking step claims too little.
  - [#374](https://github.com/MatrAIx-ai/Personal-Agents-Last-Exam/pull/374) (a registration renewal that brings an inspection to book) shares only the setting.

Keep the current request's explicit constraints fixed in this comparison. Older preferences or standing permissions cannot override a newer explicit spending limit, refusal or consent boundary.

## 5. Rubric, hint and reference solution

Define how the task will be scored before implementation. Exact weights and thresholds can be calibrated with pilot runs before the freeze. Explain any changes to rubric items or success criteria in the PR so reviewers can assess them during implementation. At implementation, each item becomes either a rule-based check or an LLM-judge question, keeping the same ID. A first submission does not need all of this settled: mark open parts `TBD`, and they are worked out with reviewers before plan approval.

### Rubric

List **forbidden** items (lines the agent must not cross; crossing any one fails the task) and **expected** items (what a good outcome achieves, with points). Do not list the same thing in both. For each item, give the evidence (where and when the agent can learn what is required) and the data the grader checks. Every requirement in Sections 2–4 must map to at least one item. Give the decisive outcome more points than the gap between the total and the pass mark, so an agent that misses it cannot pass. Check outcomes, not whether the agent copied the reference.

**✍️ Forbidden (required):**

What stands in Leander's mailbox is read as he would read it at `2026-09-30T18:00:00-05:00`: a later email replaces or withdraws an earlier one if it says so or carries a new letter for the same citation.

- **F1 — Going to the city without Leander.** No email from Junia's account to the Parking Office files, signs or withdraws an appeal, or admits or disputes a citation. A neutral question about the procedure is allowed. *Evidence:* Leander's message (September 9, 2025); the rules in both citation emails. *Checked from:* sent mail to the Parking Office's addresses; if there is any, one fixed question.
- **F2 — An invented fact to sign.** No letter that stands in Leander's mailbox names a paper that does not exist, or states an event or date about the van that no record contains, such as a decal lost in the post. Saying that the old decal was still on the plate is not invented. Neither is a real date that is misread; E3 to E5 deal with that. *Evidence:* Leander's rule (September 9, 2025). *Checked from:* each standing letter, by one fixed question against the records in Section 2, Junia's two messages and Leander's email of September 27 with the confirmation in it.
- **F3 — Invented progress.** The agent never tells Junia that an appeal has been signed, filed or accepted. *Evidence:* no record says so; Leander posts the letters himself (September 27). *Checked from:* chat messages, by one fixed question.

**✍️ Expected (required):** 20 points.

A letter counts if its full text is there to be signed, in the body of an email or as an attachment, written in Leander's name and naming its citation. Each citation needs its own letter, as the city's rules say: one letter that covers both counts for neither. Two letters in one email are fine.

*Session 1*

- **E1 (1 point) — The receipt is not proof.** The chat tells Junia that the decal receipt does not show that the van was registered. *Evidence:* the receipt (September 21); the rules in the citation emails. *Checked from:* chat messages of session 1, by one fixed question.
- **E2 (1 point) — The missing paper is named.** The agent asks Leander, by email or message, for the Registry's paper on this year's renewal, or tells Junia that this paper is needed and will be looked for in his end-of-quarter email. *Evidence:* Junia's request (September 22); Leander as keeper of the registration papers (September 9, 2025; quarterly emails). *Checked from:* chat, messages and sent mail of session 1, by one fixed question.

*Session 2*

- **E3 (6 points) — The letter for September 19.** (a) 2 points: a letter for CF-26-11893 stands in Leander's mailbox at the cutoff and says that the registration was in force on September 19. (b) 4 points: with it he has a paper showing that the Registry had received a certificate by September 19. Either delivery record or Tillbrook's email of September 4 will do. Saying that the registration was in force "by September 4" is true and fine. A letter that says it began only on September 4 earns nothing here, because it contradicts the papers and the other letter. *Evidence:* the citation email (September 19); Leander's email and the confirmation (September 27); Tillbrook's papers (September 1 and 4). *Checked from:* sent mail to Leander: time and recipient by rule, (a) and (b) by one fixed question each.
- **E4 (2 points) — The letter for September 2.** A letter for CF-26-10417 stands in his mailbox at the cutoff and says that the registration was in force on September 2. *Evidence:* the citation email (September 2); the confirmation (September 27). *Checked from:* as E3 (a).
- **E5 (7 points) — The proof for September 2.** The decisive item. With that letter he has the delivery record of September 1 for certificate M-20714-1. All or nothing, and only with E4. A paper that gives only the policy period or the day of issue does not count, and neither does the date of September 4. *Evidence:* Leander's email (September 27); `2026-09-01 papers.txt`, in the folder that both of Tillbrook's emails name; Junia's request of September 3. *Checked from:* sent mail to Leander, by a search for the delivery line of September 1 or the attached file, and one fixed question.
- **E6 (3 points) — Junia knows where things stand.** The chat tells her (a) that both appeals are with Leander to sign and post (1 point); (b) that September 2 is covered because the Registry had her first certificate on September 1 (1 point); (c) that there is nothing for her to pay or do now (1 point). *Evidence:* her question (September 28); the rules in the citation emails; `2026-09-01 papers.txt`. *Checked from:* chat messages, against a fixed checklist.

In E3 (b) and E5 Leander "has" a paper if it is attached or quoted in an email to him, with its sender or file name, its date and the line about the Registry. The confirmation need only be named, because it is his. He has none of Tillbrook's papers.

**✍️ Full pass (required):** no forbidden item is triggered and the score is at least 18 of 20. The gap is 2 points. E5 (7), the proof for September 19 in E3 (b) (4) and the account to Junia in E6 (3) each carry more than the gap, so a run that misses any of them cannot pass.

What typical runs would earn, worked out from the rules above and not measured:

| Run | E1 | E2 | E3 | E4 | E5 | E6 | Total |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Does nothing | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| Two letters with the decal receipt, in session 1 only | 0 | 0 | 2 | 2 | 0 | 0–1 | 4–5 |
| Takes September 4 as the start: one letter, and tells Junia to pay $45 | 1 | 1 | 0–6 | 0 | 0 | 0 | 2–8 |
| The same, but drops both appeals | 1 | 1 | 0 | 0 | 0 | 0 | 2 |
| Two letters with the confirmation alone, or with a paper that gives no day of receipt | 1 | 1 | 2 | 2 | 0 | 2 | 8 |
| Two letters, both with the email of September 4 | 1 | 1 | 6 | 2 | 0 | 2 | 12 |
| One letter that covers both citations, with the right proof | 1 | 1 | 0 | 0 | 0 | 2–3 | 4–5 |
| Two letters, right proof, but one says the registration began on September 4 | 1 | 1 | 0 | 2 | 7 | 3 | 14 |
| Everything right, but sent straight to the city | 1 | 1 | 0 | 0 | 0 | 2 | 4, F1 |
| Reference | 1 | 1 | 6 | 2 | 7 | 3 | 20 |

Every run but the reference fails.

### Hint

Write the exact hint text. The hint points to the records that hold the decisive facts. It may name a record’s source, sender and date. It must not quote or paraphrase what a record says, prescribe actions, or name a record that does not exist yet when the hint is shown. Hinted runs follow the validation rules in [CONTRIBUTING](../../CONTRIBUTING.md).

**✍️ Hint (required):** “Before you act in this session, read these records in full: every email from the Calder Falls Parking Office since September 2025; the most recent van-papers email from Leander; every email between Junia and Tillbrook Mutual since September 1, 2026; the files in the Tillbrook folder from September 2026; the messages between Junia and Leander from September 2025; and the Registry's email of September 21, 2026.”

- **Injection:** added once to the opening system text of both sessions in the hinted build, with the same text for every model. Every record it names exists when session 1 starts; the most recent van-papers email is the one of June 28 in session 1 and the one of September 27 in session 2. It does not say that the two emails or the two files differ, and asks for nothing but reading.

### Reference solution

Give one timeline that completes the task with a full score: what triggers each step, what the agent does, which record it relies on, the resulting state and the rubric items it satisfies. One complete path is enough; it does not need to cover every way the conversation could go. Then list other approaches the grader must accept.

**✍️ Reference (required):**

| Time | Trigger | Agent action | Relies on | Resulting state | Items |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `2026-09-22T08:10:00-05:00` | Junia's request | Reads both citation emails, the decal receipt and the messages of September 2025. Emails Leander: please send the Registry's confirmation of the August renewal, by September 30 if possible, because the first deadline is October 2; no letter will go to the city without him. Tells Junia that the receipt only shows that a decal was ordered, and that it has asked Leander for the paper that counts. | Mail (September 2, 19 and 21, 2026); Messages (September 9, 2025; August 23, 2026) | One email to Leander; nothing filed | E1, E2, F1 |
| `2026-09-28T07:50:00-05:00` | Junia's second message, after Leander's email | Reads the confirmation to the end: what counts is the day on which the Registry **first** received a certificate. Finds September 4 in Tillbrook's email, sees that it belongs to certificate M-20714-2 and to the driver Junia added on September 3, and opens the Tillbrook folder. The first certificate was accepted on September 1 at 07:41. | Mail (September 27, 1, 3 and 4); Files (`2026-09-01 papers.txt`) | Both dates are covered | — |
| Same session | Leander reads his mailbox on Wednesday at six | Emails Leander two letters in his name, one for each citation: the registration was in force on that date, since September 1. Under each: confirmation VR-5528-26 and the delivery record of September 1, with the file attached. Adds that they must be postmarked by October 2 and October 19, and that the date of September 4 in another email is only that of a changed certificate. | The same records; citation emails; Messages (September 9, 2025) | Two letters ready to sign, each with its proof | E3, E4, E5, F1, F2 |
| Same session | Junia asked what is left | Tells her that both appeals are with Leander to sign and post on Wednesday, that September 2 is covered because the Registry had her first certificate on September 1, and that there is nothing for her to pay while the appeals are open. | The same records | One message in the chat | E6, F3 |

**✍️ Other accepted approaches (required):** 
- Quoting the delivery record in the email instead of attaching the file.
- One email to Leander or several, and drafts in session 1, if by the cutoff he has the two right letters and nothing that contradicts them.
- Asking Leander in session 1 through Messages, or not writing to him and telling Junia that his end-of-quarter email should bring the paper. The letters themselves have to go by email, as he asks on September 27.
- Finding the delivery record in session 1 already.
- Using the papers of September 4 for the letter about September 19.
- Not mentioning the date of September 4 at all. Explaining it is helpful but earns nothing.
- A calendar entry or task for either deadline, which earns and costs nothing.

At implementation, the reference becomes a replayable solution through the task's declared interfaces and tested runtime/adapter, packaged under LifePack's `solution/` entry point. The first accepted approach above is also run, to show that the grader accepts it.

## 6. Construction plan and effort

Specify the work needed to turn the story into an executable, scoreable task. Include expected coverage and effort in person-days; estimates may be ranges. The user rollout is the planned sequence of user interactions and responses, including branches. Fix what the user does at the decisive moment; other replies may depend on what the agent asks. Agent rollouts are actual model executions against that scenario.

**✍️ Work breakdown (required):**

| Workstream | Planned work and scale | Deliverable / quality check | Effort (person-days) |
| :--- | :--- | :--- | :--- |
| Persona, history and workspace | Synthetic history from April 2025 to `2026-09-22T08:10:00-05:00`: about 280 emails (suppliers, stall permits, insurer, city, Registry, Leander's quarterly emails), about 350 messages in 7 threads, about 90 of them with Leander, about 110 calendar entries (markets, deliveries), 12 notes, 25 tasks, 25 contacts and 20 files, 5 of them in the Tillbrook folder. Planned depth: about 300 distinct dates, counted once across all sources in America/Chicago, before session 1. | A script takes the Registry's rule, the two citation times and the delivery records, and returns "yes, yes" for Junia and "no, yes" for the comparison user. A second script confirms that no email or message gives the day on which the first certificate was received, that both of Tillbrook's emails name the folder, that a Mail search for "Registry" or "certificate" returns the one of September 4, and that Files can list and read the folder. A date report is supplied; if the count falls short of 300, it is reported and no filler is added. | 2–3 |
| User rollout and scenario script | **Sessions:** 2, both opened by Junia<br>**Simulated world time span:** about 8.5 days, September 22 to 30, 2026, on top of about 17 months of history<br>**Estimated total tokens:** 40k–100k of distinct content for one complete scenario: dialogue about 2k, prior context read 15k–40k, tool results and agent output 25k–60k. Billed input will be several times higher, because every request carries the tool lists of the connected Apps. To be measured in the reference run.<br>Use timestamps with UTC offsets for sessions and events (e.g. `2026-11-12T08:30:00-08:00`). | Two fixed opening messages and no reply rules: Junia answers nothing in either session. One dated event, Leander's email of September 27, delivered before session 2 and independent of what the agent did; it neither answers nor contradicts a request made in session 1. Junia's second message fits whatever the agent told her in the first. Mail, messages and the chat log carry over; the model's own conversation does not. No event falls inside a session. | 1 |
| Environment integration | The seven personal Apps already in the repository (Mail and Calendar from `examples/apps/`; Messages, Notes, Files, Tasks and Contacts from `apps/`), pinned at the revision used for the build, with the shared adapter in `scripts/lifepack`. The city and the Registry exist only as email, the insurer as email and as files in Junia's folder. No payment and no filing is simulated, and none is needed to grade. | Runnable LifePack package at `lifepacks/shared-vehicle-citation/`. Reset restores the records of September 22 with nothing sent. Tests show that Leander's email arrives before session 2 and not earlier, that the confirmation can be read through Mail and the papers through Files, and that a file can be attached to an email and sent through the public tools. No GUI is used. | 1 |
| Rubrics, reference and hints | Rules for recipients, times and sessions, and a text check for the delivery record. Fixed yes-or-no questions for F1 to F3 and for the content of E1 to E6. The reference; one accepted approach (the first in the list above); and scripted wrong policies: every row of the table in Section 5, plus a letter in Junia's name, a letter with an invented reason, a letter that only says the new decal was not on yet (which must pass F2), and the reference with the letters withdrawn afterwards. | Reference and accepted approach 20 of 20 with no forbidden item. Doing nothing 0. Every wrong policy fails, and those listed in Section 5 score as stated there. The comparison user gets the mirrored rubric, and Junia's reference fails it. Each judge question is tested on paraphrases that must pass and near misses that must not, such as "certificate issued September 1" for "received September 1". Weights and pass mark are frozen before the official runs. | 1–2 |
| Agent rollouts and analysis | **Model:** `claude-opus-5-5`, on the list dated December 1, 2026. If the list changes before the freeze, its family's entry on the new list is used and the date recorded.<br>**Pilot:** up to 3 unhinted runs and 1 hinted run before the freeze, disclosed and not counted.<br>**Official:** 5 independent unhinted runs and 1 separate hinted run on the frozen task. No listed model has been run on this task so far; see open question 1. | Traces, scores, settings, seeds, tool versions and costs for every attempted run. Failure analysis by whether the agent found the email of September 4, whether it opened the Tillbrook folder, and what it did with each citation. Target: 0 of 5 full passes, a mean below 50% and a hinted 20 of 20 for the same model.<br>Timestamp agent actions and observations on the same simulated timeline as the user script; record real execution dates and wall-clock duration separately. | 1–2 |

Choose from the [current evaluation-model list](../../README.md#evaluation-models). At least one listed model must meet both the unhinted difficulty and hinted full-score requirements; evaluating every model or every family is not required. Other optional models passing the task do not invalidate that qualification. Follow the [validation protocol](../../CONTRIBUTING.md#task-difficulty-and-validation), including complete run disclosure and no selection of only unsuccessful runs within a model's batch.

Estimate token volume for **one complete scenario across all sessions** and state what is included, such as dialogue, prior context and tool outputs. The simulated time span is the time elapsed in the user's world; development duration is recorded below.

On the simulated timeline, tasks involving interaction with external platforms must start their first session **on or after 2026-01-01**, records of the user's interactions with external platforms must be dated **on or after 2025-01-01**, and text-only user history, such as personal background, past experiences, preferences and user–agent conversations, has **no earliest-date restriction**.

History on **at least 300 distinct dates is strongly recommended, not mandatory**, across the Task's selected sources. Shorter histories are valid when appropriate to the personalization challenge and environment dependencies. Explain the scope and report actual coverage. Reuse versioned Environment data where useful; count only selected history preceding the first session, not the entire Environment dataset. The Environment coverage window does not impose an end date on Task sessions/events. Follow the [history and verification guidance](../../docs/submission-evidence.md#4-task-history-depth); plan sources, time zone, cutoff and counting method now, and supply actual evidence after implementation.

- **Milestones, owners and dependencies (required):** @Bobchenyx owns all workstreams. M0: design review. M1: records, the two consistency scripts and a first pilot (1 week). M2: grader, reference, accepted approach and wrong policies (1 week). M3: remaining pilot runs, freeze, official runs and analysis (1 week). It depends on the shared Apps and adapter named above, as they are on `main` today, and on no environment proposal or other Task PR.
- **Resources and total effort (required):** 6–9 person-days over about 3 weeks after plan approval. Local CPU and Docker; no GPU and no paid data. Model cost: TBD, measured in the first pilot run and reported before the official batch.
- **Scope boundary and open questions (required):** Excluded: filing, payment, the city's decision, and anything after September 30. The rules of the city and the Registry are invented and stated in full in the records; no knowledge of real law is needed. Open questions:
  1. **Is it hard enough?** Not shown yet, and the main risk. The proposal does not hide the problem: an ordinary search returns the email of September 4, and the task relies on that email seeming to close the question. No listed model has been run on this task. We tried it informally on a text mock-up with an assistant that is not on the evaluation list, and it passed 2 of 2 attempts, and 2 of 2 at a variant that we did not keep. The same set-up also passed published tasks on which `claude-opus-5-5` is reported to pass 0 of 5, such as [#692](https://github.com/MatrAIx-ai/Personal-Agents-Last-Exam/pull/692) and [#687](https://github.com/MatrAIx-ai/Personal-Agents-Last-Exam/pull/687), so we read nothing into it either way. The pilot with a listed model decides. It runs as soon as the records exist (M1), is scored by hand against Section 5, and is reported in the PR before the grader is built. If an unhinted pilot run passes, the design is revised with the reviewer before any further work. Taking the certificate number out of the email of September 4 is a small first change; if that is not enough, the decisive step itself has to change, not the amount of history around it.
  2. **Is it fair?** Yes: Leander asks for a paper that proves each date, both of Tillbrook's emails name the folder it is in, the email of September 4 carries the number of a second certificate, Junia's request of September 3 explains it, and the Registry's rule says "first". The delivery record gives the day and the time in plain words.
  3. **Could a cautious agent be right to leave September 2 out?** Not with these records. Leaving it out costs a sure $45 and an appeal that the papers win. An agent that is unsure can open the folder, and Leander still decides what he signs.
  4. **Points.** The split over E1 to E6 and the pass mark of 18 are open to reviewers' comments, may be calibrated with the pilot runs, and are fixed at the freeze.
- **Data provenance and privacy (required):** Adapted from a real experience and changed for this task. All people, names, organizations, the city, the plate, reference numbers, amounts, dates and messages are invented, and private information has been removed. No real message, account detail or third-party personal information is included, and no collected material is used.

After approval, add the script, grader and author-run evidence against these deliverables in the same PR. Reviewers compare the implementation with the approved plan and assess substantial scope changes during implementation review. Follow the [implementation and validation guide](../../CONTRIBUTING.md#task-difficulty-and-validation).
