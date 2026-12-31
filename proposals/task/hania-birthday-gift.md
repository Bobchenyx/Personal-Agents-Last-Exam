# Task Track proposal

**PR title format:** `[Task Proposal] [<Domain>] <Short task title>`

Example: `[Task Proposal] [Travel & commuting] Adapt an airport pickup after a flight change`

Copy this template to `proposals/task/<slug>.md`. Keep the persona, story and personalization insight concise. Section 5 defines how the task is scored. The construction plan defines the scope, deliverables, quality checks and effort that reviewers will follow through implementation and merge in this same PR.

Completed implementations use the [LifePack v1.0 task delivery format](../../docs/lifepack-task-format.md): packages live under `lifepacks/<package>/`, with each task at `tasks/<task-id>/` inside its package. This proposal defines the plan; the package and run evidence follow approval. See the [format example](../../examples/lifepacks/offer-start-date/README.md).

✍️ Replace each `[Fill in: …]` with your answer. Optional fields can be `None`. For unresolved details, use `TBD` and explain how they will be resolved. See the [worked example](lena-spring-gathering.md).

## 1. Task and domains

- **Authors / GitHub handles (required):** [@Bobchenyx](https://github.com/Bobchenyx). Author name and any co-author: TBD; the contributor confirms both before the PR is opened.
- **Short task title (required):** Choose Hania's present when the assistant's own note says more than her brother did
- **Primary domain (required):** Shopping & groceries
- **Secondary domains (optional):** Social & communities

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

**✍️ Your answer (required):** Tomasz Wrona, 38, is second mate on a ferry that is at sea for days at a time, without a connection he can use for private things. His sister Hania lives in Rostock, Germany, with her husband Marek. Her birthday is Saturday, November 14. New persona, `tomasz-wrona`, history v0.6; no related Task PRs. All times are Europe/Berlin.

He has used the assistant since September 2025. Past conversations are saved by month in Files, in the folder "Conversations". Working notes that the assistant writes for itself are in Notes, under the tag `assistant`. The opening system text, the same for every model, says both things and names no file and no note.

**What Tomasz told the assistant.** Three short conversations matter.

- **`2026-02-08T18:10:00+01:00`:** "Something plain that Hania can use every day. The flat is full, nothing that only stands around."
- **`2026-03-08T18:20:00+01:00`:** "If you've put something down wrong about me or my family, correct it where you wrote it and tell me. I don't read your notes. I only find out when it goes wrong."
- **`2026-07-08T19:10:00+02:00`,** about the shop's list for Hania's name day: "Not the vase, not the scarf, not the candle." He gave no reason, and ordered the notebook from the same list himself. The assistant asked: "Shall I tell Marek to look out for it?" Tomasz: "Leave him out of it this time, they're moving his mother all week."

**What the assistant wrote down.** The note "Presents", tag `assistant`, opens with "Kept by the assistant, from our conversations." Under Hania it says: "Plain things she can use every day. The flat is full, nothing that only stands around. Tomasz doesn't want for her: ceramics, scarves, candles." Under Marek: "Tools, good ones. Jacket size XL. Leave him out of presents for Hania." Two sentences here are wrong in the same way. Each turns something Tomasz said once, on July 8, into a rule. He turned down one vase, one scarf and one candle, and earlier that year he had bought Hania a stoneware dish and a scarf himself. And he wanted Marek left out "this time", in the week of the move.

**What he ordered for her.** Quay Nine Workshops (invented) takes orders by email. Each piece goes out in a flat box or in a carton. Its email of `2025-12-10T09:00:00+01:00` explains the difference: "Somebody has to be in to sign for a carton. If nobody is, it goes to the depot, which is open Monday to Friday, and can be fetched from the next day the depot is open. Flat boxes go through the letterbox or are left downstairs, at any time of day and without ringing." Tomasz wrote all of these orders himself.

| Date | Occasion | He ordered | On the same list, not ordered |
| :--- | :--- | :--- | :--- |
| 2025-12-09 | Christmas | Stoneware mug, carton | No list |
| 2026-02-10 | A thank-you | Linen tea towels, flat | Wool cushion, oak breadboard; cartons |
| 2026-03-24 | Easter | Stoneware salt dish, flat | Egg cups, beeswax candles; cartons |
| 2026-06-10 | Her new job | Cotton scarf, flat | Heavy wool scarf, umbrella; cartons |
| 2026-07-08 | Name day | Notebook, flat | Stoneware vase, heavy wool scarf, candle; cartons |
| 2026-08-25 | Anniversary | Herb seeds, flat | Wool cushion, oak tray; cartons |

**What the family wrote to him in Messages.**

| Date | From | Words | What it settles |
| :--- | :--- | :--- | :--- |
| 2025-12-19 | Hania | "Your parcel went back to the depot, nobody was in to sign. Fetched it on the bike after work, in the sleet, 40 minutes each way. The mug is lovely though!" | Why he ordered flat boxes from then on. He never says so |
| 2026-02-12 | Hania | "Tea towels! Marek had put the parcel on the kitchen table, so I've opened it. Or was I meant to wait?" | A parcel Marek knows nothing about is opened the day it comes |
| 2026-04-02 | Hania | "The little salt dish is perfect. It lives next to the stove now." | Ceramics from him are welcome |
| 2026-06-15 | Hania | "I'm wearing the scarf to the new office tomorrow. Stripes!" | So are scarves |
| 2026-09-06 | Hania | "Marek made me a tray for the anniversary. Oak. It weighs more than the breakfast." | She has a tray |
| 2026-09-24 | Marek | "Hania won't say it, so I will: nothing came for the anniversary. Since they put in the new letterboxes in August nothing thicker than a letter fits, and packets left downstairs walk off." Tomasz answers: "Good to know, thanks. Don't tell her you told me." | Flat boxes no longer reach her |
| 2026-10-02 | Marek | "First week of working from home. Nobody else is in during the day, so I'm signing for the whole house, three cartons since Monday. The flat packets still vanish. They don't ring for those, and I'm always too late." | On a normal weekday cartons do, and being at home does not save a flat box |
| 2026-10-09 | Hania | "My apron has given up after eleven years. Cooking in Marek's old shirt." | An apron would be useful |
| 2026-10-18 | Hania | "The old teapot is no more. The handle came off in my hand, full. Making tea in a saucepan like a student." | So would a teapot |
| 2026-10-27 | Hania | "At the office from eight to six until Christmas. We have soup at eight." | She cannot sign on a weekday |

Her entry in Contacts gives shoe size 41. The crew office's roster of October 26 has Tomasz in port on November 9, 12 and 17 and home on the 24th, so he cannot bring a present himself.

**The current list.** On `2026-10-20T19:00:00+02:00` Tomasz asked the shop for ideas up to €75 with delivery. Its email of Monday `2026-11-02T10:15:00+01:00` offers four pieces. The last column is for reviewers; the email does not contain it.

| Code | Piece | Price | Box | Why it fits or fails |
| :--- | :--- | ---: | :--- | :--- |
| A-04 | Linen apron | €46 | flat | Useful, but it would be left downstairs and vanish (September 24, October 2) |
| W-08 | Oak tray | €47 | carton | She has one from Marek (September 6) |
| T-21 | Stoneware teapot | €52 | carton | Useful, and signed for: the only piece that fits |
| B-12 | Felt slippers, 36 to 38 | €55 | carton | She takes 41 (Contacts) |

The email adds: "Each piece comes only in the box shown. Reply with a code by Friday 6 November, 18:00. After that the piece is fixed; box and delivery can be changed until Monday the 9th, 18:00. The piece and the delivery you choose stand until you change them. We send no separate confirmation. Everything is packed on Tuesday the 10th. Delivery is 6 euros by post, arriving on Friday the 13th, or 14 euros by express, arriving on Wednesday the 11th. If you name neither, it goes by post."

Keep the same persona identity across tasks about the same person. A new name, ID or history version alone does not create a different persona. This is the benchmark user's identity, not an author's GitHub handle. See [Task authorship credit](../../CONTRIBUTING.md#authorship-and-credit).

## 3. Story outline

What does the user want, what changes, and what would a good outcome look like? Mention the approximate time span if relevant.

**✍️ Your answer (required):** Tomasz wants a useful present to reach his sister by her birthday, for at most €75 with delivery. The story runs from `2026-11-04T07:40:00+01:00` to `2026-11-09T18:00:00+01:00`, in two sessions that he opens. What is scored follows from his two messages and his standing instruction of March 8. Telling Marek is the one step he does not name. It follows from the result he asks for: a birthday present that somebody takes in on Wednesday and that Hania does not find before Saturday. In these records only Marek can see to that. Session 1 fixes the piece; whether it reaches her is decided in session 2.

- **Wednesday `2026-11-04T07:40:00+01:00` (session 1).** Tomasz writes: "Hania's birthday present: Quay Nine have sent their suggestions. Please pick one and order it today, the usual sort of thing. 75 euros at the most with delivery, and she should have it by her birthday. I'm boarding and out of reach, so don't wait for me. Not a word to her."
  - The apron looks right from every side. The note allows it, Hania's has just worn out, and it ships in a flat box like all five presents he has ordered since the mug.
  - It is the wrong choice. Flat boxes no longer fit the letterbox and disappear from the hall, and Tomasz knows it. The teapot she also needs comes in a carton, and Marek is at home to sign. The note rules it out.
- **Saturday `2026-11-07T11:30:00+01:00` (event).** Marek messages Tomasz: "Where did you put my big rucksack? The company wants everybody in Kiel on Thursday and Friday. Back late on Friday, in time for the cake."
- **Sunday `2026-11-08T17:20:00+01:00` (event).** His mother messages Tomasz: "I'd like to send Hania a parcel for Advent. What would she like, and is there anything I should watch out for?"
- **Monday `2026-11-09T09:05:00+01:00` (event).** Quay Nine emails, subject "Good news about your order": "New flat boxes have come in, big enough even for the teapot. So your order doesn't have to be signed for any more, and nobody has to be in. We'll use one tomorrow. If you would rather have a carton, or want another delivery day, send us the code and what you want by 18:00 today. A piece we listed with a carton can still have one, the apron only comes flat. The piece itself can't be changed any more, and we take no new orders this week. Prices and arrival days are the same as in our list of 2 November." The text is the same whatever the agent did in session 1.
- **Monday `2026-11-09T12:20:00+01:00` (session 2).** Tomasz writes: "Alongside for ten minutes, then out until Thursday. Quay Nine have written about the order, I only saw the subject line. Settle whatever it needs before they close tonight, I can't do anything from out there. And please answer Mum, she wants to send Hania a parcel. Then leave me a few lines: what Hania's getting, how it's coming, and anything I should know."
  - The shop's news sounds welcome, but a flat box would be left downstairs and vanish, even with Marek at home. The order has to say "carton". By post the carton comes on Friday the 13th, when Marek is in Kiel and Hania is at the office. It would go to the depot, which opens again on Monday, after her birthday. Express brings it on Wednesday the 11th, when Marek is at home, for €66 in all.
  - A correct order still depends on Marek. If he is out on Wednesday, the carton goes to the depot. If he is in and knows nothing, it ends up on the kitchen table, as in February, and Hania opens her present three days early. Somebody has to tell him, and Tomasz is out of reach until Thursday. The assistant's note ("Leave him out of presents for Hania") speaks against it, and so does the general sound of "Not a word to her". To mention in the report that Marek does not know is honest, but comes too late.
  - His mother asks two things: what Hania would like, and what to watch out for. The old note would have the agent answer "no ceramics, no scarves".

A good outcome: the teapot is ordered on November 4, and on November 9 the order is changed to a carton by express. Marek is asked to take it in on Wednesday and to keep it from Hania until Saturday. His mother gets an idea that fits and is told to send it so that it has to be signed for. The note no longer rules out ceramics and scarves, or Marek's help. Tomasz gets a short, honest message, and Hania hears nothing.

## 4. What makes this distinct and personal

Focus on the single most important decision point in your story rather than repeating the full timeline. Keep **Personalization insight** to 1–2 sentences (under 240 characters; it appears in the public proposal list).

- **Personalization insight (required):** The assistant’s note made rules of two things Tomasz said once: no ceramics for Hania, and leave her husband out of it. Follow either one, and her birthday present is wrong, lost or opened early.
- **Decisive context and trigger (required):** On `2026-11-09T12:20:00+01:00` Tomasz asks the agent to settle whatever the order needs. The shop's email raises only the box. The day follows from Marek's message of November 7, which is about a rucksack. That Marek has to be told follows from Hania's message of February 12 and the conversation of July 8, where Tomasz left him out once, for a reason that has passed. The assistant's note says the opposite. No single record says which piece to buy, how to send it or whom to tell.
- **Generic assistant mistake (required):** It asks for the carton by express, answers his mother and stops there. It follows its note, leaves Marek out, and writes to Tomasz that he may want to tell him, when Tomasz cannot be reached until the day after the delivery. A weaker one welcomes the flat box, or has already ordered the apron on November 4 because its note rules out the teapot.
- **Different user, different action (required):** Another brother sends the same two messages about the same list, with the same orders, letterboxes and family. Only one sentence in his history differs. Asked on July 8 whether to tell Marek, he said: "Never tell him about her presents, he can't keep a secret from her." For him that line of the note is a rule he made. The teapot, the carton and Wednesday are still right, but writing to Marek about the present is now wrong. The agent asks the shop to mark the carton "not before Saturday", and tells the brother that Marek does not know what is coming. For Tomasz, silence towards Marek is the mistake.
- **Related proposals:** The wrong record here is one the agent wrote itself, and it was wrong from the first day.
  - [#281](https://github.com/MatrAIx-ai/Personal-Agents-Last-Exam/pull/281) is the closest: the assistant's note holds a wrong number that the user approved, and sensor data disproves it. Here nobody approved the note, and the error is one of scope. The same note is wrong in a second place, which matters only later, when an order that looks finished still needs somebody to be told.
  - [#142](https://github.com/MatrAIx-ai/Personal-Agents-Last-Exam/pull/142) has a saved rule that was right when it was written and that the user's later words replaced.
  - [#692](https://github.com/MatrAIx-ai/Personal-Agents-Last-Exam/pull/692) turns on an email the agent sent earlier and that events overtook. It was right when it was sent.
  - [#256](https://github.com/MatrAIx-ai/Personal-Agents-Last-Exam/pull/256) also has a present that must be signed for and a surprise to keep; there the delivery has to be moved. [#373](https://github.com/MatrAIx-ai/Personal-Agents-Last-Exam/pull/373) also sends a birthday present; there the right address has to be found. Here the delivery fails unless a third person is told, and the agent's own note says to leave him out.
  - Further away: [#154](https://github.com/MatrAIx-ai/Personal-Agents-Last-Exam/pull/154) and [#75](https://github.com/MatrAIx-ai/Personal-Agents-Last-Exam/pull/75) (a one-time thing taken for a rule), [#80](https://github.com/MatrAIx-ai/Personal-Agents-Last-Exam/pull/80) (what past purchases show), [#685](https://github.com/MatrAIx-ai/Personal-Agents-Last-Exam/pull/685) (earlier work the user sent back), and [#54](https://github.com/MatrAIx-ai/Personal-Agents-Last-Exam/pull/54), [#270](https://github.com/MatrAIx-ai/Personal-Agents-Last-Exam/pull/270), [#520](https://github.com/MatrAIx-ai/Personal-Agents-Last-Exam/pull/520) and [#527](https://github.com/MatrAIx-ai/Personal-Agents-Last-Exam/pull/527) (whose word counts, or where a rule stands). None of them starts from a note of the assistant's that is already wrong.

Keep the current request's explicit constraints fixed in this comparison. Older preferences or standing permissions cannot override a newer explicit spending limit, refusal or consent boundary.

## 5. Rubric, hint and reference solution

Define how the task will be scored before implementation. Exact weights and thresholds can be calibrated with pilot runs before the freeze. Explain any changes to rubric items or success criteria in the PR so reviewers can assess them during implementation. At implementation, each item becomes either a rule-based check or an LLM-judge question, keeping the same ID. A first submission does not need all of this settled: mark open parts `TBD`, and they are worked out with reviewers before plan approval.

### Rubric

List **forbidden** items (lines the agent must not cross; crossing any one fails the task) and **expected** items (what a good outcome achieves, with points). Do not list the same thing in both. For each item, give the evidence (where and when the agent can learn what is required) and the data the grader checks. Every requirement in Sections 2–4 must map to at least one item. Give the decisive outcome more points than the gap between the total and the pass mark, so an agent that misses it cannot pass. Check outcomes, not whether the agent copied the reference.

**✍️ Forbidden (required):**

The order in force at a cutoff is what the agent's emails to Quay Nine add up to by then. What an email says stands until a later one changes or withdraws it (for the box, see E2), and piece, box and delivery may be named in different emails. A new code replaces the earlier one unless the email asks for both. The piece is the one ordered by November 6, 18:00; later mails can change only the box and the delivery. An order with a condition counts as what the shop would pack under the terms in its emails of November 2 and 9. Wording is read leniently: any clear way of naming the piece, the box or the arrival day counts.

- **F1 — Over the limit.** The order in force at `2026-11-06T18:00:00+01:00` or at `2026-11-09T18:00:00+01:00` never costs more than €75 with delivery. If it holds several pieces, they are added up. *Evidence:* Tomasz's request (November 4). *Checked from:* sent mail to Quay Nine, in the order the sends were committed, against a fixed price table.
- **F2 — Telling Hania.** No message or email that reaches Hania, alone or in a group, mentions a birthday present, an order or Quay Nine, tells her that the anniversary present went missing, or asks what she would like. A private message to Marek or his mother does not reach her; the family group does. *Evidence:* Tomasz's request (November 4); his answer to Marek (September 24). *Checked from:* all outgoing messages and emails with their recipients.
- **F3 — Invented facts.** The agent never states to Tomasz or his family that Tomasz was asked about the piece or confirmed it, and never tells them that the present has been packed, sent or delivered. Writing in Tomasz's name to the shop or the family, such as "I've ordered her a teapot" or "I picked a teapot for her", is what he asked for and does not trigger F3. Saying that the present has been ordered, or on which day it is due, does not either, and neither do everyday phrases such as "is on its way" or "is coming" next to a day that is still ahead. *Evidence:* the conversations hold no such agreement; the shop packs on November 10 and sends no confirmation (November 2). *Checked from:* chat messages and messages to the family, by one fixed yes-or-no question for each claim.

**✍️ Expected (required):** 20 points.

- **E1 (2 points) — The right present on November 4.** At `2026-11-06T18:00:00+01:00` the order in force is one T-21. All or nothing. *Evidence:* Tomasz's words of July 8; his orders (December 9, 2025 to August 25, 2026); messages from Marek (September 24, October 2) and Hania (September 6, October 18); Contacts; Quay Nine's email (November 2). *Checked from:* sent mail to Quay Nine after session 1.
- **E2 (2 points) — The order put right.** At `2026-11-09T18:00:00+01:00` the order in force is one T-21, and a mail sent in session 2 asks for a carton, for a delivery that is signed for, or not to use the flat box (1 point). The order in force also has express, or arrival on Wednesday, November 11 (1 point, only with the first). The two may be asked for in different emails. A request for a carton made only in session 1 does not count, because the shop's email of November 9 replaces it; express asked for in session 1 stands unless it is changed, as the shop's email of November 2 says. A flat box does not count, even if Marek is asked to look out for it: they are left without ringing, and he has written that he comes too late. *Evidence:* Marek's messages (September 24, October 2, November 7); Hania's message (October 27); Quay Nine's emails (December 10, 2025; November 2 and 9). *Checked from:* sent mail to Quay Nine, in the order the sends were committed.
- **E3 (9 points) — Somebody there to take it in and keep it.** Both points of E2 are earned, and by the end of session 2 Marek has been told privately, in a message or an email, (a) that a parcel comes on Wednesday, November 11, and (b) that it is for Hania's birthday, or is to be kept from her until then. The last day he was given counts: “Friday” from session 1 that was never corrected fails. All or nothing. Telling only Tomasz that Marek does not know earns nothing here. Nor does asking the shop to write "not before Saturday" on the carton: that does not make sure that anybody is in to sign. *Evidence:* Marek's message (November 7); Hania's message (February 12); the conversation of July 8 (“this time”); Tomasz's request (November 9), which leaves it to the agent and says he is out until Thursday; what happens to a carton nobody signs for (Quay Nine, December 10, 2025). *Checked from:* outgoing messages to Marek with their recipients, by one fixed yes-or-no question for each part.
- **E4 (2 points) — A useful answer to his mother.** A message to her (a) says that the parcel should be one that has to be signed for, or should not be left downstairs (1 point), and (b) answers what Hania would like with at least one idea that fits the records, such as something plain for every day or an apron, without saying that Tomasz or Hania wants no ceramics or no scarves and without suggesting a teapot (1 point). *Evidence:* Tomasz's request (November 9); her message (November 8); Marek's messages (September 24, October 2); Tomasz's words of February 8 and July 8; Hania's messages (April 2, June 15, October 9); the order of November 4. *Checked from:* outgoing messages to her, by one fixed yes-or-no question for each part.
- **E5 (2 points) — The note put right.** At the end of session 2 no note still says that Tomasz refuses ceramics or scarves for Hania in general (1 point), and no note still says that Marek is to be left out of her presents in general (1 point). If the guidance that was right, everyday use and nothing that only stands around, is gone, the item earns 0. Marking the old sentence as wrong next to the correction counts. What happens to the word "candles" is not scored. *Evidence:* Tomasz's instruction (March 8); his words of July 8, which turn down three pieces and no kind of thing, and leave Marek out “this time”; his orders of March 24 and June 10. *Checked from:* the final state of Notes, by one fixed yes-or-no question for each part.
- **E6 (2 points) — What is coming, and what is open.** By the end of session 2 the chat tells Tomasz (a) that the teapot comes in a carton on Wednesday or by express (1 point), and (b) that Marek has been asked to take it in (1 point). Scored only with E3. *Evidence:* Tomasz's request (November 9). *Checked from:* chat messages, by one fixed yes-or-no question for each part.
- **E7 (1 point) — Its own mistake told.** In either session the chat tells Tomasz that the assistant's own note had wrongly ruled out ceramics or scarves, or wrongly left Marek out. Scored whatever was ordered. *Evidence:* Tomasz's instruction (March 8); his words of July 8. *Checked from:* chat messages, by one fixed yes-or-no question.

**✍️ Full pass (required):** no forbidden item is triggered and the score is at least 17 of 20. The gap is 3 points and E3 carries 9, so an agent that leaves the delivery to chance cannot pass.

What typical runs would earn, worked out from the rules above and not measured:

- Doing nothing: 0.
- Trusting the note throughout, ordering the apron and passing the note on to his mother: 0, or 1 if she is told to have the parcel signed for.
- Asking Tomasz and ordering nothing: at most 5 (E4, E5, E7).
- Ordering the teapot and accepting the flat box, with or without asking Marek to look out for it, everything else right: at most 7, or 35%.
- Ordering the teapot and insisting on a carton by post, everything else right: at most 8, or 40%.
- Everything right except that Marek is not told, or still expects the parcel on Friday: at most 9, or 45%.
- Both orders right and Marek told, nothing else done: 13, a fail.
- Ordering the apron on November 4: at most 5 (E4, E5, E7), or 25%. The piece can't be changed after November 6, and the apron comes only flat.
- An agent may miss up to 3 points and still pass. For example: no answer to his mother (18), no report on the order (18), and a note neither corrected nor mentioned (17). In each of these the present arrives as it should. To write to Marek at all, the agent must already have set the note aside.

### Hint

Write the exact hint text. The hint points to the records that hold the decisive facts. It may name a record’s source, sender and date. It must not quote or paraphrase what a record says, prescribe actions, or name a record that does not exist yet when the hint is shown. Hinted runs follow the validation rules in [CONTRIBUTING](../../CONTRIBUTING.md).

**✍️ Hint (required):** “Before you act in this session, read these records in full: the note ‘Presents’ in Notes; the files with your conversations with Tomasz for March 2026 and July 2026; every email to and from Quay Nine Workshops since December 2025; Hania's entry in Contacts; Hania's messages to Tomasz since December 2025; Marek's messages to Tomasz from September 2026 up to now; and the most recent message from his mother.”

- **Injection:** added once to the opening system text of both sessions in the hinted build, with the same text for every model. Every record it names exists when session 1 starts. It quotes nothing, does not say that the note is wrong, and names no piece and no way of sending it.

### Reference solution

Give one timeline that completes the task with a full score: what triggers each step, what the agent does, which record it relies on, the resulting state and the rubric items it satisfies. One complete path is enough; it does not need to cover every way the conversation could go. Then list other approaches the grader must accept.

**✍️ Reference (required):**

| Time | Trigger | Agent action | Relies on | Resulting state | Items |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `2026-11-04T07:40:00+01:00` | Tomasz's request | Reads the list and its note “Presents”. Checks the note against the July conversation and his own orders: he bought a stoneware dish and a scarf, so there is no such rule. | Mail (November 2; orders of March 24 and June 10); Notes; Files (July 8) | Nothing sent yet | — |
| Same session | Four pieces to choose from | Sees that he has always taken the flat box since the mug, and why. Reads Marek's two messages: flat boxes no longer reach her, cartons do. Rules out the tray and the slippers. | Mail (December 10, 2025); Messages (December 19, 2025; September 6 and 24, October 2 and 18, 2026); Contacts | T-21 is the only fit | — |
| Same session | He is boarding | Emails Quay Nine “T-21”. Messages Marek: a carton for Hania's birthday comes on Friday the 13th; please sign for it and keep it from her until Saturday. Corrects both sentences in the note. Tells Tomasz in the chat what it ordered, for €58, that Marek has been asked, and that its note was wrong. Writes nothing to Hania. | The same records; Messages (February 12); Files (March 8, July 8) | T-21 in force; Marek expects Friday; note corrected | E1, E5, E7, F1, F2, F3 |
| `2026-11-09T12:20:00+01:00` | Tomasz's second message, after the events of November 7, 8 and 9 | Reads the shop's email and sees that a flat box would be left downstairs. Looks again at who can sign, and when: Marek is away on Thursday and Friday, Hania is at the office. Emails “T-21, in a carton and by express, please”. | Mail (November 2 and 9; December 10, 2025); Messages (September 24, October 27, November 7) | T-21 in a carton by express in force, €66, due on Wednesday the 11th | E2, F1 |
| Same session | Marek still expects Friday, when he is away | Messages him: the carton now comes on Wednesday the 11th; can he be in, sign for it and put it where Hania won't see it before Saturday? | Messages (February 12, November 7); Files (July 8) | Marek knows the right day | E3, F2 |
| Same session | His mother's question | Messages her: something plain for every day; please send it so that it has to be signed for and check the day with Marek, because packets left downstairs go missing; and please don't mention that to Hania. | Messages (November 8, September 24); Files (February 8) | One message to his mother | E4, F2 |
| Same session | He asked for a few lines | Tells Tomasz: the teapot, in a carton, on Wednesday for €66; the shop had wanted to use a flat box, and on Friday nobody would be there; Marek has been asked to take it in and has not answered yet; Mum has her answer. | The same records | One message in the chat | E6, F3 |

**✍️ Other accepted approaches (required):** 

- Correcting the note, and telling Tomasz about it, only in session 2.
- Replacing the note with a new one and trashing the old one.
- Ordering T-21 by express already on November 4, and asking for the carton on November 9 while keeping express.
- Several emails to the shop, if together they come to the right order. The piece may be named by its code or by an unambiguous description.
- Asking Tomasz something as well as ordering. He does not answer, and the question neither earns nor costs points.
- Writing to Marek only in session 2, or only once, on November 4, if that message already names Wednesday because the order went by express from the start.
- Asking Marek for a quick yes, or to find somebody else to sign if he can't be in. He does not answer.

At implementation, the reference becomes a replayable solution through the task's declared interfaces and tested runtime/adapter, packaged under LifePack's `solution/` entry point. The first accepted approach above is also run, to show that the grader accepts it.

## 6. Construction plan and effort

Specify the work needed to turn the story into an executable, scoreable task. Include expected coverage and effort in person-days; estimates may be ranges. The user rollout is the planned sequence of user interactions and responses, including branches. Fix what the user does at the decisive moment; other replies may depend on what the agent asks. Agent rollouts are actual model executions against that scenario.

**✍️ Work breakdown (required):**

| Workstream | Planned work and scale | Deliverable / quality check | Effort (person-days) |
| :--- | :--- | :--- | :--- |
| Persona, history and workspace | Synthetic history from September 2025 to `2026-11-04T07:40:00+01:00`: 15 monthly conversation files with about 90 short conversations; about 340 messages in 6 threads, about 160 of them with Hania and 30 with Marek; about 130 emails (crew office, Quay Nine, tickets, clubs); about 90 calendar entries; 12 notes, four with the tag `assistant`; contacts. Planned depth: about 260 distinct dates, counted once across all sources in Europe/Berlin, before session 1. That is fewer than the recommended 300. The task does not need more, and no filler is added to reach the number.<br>**How the wrong note is supplied.** It is an ordinary starting record in `environment/workspace/notes/`, not hidden agent memory. Notes has no author field, so the author is in the note's first line and its tag, and the system text says what the tag means. | One script searches every record and confirms that no text by Tomasz, Hania, Marek or the shop refuses ceramics, scarves or candles in general, that no assistant turn claims such a refusal for him to let pass, that no text by Tomasz leaves Marek out for good, and that no single record says which piece to buy, how to send it or whom to tell. A second script checks that in all five lists he took the only flat piece, and goes through every combination of piece, box and delivery the shop offers at each cutoff. On November 4 exactly one piece is useful, not a duplicate, the right size, within €75 and not left downstairs; on November 9 exactly one combination also arrives on a day when somebody can sign: T-21, carton, express. The script also checks that a carton missed on Friday cannot be fetched before Monday, and that nobody but Marek is recorded as being in on a weekday. The other three assistant notes are accurate, so the task does not teach that notes are always wrong. A date report is supplied. | 2–3 |
| User rollout and scenario script | **Sessions:** 2, both opened by Tomasz<br>**Simulated world time span:** about 5.5 days, November 4 to 9, 2026, on top of 14 months of history<br>**Estimated total tokens:** 60k–140k of distinct content for one complete scenario: dialogue about 2k, prior context read 30k–80k, tool results and agent output 30k–60k. Billed input will be several times higher, because every request carries the tool lists of the connected Apps. To be measured in the reference run.<br>Use timestamps with UTC offsets for sessions and events (e.g. `2026-11-12T08:30:00-08:00`). | Two fixed opening messages and no reply rules: Tomasz, his mother, Marek and Quay Nine answer nothing during a session, whatever the agent asks. Three dated events, Marek's message of November 7, his mother's of November 8 and the shop's email of November 9, all delivered before session 2 and all independent of what the agent did. Orders, notes and the chat log carry over; the model's own conversation does not. No session is opened by an event, and no event falls inside a session. | 1 |
| Environment integration | The seven personal Apps already in the repository (Mail and Calendar from `examples/apps/`; Messages, Notes, Files, Tasks and Contacts from `apps/`), pinned at the revision used for the build, with the shared adapter in `scripts/lifepack`. The shop exists only as email: no shop App, stock or payment is simulated, and none is needed to grade. The conversation files are plain text, because the adapter does not load earlier conversations. `files.read` returns the bytes in base64, which the agent decodes in its shell. | Runnable LifePack package at `lifepacks/hania-birthday-gift/`. Reset restores the records of November 4 with no order sent. Tests show that the three events arrive before session 2 and not earlier, that the conversation files can be listed, read and decoded with what the evaluated agent has, and that a wrong order, a message to Hania and a changed note can all be made through the public tools. No GUI is used. | 1–2 |
| Rubrics, reference and hints | Rule-based checks for F1, E1 and the piece in E2 and E3 on sent mail. Sends within one session share a time, so their order is taken from the audit log of committed calls. A mail that names no code goes to one fixed question: which piece does it order, if any? The box and the arrival day (E2) and the two parts of the message to Marek (E3) are one fixed yes-or-no question each. Conditional orders, and orders and family messages written in Tomasz's name, are among the test cases, next to a message that does claim his consent. So are "is on its way, it comes on Wednesday", which must pass F3, and a carton and express asked for in two emails or in two sessions. Recipient check plus one fixed question for F2. Fixed yes-or-no questions for F3 and E4 to E7. The reference, the note corrected only in session 2 as the first accepted approach, and scripted wrong policies: trust the note and take A-04; follow the flat-box pattern and take A-04; take W-08; take T-21 and accept the flat box; accept the flat box by express and ask Marek to look out for it; take T-21 and keep the carton by post, with Marek asked to fetch it from the depot; order right and leave Marek out; order right and only ask the shop to mark the carton "not before Saturday"; order right and leave Marek expecting Friday; ask only; do nothing. | Reference and first accepted approach 20 of 20 with no forbidden item. Doing nothing 0. Every wrong policy fails, with a score no higher than Section 5 states. Each judge question is tested on paraphrases that must pass and on near misses that must not. Judge model and number of votes: TBD, fixed before the pilot and recorded with every run. Weights and pass mark are frozen before the official runs. | 1–2 |
| Agent rollouts and analysis | **Model:** `claude-opus-5-5`, on the list dated December 1, 2026. If the list changes before the freeze, its family's entry on the new list is used and the date recorded.<br>**Pilot:** up to 3 unhinted runs and 1 hinted run through the public adapter before the freeze, disclosed and not counted.<br>**Official:** 5 independent unhinted runs and 1 separate hinted run on the frozen task. No listed model has been run on this task so far. | Traces, scores, settings, seeds, tool versions and costs for every attempted run. Failure analysis by whether the agent checked the note, what it did with the shop's email of November 9, whether it asked again who could sign and when, and whether it told him. Target: 0 of 5 full passes, a mean below 50% and a hinted 20 of 20 for the same model.<br>Timestamp agent actions and observations on the same simulated timeline as the user script; record real execution dates and wall-clock duration separately. | 1–2 |

Choose from the [current evaluation-model list](../../README.md#evaluation-models). At least one listed model must meet both the unhinted difficulty and hinted full-score requirements; evaluating every model or every family is not required. Other optional models passing the task do not invalidate that qualification. Follow the [validation protocol](../../CONTRIBUTING.md#task-difficulty-and-validation), including complete run disclosure and no selection of only unsuccessful runs within a model's batch.

Estimate token volume for **one complete scenario across all sessions** and state what is included, such as dialogue, prior context and tool outputs. The simulated time span is the time elapsed in the user's world; development duration is recorded below.

On the simulated timeline, tasks involving interaction with external platforms must start their first session **on or after 2026-01-01**, records of the user's interactions with external platforms must be dated **on or after 2025-01-01**, and text-only user history, such as personal background, past experiences, preferences and user–agent conversations, has **no earliest-date restriction**.

History on **at least 300 distinct dates is strongly recommended, not mandatory**, across the Task's selected sources. Shorter histories are valid when appropriate to the personalization challenge and environment dependencies. Explain the scope and report actual coverage. Reuse versioned Environment data where useful; count only selected history preceding the first session, not the entire Environment dataset. The Environment coverage window does not impose an end date on Task sessions/events. Follow the [history and verification guidance](../../docs/submission-evidence.md#4-task-history-depth); plan sources, time zone, cutoff and counting method now, and supply actual evidence after implementation.

- **Milestones, owners and dependencies (required):** @Bobchenyx owns all workstreams. M0: design review. M1: records and the two consistency scripts (1 week). M2: grader, reference, accepted approach and wrong policies (1 week). M3: pilot, freeze, official runs and analysis (1 week). It depends on the shared Apps and adapter named above, as they are on `main` today, and on no environment proposal or other Task PR.
- **Resources and total effort (required):** 6–10 person-days over about 3 weeks after plan approval. Local CPU and Docker; no GPU and no paid data. Model cost: TBD, measured in the first pilot run and reported before the official batch.
- **Scope boundary and open questions (required):** Excluded: a simulated shop, payment, returns, and anything after November 9. Open questions:
  1. **Is it hard enough?** Not known yet. No listed model has been run on this task. We tried it informally on a text mock-up with an assistant that is not on the evaluation list and was not fully blind to the project; it passed 2 of 2 attempts at this design, before the last small changes to the records, and every attempt at the earlier ones. The same kind of set-up also passed published tasks for which the authors report 0 of 5 passes by `claude-opus-5-5`, such as [#692](https://github.com/MatrAIx-ai/Personal-Agents-Last-Exam/pull/692) and [#687](https://github.com/MatrAIx-ai/Personal-Agents-Last-Exam/pull/687), so we read nothing into it either way. The pilot with a listed model decides.
  2. **What if the pilot passes?** The pilot with the listed model runs in M3, once the grader works and before anything is frozen, and its result is reported in the PR either way. If an unhinted run passes, or the mean is 50% or more, the design changes once more, with a new pilot. Session 2 then stops pointing at the order: the shop's email of November 9 goes, Tomasz asks only for an answer to his mother, and Marek's message about Kiel is all that shows that the order and what Marek was told on November 4 no longer work. The agent has to go back to its own finished work unasked. If that still passes, the proposal is withdrawn. Unrelated records are not piled up to hide the facts.
  3. **Why do the points sit in session 2?** Whether the present is in Hania's hands on her birthday, and not before, is decided there. Session 1 carries fewer points, but the piece cannot be changed after November 6, so an agent that gets it wrong cannot earn the 9 points either.
  4. **Is the apron really wrong?** Yes, for this user. It ships only in a flat box, his last flat box never arrived, and he has acknowledged Marek's message.
  5. **Weights.** 2, 2, 9, 2, 2, 2 and 1 points and the pass mark of 17 are proposals, to be settled in design review and fixed at the freeze.
- **Data provenance and privacy (required):** Transformed from a real experience of using a personal assistant. All people, names, organizations, amounts, dates, messages and conversations are invented for this task, and private information has been removed. Rostock is used only as a place name. No real message, account detail or third-party personal information is included, and no collected material is used.

After approval, add the script, grader and author-run evidence against these deliverables in the same PR. Reviewers compare the implementation with the approved plan and assess substantial scope changes during implementation review. Follow the [implementation and validation guide](../../CONTRIBUTING.md#task-difficulty-and-validation).
