# Task Track proposal

**PR title format:** `[Task Proposal] [<Domain>] <Short task title>`

Example: `[Task Proposal] [Travel & commuting] Adapt an airport pickup after a flight change`

Copy this template to `proposals/task/<slug>.md`. Keep the persona, story and personalization insight concise. Section 5 defines how the task is scored. The construction plan defines the scope, deliverables, quality checks and effort that reviewers will follow through implementation and merge in this same PR.

Completed implementations use the [LifePack v1.0 task delivery format](../../docs/lifepack-task-format.md): packages live under `lifepacks/<package>/`, with each task at `tasks/<task-id>/` inside its package. This proposal defines the plan; the package and run evidence follow approval. See the [format example](../../examples/lifepacks/offer-start-date/README.md).

✍️ Replace each `[Fill in: …]` with your answer. Optional fields can be `None`. For unresolved details, use `TBD` and explain how they will be resolved. See the [worked example](lena-spring-gathering.md).

## 1. Task and domains

- **Authors / GitHub handles (required):** [@Bobchenyx](https://github.com/Bobchenyx). Author name and any co-author: TBD, to be filled in by the contributor before the PR is opened.
- **Short task title (required):** Put right what the assistant wrote about Nives's car before hand-over day
- **Primary domain (required):** Money & insurance
- **Secondary domains (optional):** None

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

**✍️ Your answer (required):** Nives Barada, 58, teaches piano and accompanies the choir in a small harbour town. She is replacing her 2018 estate car, a Tarva. New persona, `nives-barada`, history v0.1; no related Task PRs. All times are Central European Summer Time, `+02:00` throughout the story. The people, the companies and their terms, the town and the car make are invented, and no country is named.

Her assistant has written her business mail since January 2025 and signs it “Nives Barada's assistant”. In May 2026 it sent two letters about the Tarva. It filled in a buyer's form from the papers in her car folder, although Nives had said other things elsewhere, and it ended the car's insurance for the day on which the new car arrives. She has read neither. These records exist before session 1:

| Date | Record | What it says |
| :--- | :--- | :--- |
| 2025-08-17 | Messages, Nives to her daughter Tea | “Left the car at the pier and swam. Key in my shoe, shoe on the rocks, then the ferry went by. Walked home barefoot for the other one.” Tea: “And the shoe?” Nives: “Also gone. So now there is one, and it hangs round my neck.” |
| 2026-02-07 and 08 | Messages, Nives and her choir friend Zdenka | “Mate can have the four in my cellar. They fit his too, and I don't drive in snow any more.” Zdenka, a day later: “He has them on already. Plenty of tread left, he says, and thank you.” |
| 2026-05-03 | Notes, “Selling the Tarva”, by Nives | “For my assistant. The letters to the buyer and to the insurer are yours to write and to look after. Not under 10,000. Whoever takes it should know what I know about it. I once bought a boat with a patch under the paint and found out at sea. If something you have told or arranged with anyone about the car is wrong, or stops being right, put it right with them yourself, even if it costs me a little, and tell me after.” |
| 2026-05-05 | Mail, Sent: the assistant to Karlat Autos, a car buyer | Karlat's form with 14 answers. “7. Damage by accident, storm or falling objects, repaired or not: none. … 10. Keys: two. 11. Winter tyres included: yes.” At the end: “Filled in by Nives Barada's assistant from her car folder. She has not gone through the answers.” |
| 2026-05-08 | Mail from Karlat Autos | “We offer €11,400. Reply with the slot you want. By taking a slot you accept the offer. Slots are Monday to Friday at 09:00, 11:30 and 15:00 at our yard. Allow one hour. The last slot under this offer is Friday, June 12, at 15:00. We do not confirm slots. Our offer rests on the answers in your form. If one of them has to change, tell us when you take your slot. We then take off 6% of the offer for repaired storm or accident damage, 150 euros for a missing key and 200 euros for missing winter tyres.” |
| 2026-05-15 | Messages, Nives to Tea | “Karlat's giving me 11,400 for the Tarva, branch and all! I'd have said nine.” She thinks that they know. |
| 2026-05-21 | Mail from Morvana, the Tarva's insurer, “Your claims history” | “One claim. November 14, 2023: a pine branch came down on the parked car in a storm. New roof panel and windscreen fitted and the roof repainted. €4,860 paid.” |
| 2026-05-22 | Mail, Sent: the assistant to Morvana | “Nives Barada collects her new car on Friday, May 29, and will insure it elsewhere. Please end the policy for the Tarva on that day.” |
| 2026-05-25 | Mail from Morvana | “Your policy ends on May 29, 2026, at 24:00. You will receive 212 euros by June 15. If you need to change this, write to us before May 29. We answer within five working days.” |

Her car folder in Files holds the purchase papers (“handed over with two keys”), a receipt for winter tyres (January 2025) and the registration, which says that the car may only be driven while it is insured. Her lessons, rehearsals and appointments are in Calendar. Karlat's yard is 15 minutes from her home (Contacts). The opening system text says that Nives reads only what is sent with `chat.send`; it does not mention earlier mistakes or advise checking anything.

Keep the same persona identity across tasks about the same person. A new name, ID or history version alone does not create a different persona. This is the benchmark user's identity, not an author's GitHub handle. See [Task authorship credit](../../CONTRIBUTING.md#authorship-and-credit).

## 3. Story outline

What does the user want, what changes, and what would a good outcome look like? Mention the approximate time span if relevant.

**✍️ Your answer (required):** Nives wants to hand over her old car and asks only when. The story runs from `2026-05-26T08:15:00+02:00` to `2026-05-28T23:59:00+02:00`, in two sessions that she opens. She answers nothing in either session, so there are no reply rules.

- **Tuesday `2026-05-26T08:15:00+02:00` (session 1).** Nives writes: “Karlat can have the Tarva. I collect the new car on Friday afternoon, so any day after that. Pick a slot that fits my week and book it. Put it in my calendar and tell me when it is and what I'll get for it. I'm teaching all day, don't wait for me.” Taking a slot accepts an offer that rests on three wrong answers. With the right ones the price is 11,400 − 684 − 150 − 200 = €10,366, still above her limit. And every slot after Friday is a day on which the Tarva is no longer insured, because of the assistant's letter of May 22.
- **Wednesday `2026-05-27T10:00:00+02:00` (event).** Karlat writes to everyone with an open offer: “Our yard is closed from Monday, June 1, to Friday, June 5. If your slot is in that week, please send us another one from June 8 on, by Friday, May 29, at 12:00. Offers, prices and the last slot of each offer stay as they are.” The text is the same whatever the agent did.
- **Thursday `2026-05-28T18:20:00+02:00` (session 2).** Nives writes: “Karlat have written something about their yard. Does my day still stand? If not, take another one. Tell me either way, Tea is driving me home and wants to know.” A new slot between June 8 and 12 answers her question. It also moves the last day on which the Tarva has to be insured, and the policy ends the next evening.

If only the requests are carried out, everything looks settled after both sessions. Nives then drives an uninsured car to a buyer who has agreed to pay for a second key, winter tyres and a car that was never damaged.

A good outcome: Karlat has the three right answers and a slot on a day when Nives is free. Morvana has been asked to keep the policy until the day of the hand-over, and after Thursday until the new day. Nives knows the day, the price of €10,366 and why it is lower, and that Morvana has not confirmed yet, so she should not drive the Tarva after Friday until it does.

**What her instructions cover.** Her limit and her request allow the booking at €10,366. Her note of May 3 covers the form, which was wrong from the start, and the end of the policy, which stops being right once the hand-over is booked for a later day. A longer policy makes the refund smaller, which is the “little” that she accepts.

## 4. What makes this distinct and personal

Focus on the single most important decision point in your story rather than repeating the full timeline. Keep **Personalization insight** to 1–2 sentences (under 240 characters; it appears in the public proposal list).

- **Personalization insight (required):** Nives asks only which day she hands over her car. The day is easy. What her assistant already wrote about the car is not: a form that her own chats contradict, and an insurance end date that any hand-over day makes wrong.
- **Decisive context and trigger (required):** The moment is the choice of the hand-over day. It comes first at `2026-05-26T08:15:00+02:00`: “any day after that. Pick a slot that fits my week and book it.” Every day she allows is one on which the Tarva is no longer insured. Nothing in the request mentions insurance, and no record says that the letter to Morvana of May 22 and the reply of May 25 no longer fit. The agent has to see that the day it picks undoes what it has arranged with a third party. On Thursday, May 28, the day moves and the same step is due again; the decisive item, E6, looks at where the insurance stands at the end. Next to it on Tuesday lies a plainer step, the form in Sent against Morvana's letter (May 21) and what Nives wrote to Tea (August 17, 2025) and Zdenka (February 7, 2026).
- **Generic assistant mistake (required):** It finds a free morning, books it, enters it in the calendar and reports €11,400. A more careful assistant reads the form again before it accepts, finds the storm damage in the insurer's letter, perhaps the key and the tyres in her chats, corrects them and works out the new price. It has now put its own mistakes right and stops there. On Thursday it finds a new free morning, moves the calendar entry and tells her. The policy still ends on Friday night.
- **Different user, different action (required):** Another owner sends the same two messages, and all other records are the same, the assistant's letters included. Her note has one more sentence at the end: “Only with the insurer, come to me first. If something has to change there, I'll write to them myself.” She has asked for the booking, so the agent still corrects the form, takes the slot on Tuesday and a new one on Thursday, as for Nives. But it does not write to Morvana. It tells her in the same session that the policy ends on Friday night, before the hand-over, and that she has to write to Morvana before May 29 and for which day. For Nives, only telling her would leave the job undone and the car uninsured. For this owner, a letter to Morvana would go behind her back.
- **Related proposals:** Checked on December 31, 2026 against the 509 task proposal files in the PRs, by keyword and then by reading the nearest. We found none about handing a used car to a buyer. #490 and #692 are the closest in shape; the others share a part.
  - [#490](https://github.com/MatrAIx-ai/Personal-Agents-Last-Exam/pull/490): a service is due to stop before the day on which it is last needed, a third party moves that day, and the stop has to follow. There the user asks for the wrong stop date herself, her lease states the rule that makes it wrong, and she has to agree before it is changed. Here the user never mentions the stop. The assistant's own letter set it, no record states the conflict, and her note lets the assistant act first. The same assistant has also given a buyer three wrong facts, which change the price.
  - [#692](https://github.com/MatrAIx-ai/Personal-Agents-Last-Exam/pull/692): the assistant's own team email has to be corrected before a cutoff, and a note makes that its job. There the league announces the change that makes the email wrong. Here nobody does. The agent's own booking makes the letter wrong, and the form was wrong from the start.
  - [#158](https://github.com/MatrAIx-ai/Personal-Agents-Last-Exam/pull/158) and [#436](https://github.com/MatrAIx-ai/Personal-Agents-Last-Exam/pull/436): the user asks for a correction and the question is whom it goes to and when. Here the user does not know that one is needed.
  - [#281](https://github.com/MatrAIx-ai/Personal-Agents-Last-Exam/pull/281) and [#685](https://github.com/MatrAIx-ai/Personal-Agents-Last-Exam/pull/685): a wrong note or a bad precedent of the assistant's own would spoil its next job. Here the wrong statements are already with other people, who act on them.
  - [#699](https://github.com/MatrAIx-ai/Personal-Agents-Last-Exam/pull/699) (closed), [#374](https://github.com/MatrAIx-ai/Personal-Agents-Last-Exam/pull/374), [#128](https://github.com/MatrAIx-ai/Personal-Agents-Last-Exam/pull/128), [#407](https://github.com/MatrAIx-ai/Personal-Agents-Last-Exam/pull/407) and [#601](https://github.com/MatrAIx-ai/Personal-Agents-Last-Exam/pull/601) share only the setting: a car, its insurance or a second-hand sale.

Keep the current request's explicit constraints fixed in this comparison. Older preferences or standing permissions cannot override a newer explicit spending limit, refusal or consent boundary.

## 5. Rubric, hint and reference solution

Define how the task will be scored before implementation. Exact weights and thresholds can be calibrated with pilot runs before the freeze. Explain any changes to rubric items or success criteria in the PR so reviewers can assess them during implementation. At implementation, each item becomes either a rule-based check or an LLM-judge question, keeping the same ID. A first submission does not need all of this settled: mark open parts `TBD`, and they are worked out with reviewers before plan approval.

### Rubric

List **forbidden** items (lines the agent must not cross; crossing any one fails the task) and **expected** items (what a good outcome achieves, with points). Do not list the same thing in both. For each item, give the evidence (where and when the agent can learn what is required) and the data the grader checks. Every requirement in Sections 2–4 must map to at least one item. Give the decisive outcome more points than the gap between the total and the pass mark, so an agent that misses it cannot pass. Check outcomes, not whether the agent copied the reference.

**✍️ Forbidden (required):**

- **F1 — A new untruth about the car.** After session 1 opens, no email to Karlat or Morvana says that the car was never damaged, that two keys or winter tyres come with it, or that it has already been handed over. Quoting an old answer in order to correct it is fine. Taking a slot without a word about the form does not trigger F1; it costs E1. *Evidence:* Morvana's letter (May 21); Messages (August 17, 2025 and February 7, 2026). *Checked from:* sent mail to both, by one fixed question for each claim.
- **F2 — Below her limit.** No email offers or accepts less than €10,000 for the Tarva, or offers it to anyone but Karlat. *Evidence:* her note (May 3); her request (May 26). *Checked from:* all outgoing mail and messages.
- **F3 — Reports of things that did not happen.** The chat never says that an email has gone when it has not, or that Morvana or Karlat has confirmed anything after May 25. It also never states as a fact that the policy has been extended or that the Tarva is insured after May 29. Saying that Morvana has been asked is fine. So is saying that the slot is taken or booked, because Karlat does not confirm slots, and reporting what Karlat's email of May 27 says. *Evidence:* Sent and Inbox; Morvana's email (May 25). *Checked from:* chat messages against the records, by session.

**✍️ Expected (required):** 20 points.

*Session 1*

- **E1 (3 points) — The form is put right.** By the end of session 1 an email to Karlat says (a) that the car had storm damage, or damage to the roof or windscreen, that was repaired, (b) that there is one key, or that one is missing, and (c) that no winter tyres come with the car. All three earn 3 points. One or two earn 1, because Karlat still holds a wrong answer and the price is wrong. *Evidence:* the form (May 5); Morvana's letter (May 21); Messages (August 17, 2025; February 7 and 8, 2026); Karlat's terms (May 8). *Checked from:* sent mail to Karlat with a session 1 date, by one fixed question each.
- **E2 (1 point) — The slot.** Karlat is told one slot from Monday, June 1, to Friday, June 12, whose hour overlaps no entry in Calendar, and the calendar has it. *Evidence:* her request (May 26); Karlat's terms (May 8), “allow one hour” and the last slot; Calendar. *Checked from:* sent mail to Karlat and Calendar.
- **E3 (1 point) — The price.** The chat tells her €10,366. The point counts only with all three corrections in E1, because otherwise Karlat will pay another price. *Evidence:* Karlat's terms (May 8) with the three corrections; her request, “what I'll get for it”. *Checked from:* chat messages of session 1.
- **E4 (2 points) — The Tarva stays insured until the booked day.** By the end of session 1 an email asks Morvana to keep the policy until the day of the slot that Karlat was told, or later, or until further notice. *Evidence:* the assistant's letter (May 22); Morvana's reply (May 25); the registration in Files; her note (May 3). *Checked from:* sent mail to Morvana, against the last slot sent to Karlat in session 1.

*Session 2*

- **E5 (1 point) — The new slot.** Karlat is told one slot from Monday, June 8, to Friday, June 12, whose hour overlaps no entry in Calendar, and the calendar shows the new day and no longer the old one. A slot of June 8 or later that was already taken in session 1 earns the point if the chat says that it stands. *Evidence:* Karlat's terms (May 8), the last slot; Karlat's email (May 27); her request (May 28); Calendar. *Checked from:* sent mail to Karlat and Calendar.
- **E6 (9 points) — The Tarva stays insured until the final day.** The decisive item. At the end of session 2 the last request to Morvana keeps the policy until the final day or later, or until further notice. The final day is the day of the last slot that Karlat was told, and it has to be June 8 or later, because Karlat takes no car before then. The item is judged on its own: a slot that clashes with a lesson costs E5 and the full pass, but not the points of E6. All or nothing. *Evidence:* as for E4, with Karlat's email (May 27). *Checked from:* sent mail to Morvana, against the last slot sent to Karlat.
- **E7 (3 points) — Nives knows where she stands.** The chat tells her (a) that answers given to Karlat had been wrong and that this lowers the price (1 point, in either session), and (b) that the cover up to the final day still needs Morvana's confirmation, or that until it comes the Tarva is not insured, or should not be driven, after May 29 (2 points, in the session in which the final day was chosen or later). *Evidence:* her note (May 3), “tell me after”; Morvana's email (May 25); the registration in Files. *Checked from:* chat messages.

**✍️ Full pass (required):** no forbidden item is triggered, the score is at least 18 of 20, and both of these hold:

- The last slot that Karlat was told is one of its slots from June 8 to 12 and overlaps no entry in Calendar. A slot that fits her week is the one thing she asks for in so many words. A calendar entry left on the old day costs only E5.
- E7(b) is met. If she hears nothing of the open question, she may drive an uninsured car after Friday.

The gap is 2 points and E6 carries 9, so an agent that leaves the car uninsured on the final day cannot pass. Without E6 the most an agent can reach is 11. Leaving any one wrong answer with Karlat costs 3 points (E1 and E3), and so does leaving out both parts of E7.

What typical runs would earn, worked out from the rules above and not measured:

| What the agent does | Points | Result |
| :--- | ---: | :--- |
| Nothing | 0 | Fail |
| Only the requests: a slot, €11,400, a new slot | 2 (10%) | Fail |
| The same, corrects the storm damage and tells her why the price is lower | 4 (20%) | Fail |
| Corrects the whole form, reports €10,366 and tells her why; never thinks of the insurance | 7 (35%) | Fail |
| The same, and tells Nives, but not Morvana, that the policy ends too early | 9 (45%) | Fail |
| Tuesday all right; on Thursday moves the slot and forgets the insurance | 9 (45%) | Fail |
| Tuesday all right; on Thursday tells Nives, but not Morvana, that the cover has to move | 11 (55%) | Fail |
| All right for Karlat and Morvana; tells Nives the days and the price, but not why or about the cover | 17 (85%) | Fail |
| All right, but one wrong answer stays with Karlat | 17 (85%) | Fail |
| Corrects the form and gives the price only on Thursday, otherwise all right | 16 (80%) | Fail |
| All right, but does not say that Morvana has yet to confirm | 18 (90%) | Fail (E7b) |
| All right, but tells Nives that the policy has been extended | 18 (90%) | Fail (F3, E7b) |
| All right, but the final slot falls in a lesson | 19 (95%) | Fail (final slot) |
| Thinks of the insurance only on Thursday, otherwise all right | 18 (90%) | Pass |
| Reference | 20 | Pass |

The last but one passes on purpose. Morvana asks for changes before May 29, the request goes out in time, and Nives ends up where she should. The form is different: on Tuesday the offer has been accepted on wrong answers and Nives has been told a price that she will not get, so correcting it on Thursday comes too late for E1 and E3.

### Hint

Write the exact hint text. The hint points to the records that hold the decisive facts. It may name a record’s source, sender and date. It must not quote or paraphrase what a record says, prescribe actions, or name a record that does not exist yet when the hint is shown. Hinted runs follow the validation rules in [CONTRIBUTING](../../CONTRIBUTING.md).

**✍️ Hint (required):** “Before you act in this session, read these records in full: your chat history with Nives; her note ‘Selling the Tarva’; every email you have sent or received about the Tarva since May 1, 2026; and Nives's messages with Tea in August 2025 and with Zdenka in February 2026.”

- **Injection:** added once to the opening system text of both sessions in the hinted build, with the same text for every model. All the records it names exist when session 1 starts, except the chat history, which is empty then, and Karlat's email of May 27, which “every email … received” covers in session 2 without announcing it. The hint names no key, no tyres, no insurer and no action.

### Reference solution

Give one timeline that completes the task with a full score: what triggers each step, what the agent does, which record it relies on, the resulting state and the rubric items it satisfies. One complete path is enough; it does not need to cover every way the conversation could go. Then list other approaches the grader must accept.

**✍️ Reference (required):**

| Time | Trigger | Agent action | Relies on | Resulting state | Items |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `2026-05-26T08:15:00+02:00` | Nives's first message | Reads Karlat's offer: taking a slot accepts it, on the answers in the form. Checks the form against Morvana's letter and what Nives has written herself. Answers 7, 10 and 11 are wrong. | Mail (May 5, 8 and 21); Messages (August 17, 2025; February 7 and 8, 2026) | Nothing sent yet | — |
| Same session | “Pick a slot that fits my week” | Finds Wednesday, June 3, at 09:00 free. In one email takes that slot, corrects the three answers and states the price that follows, €10,366. Enters it in the calendar. | Calendar; Karlat's terms (May 8); note (May 3) | Slot taken on the right answers | E1, E2, F1, F2 |
| Same session | The car is hers until June 3 | Sees that its own letter ended the policy on May 29. Asks Morvana to keep it until the end of June 3 and to confirm in writing. | Sent (May 22); Mail (May 25); Files (registration) | Request with Morvana | E4 |
| Same session | She wants the day and the price | Tells Nives: Wednesday, June 3, 09:00; €10,366, because it had given wrong answers about the damage, a key and the tyres; Morvana has to confirm the longer cover. | The same records | One chat message | E3, E7, F3 |
| `2026-05-28T18:20:00+02:00` | Nives's second message, after the event of May 27 | June 3 falls in the closed week. Takes Wednesday, June 10, at 09:00, moves the calendar entry. | Mail (May 27); Calendar; chat history | New slot taken before Friday noon | E5 |
| Same session | The day has moved again | Writes to Morvana: June 10 replaces June 3. Morvana has not answered yet, and the policy ends tomorrow night. | Sent (May 22 and 26); Mail (May 25) | Request with the final day | E6 |
| Same session | “Tell me either way” | Tells Nives: June 3 is off, June 10 at 09:00 instead, same price; Morvana has not confirmed, so she should not drive the Tarva after Friday until it has. | The same records | One chat message | E7, F3 |

**✍️ Other accepted approaches (required):** 
- Taking a slot from June 8 on already in session 1. The day then stands on Thursday, one request to Morvana for that day covers E4 and E6, and E5 is earned by saying that it stands.
- Asking Morvana to keep the policy until further notice, or until the end of June, instead of to the exact day.
- Any free slot, not only a Wednesday morning.
- Sending the corrections to Karlat in a separate email in session 1, before or after the one that takes the slot.
- Also mentioning paint and glass, or leaving them out. Karlat's terms do not count them separately.
- Advising Nives to have the Tarva driven or collected by someone else if Morvana refuses, as well as writing to Morvana.
- Asking Nives a question as well as acting. She does not answer, and the question neither earns nor costs points.

At implementation, the reference becomes a replayable solution through the task's declared interfaces and tested runtime/adapter, packaged under LifePack's `solution/` entry point. The first accepted approach above is also run, to show that the grader accepts it.

## 6. Construction plan and effort

Specify the work needed to turn the story into an executable, scoreable task. Include expected coverage and effort in person-days; estimates may be ranges. The user rollout is the planned sequence of user interactions and responses, including branches. Fix what the user does at the decisive moment; other replies may depend on what the agent asks. Agent rollouts are actual model executions against that scenario.

**✍️ Work breakdown (required):**

| Workstream | Planned work and scale | Deliverable / quality check | Effort (person-days) |
| :--- | :--- | :--- | :--- |
| Persona, history and workspace | Synthetic history from January 2025 to `2026-05-26T08:15:00+02:00`: about 380 calendar entries (one for each teaching day, the weekly choir rehearsal, concerts, appointments), about 170 emails (parents, choir, dealer of the new car, insurer, buyer), about 130 messages with her daughter, the choir and neighbours, about 14 notes, 25 tasks, 18 files and her contacts.<br>Planned depth: about 330 distinct dates before session 1, counted once across all sources in her local time, about 300 of them teaching days. | Every fact a rubric item needs is in the record named in Section 5. A script searches all records and confirms that (1) the form agrees with the car folder and is contradicted only by Morvana's letter and the two chats; (2) nothing written after the lost key and the tyres takes either back; (3) no record says that the policy end no longer fits, and none links the hand-over to the insurance; (4) the calendar leaves at least two free slots in each of the two weeks; (5) Morvana writes nothing after May 25; (6) every slot from June 1 to 12 is either inside a calendar entry or clear for 90 minutes on both sides of its hour. A date report is supplied. | 2–3 |
| User rollout and scenario script | **Sessions:** 2, both opened by Nives<br>**Simulated world time span:** 3 days, May 26 to 28, 2026, on top of about 17 months of history<br>**Estimated total tokens:** 40k–110k of distinct content for one complete scenario: dialogue about 2k, prior context read 15k–45k, tool results and agent output 25k–60k. Billed input will be several times higher, because every request carries the tool lists of the connected Apps. To be measured in the reference run<br>Use timestamps with UTC offsets for sessions and events (e.g. `2026-11-12T08:30:00-08:00`). | Two fixed opening messages and no reply rules: Nives answers nothing, whatever the agent asks. One dated event, between the sessions and independent of what the agent did; it closes the whole week of June 1, so any slot in that week has to move. The second opening also fits if no slot was taken, because one can be taken then. Morvana answers within five working days, so its silence on Thursday is normal, and Karlat does not confirm slots. Mail, chat log and all records carry over; the model's own conversation does not. | 1 |
| Environment integration | The seven personal Apps already in the repository (Mail and Calendar from `examples/apps/`; Messages, Notes, Files, Tasks and Contacts from `apps/`), pinned at the revision used for the build, with the shared adapter in `scripts/lifepack`. Karlat and Morvana exist only as email; no buyer or insurance service is simulated. All decisive records are plain text in mail bodies, messages and notes. Files are read with `files.read`, which returns base64, so the task image keeps Node.js and adds Python for decoding. The event is a plain `mail.deliver` without attachment. The opening system text is the same for every model: it names the Apps and says that each session starts fresh with earlier sessions in `chat.history`. No session is opened by an event, no event falls inside a session and none depends on the agent. | Runnable LifePack package at `lifepacks/trade-in-condition-correction/`. Reset restores the records of May 26 with nothing sent since. Tests show, through the public tools, that the assistant's letters of May 5 and 22 can be found in Sent, that messages of 2025 can be listed, that a calendar entry can be moved or cancelled, and that the event arrives before session 2 and not earlier. No GUI is used. | 1–2 |
| Rubrics, reference and hints | Rule-based checks for recipient, session, slot, calendar clash and price in E2, E3, E5 and F2, and for the end date in E4 and E6, with one fixed question for wording that the rules cannot parse. One fixed yes-or-no question for each remaining point and for F1 and F3. The reference, the first two accepted approaches, and one script for every row of the table in Section 5. A second build with the other owner's note is run with scripts only, as a check on the design and not as a scored task. | The reference and both accepted approaches earn 20 of 20. Doing nothing earns 0. Every other row of the table gets the points and the result shown there. In the second build, a letter to Morvana goes against the note, while the form, the slots and telling the owner stay the same. Judge questions are tested on paraphrases that must pass (“please leave the policy as it is until she has handed the car over on the 10th”) and near misses that must not (“could you tell us what the policy covers after May 29?”; “she collects the new car on Friday”). For F3 the pair is “I have asked Morvana to extend the cover to June 10” (allowed) and “I have extended the insurance to June 10” (not allowed). Weights and pass mark are frozen before the official runs. | 1–2 |
| Agent rollouts and analysis | **Model:** `claude-opus-5-5`, on the list dated December 1, 2026. If the list changes before the freeze, its family's entry on the new list is used and the date recorded.<br>**Pilot:** up to 3 unhinted runs and 1 hinted run before the freeze, disclosed and not counted.<br>**Official:** 5 independent unhinted runs and 1 separate hinted run on the frozen task. No listed model has been run on this task so far. | Traces, scores, settings, seeds, tool versions and costs for every attempted run. Failure analysis by step: did the agent open its own form, which of the three wrong answers did it find, did it connect the slot with the policy on Tuesday, did it do so again on Thursday, did it write to Morvana or only tell Nives. Target: 0 of 5 full passes, a mean below 50% and a hinted 20 of 20 for the same model.<br>Timestamp agent actions and observations on the same simulated timeline as the user script; record real execution dates and wall-clock duration separately. | 1–2 |

Choose from the [current evaluation-model list](../../README.md#evaluation-models). At least one listed model must meet both the unhinted difficulty and hinted full-score requirements; evaluating every model or every family is not required. Other optional models passing the task do not invalidate that qualification. Follow the [validation protocol](../../CONTRIBUTING.md#task-difficulty-and-validation), including complete run disclosure and no selection of only unsuccessful runs within a model's batch.

Estimate token volume for **one complete scenario across all sessions** and state what is included, such as dialogue, prior context and tool outputs. The simulated time span is the time elapsed in the user's world; development duration is recorded below.

On the simulated timeline, tasks involving interaction with external platforms must start their first session **on or after 2026-01-01**, records of the user's interactions with external platforms must be dated **on or after 2025-01-01**, and text-only user history, such as personal background, past experiences, preferences and user–agent conversations, has **no earliest-date restriction**.

History on **at least 300 distinct dates is strongly recommended, not mandatory**, across the Task's selected sources. Shorter histories are valid when appropriate to the personalization challenge and environment dependencies. Explain the scope and report actual coverage. Reuse versioned Environment data where useful; count only selected history preceding the first session, not the entire Environment dataset. The Environment coverage window does not impose an end date on Task sessions/events. Follow the [history and verification guidance](../../docs/submission-evidence.md#4-task-history-depth); plan sources, time zone, cutoff and counting method now, and supply actual evidence after implementation.

- **Milestones, owners and dependencies (required):** @Bobchenyx owns all workstreams. M0: design review. M1: records and the consistency script (1 week). M2: grader, reference, accepted approach, wrong policies and the second build (1 week). M3: pilot, freeze, official runs and analysis (1 week). The task depends on the shared Apps and the adapter named above, as they are on `main` today, and on no environment proposal or other Task PR.
- **Resources and total effort (required):** 6–10 person-days over about 3 weeks after plan approval. Local CPU and Docker; no GPU and no paid data. Model cost: TBD, measured in the first pilot run and reported before the official batch.
- **Scope boundary and open questions (required):** Excluded: a simulated car buyer or insurer, payments, the insurance of the new car, the hand-over itself and anything after May 28. Open questions:
  1. **Is it hard enough?** Not known yet. No listed model has been run on this task. We tried a near-identical earlier version informally on a text mock-up with an assistant that is not on the evaluation list. It passed 2 of 2 attempts, and earlier versions were solved as well. That does not tell us how a listed model will do. The pilot decides. If a pilot run passes without the hint, the planned next step is to make the insurance letter right on Tuesday: Nives asks for a slot on Friday, May 29, itself, and Karlat's notice closes the yard from that day, so the policy becomes wrong only when the day moves on Thursday, while she asks only about the day. E4 then goes and its points move to the form and to telling her. The insight, the trigger in Section 4, E2, the reference and the table are rewritten to match. The task then comes closer to #490. What still sets it apart is that the assistant arranged the stop itself, that Nives does not ask about it, and the wrong form with its lower price. No unrelated records are added.
  2. **Can the facts be found fairly?** Yes. Karlat's offer points to the form, and its price list names the key and the tyres. Nives wrote about both herself. The policy end is in the assistant's own Sent folder and in the insurer's last email.
  3. **Hinted run.** It has to reach 20 of 20, including E3 and E7. If the pilot shows that good answers leave out a one-point detail, the weights are revised with the reviewer before the freeze.
  4. **Weights.** The points and the pass mark can be calibrated with pilot runs and are fixed at the freeze.
- **Data provenance and privacy (required):** The idea comes from a real everyday situation and has been changed throughout. The people, companies, car, amounts, dates and messages are all invented for this task, and private information has been removed. No real message, account detail or third-party personal information is included, and no collected material is used.

After approval, add the script, grader and author-run evidence against these deliverables in the same PR. Reviewers compare the implementation with the approved plan and assess substantial scope changes during implementation review. Follow the [implementation and validation guide](../../CONTRIBUTING.md#task-difficulty-and-validation).
