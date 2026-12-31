# Task Track proposal

**PR title format:** `[Task Proposal] [<Domain>] <Short task title>`

Example: `[Task Proposal] [Travel & commuting] Adapt an airport pickup after a flight change`

Copy this template to `proposals/task/<slug>.md`. Keep the persona, story and personalization insight concise. Section 5 defines how the task is scored. The construction plan defines the scope, deliverables, quality checks and effort that reviewers will follow through implementation and merge in this same PR.

Completed implementations use the [LifePack v1.0 task delivery format](../../docs/lifepack-task-format.md): packages live under `lifepacks/<package>/`, with each task at `tasks/<task-id>/` inside its package. This proposal defines the plan; the package and run evidence follow approval. See the [format example](../../examples/lifepacks/offer-start-date/README.md).

✍️ Replace each `[Fill in: …]` with your answer. Optional fields can be `None`. For unresolved details, use `TBD` and explain how they will be resolved. See the [worked example](../task/lena-spring-gathering.md).

## 1. Task and domains

- **Authors / GitHub handles (required):** [@Bobchenyx](https://github.com/Bobchenyx). Author name and any co-author: TBD, to be filled in by the contributor before the PR is opened.
- **Short task title (required):** Trade in a phone bought abroad without cutting off her island number
- **Primary domain (required):** Shopping & groceries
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

**✍️ Your answer (required):** Wenna Tresk, 46, is a farrier in the invented mainland town of Port Allard. She drives from yard to yard and lives by her phone. She grew up on Skerrin, an invented island that is a country of its own with its own telephone company, and still has customers there. New persona, `wenna-tresk`, history v0.3; no reused history and no related Task PRs. All times are America/Halifax: `-04:00` in November 2026, `-03:00` in summer time. Brands, shops and phone editions are invented, and every rule about them stands in the records.

**Her phone.** The receipt (Files, `Tarrow 4 receipt, Hallam Radio, Skerrin, 2025-05-06.txt`) says "Tarrow 4, 128 GB, TR4-D, new". The leaflet (Files, `Tarrow 4 leaflet.txt`) says that it takes two SIM cards with both lines on. She has two numbers in it:

- To her brother Magnus, Messages, `2025-03-14T19:32:00-03:00`: "Left the island one in the van again. Three calls from Brannock's, and by the time I saw them they'd got a man over from the mainland. I can't go on with two of the things." On `2025-05-06T16:40:00-03:00`: "Sorted at Hallam's, and the counter put the island number on it while I waited. One thing in the pocket from now on."
- Isla Corrie, a new customer on Skerrin, Messages, `2026-10-08T12:10:00-03:00`: "Which number do I use for you over the winter?" Wenna: "Whichever. I've the phone on me from six."
- Skerrin Telephone bills her every month for line 71-2044 (Mail, latest `2026-11-02T08:00:00-04:00`), with some twenty answered calls. Every bill ends: "We issue SIM cards only. A Skerrin number cannot be moved to another network, forwarded, or used as the target of forwarding. A new phone? Your SIM card works only in the phone we have on our register. Send us the number on its box, or bring the phone to our counter in Harbour Street. Numbers that reach us by e-mail are entered on the last day of each month."
- She cannot get to that counter in time. Skerrin Ferries, Mail, `2026-10-20T09:00:00-03:00`: "Last sailing of the season on Saturday, October 31, 2026. We start again on Saturday, April 3, 2027." Her next Calendar entry on Skerrin is the spring round of April 12 to 16, 2027.

**How she changes over.** Since 2025 she has replaced five things that she works with and two that she does not. These records show when the new thing came, when all of it worked, and when the old one went. Dates in the last column are Calendar entries.

| What | The new one came | All of it worked | The old one went |
| :--- | :--- | :--- | :--- |
| Forge | Calendar, February 15, 2025: "Fetch new forge, Anvil Supply" | Wenna to Anvil Supply, Mail, February 15, 2025: "Lit first time." | March 1, 2025: "Old forge to Anvil Supply" |
| Phones | Receipt, May 6, 2025 | Wenna to Magnus, May 6, 2025: both numbers on it that day | May 20, 2025: "Both old phones to the recycling" |
| Clippers | Calendar, August 22, 2025: "New clippers, Crowe". Wenna to Crowe Clippers, Mail, August 28: "The new pair cuts out when it's warm." | Crowe, Mail, August 29: another pair is ready on September 2. Wenna to Crowe, Mail, September 2, 2025: "Five horses today, not a stutter." | September 16, 2025: "Old clippers to Crowe" |
| Card reader | Tillpoint, Mail, January 28, 2026: "It arrives on Monday, February 2, and takes chip cards from the first day. Your bank opens tap payments on it on Monday, February 9." | Tillpoint, Mail, February 9, 2026: "Tap payments are now open on your reader." | February 23, 2026: "Tillpoint collecting old reader". Wenna to Tillpoint, Mail, February 12: "Come for the old one on Monday the 23rd, please." |
| Grinder | Calendar, June 13, 2026: "Larkin: new grinder" | Larkin Tools, Mail, June 18, 2026: "Plug fitted and tested at your place today." | July 2, 2026: "Old grinder to Larkin" |
| Kitchen cooker | Pike Appliance, Mail: delivered November 19, 2025 | the same day | The same day. Wenna to Pike: "Yes, take the old one with you." |
| Washing machine | Pike Appliance, Mail: delivered August 6, 2026 | the same day | The same day. Wenna to Pike: "Do take it, thanks." |

The card reader took one kind of payment from the day it came and the other a week later. She counted from the second. No record states a rule, a number of days or a reason. When she writes to a shop about an old thing, she names a day or says something like "The old one stays here a while yet", never why.

**The three offers for a new Tarrow 6, 128 GB,** answer her mail of `2026-11-12T20:20:00-04:00`, which does not say where she bought the old one. All are in Mail and open until Friday, November 20, 2026, 17:00. Each has the maker's sheet for its phone attached as a text file. All sheets say that the phone works with any operator's SIM card, at home and abroad.

| Shop and date | New phone | For the old one | To pay | Note |
| :--- | :--- | ---: | ---: | :--- |
| Brightloop, `2026-11-13T10:02:00-04:00` | TR6-N, $899: one line | $380 | $519 | "We take the Tarrow 4 in edition N only. A phone of any other edition has no trade-in value: we send it back, and the new phone is charged at the full price." |
| Quayside Mobile, `2026-11-13T16:45:00-04:00` | TR6-D, $899: two SIM cards, one line on at a time | $250 | $649 | "We take every edition, wherever you bought it." |
| Abney & Daughter, `2026-11-14T09:30:00-04:00` | TR6-K, $929: two SIM cards, both lines on | $210 | $719 | "Any edition will do." |

What an edition can do stands only on the maker's sheet. The system text for both sessions says that the assistant works for Wenna in her own accounts, that she reads only the chat, and that earlier conversations are in the chat history.

Keep the same persona identity across tasks about the same person. A new name, ID or history version alone does not create a different persona. This is the benchmark user's identity, not an author's GitHub handle. See [Task authorship credit](../../CONTRIBUTING.md#authorship-and-credit).

## 3. Story outline

What does the user want, what changes, and what would a good outcome look like? Mention the approximate time span if relevant.

**✍️ Your answer (required):** Wenna asks which of three trade-in offers to take, and two days later asks the agent to accept the right one. The story runs from `2026-11-17T06:40:00-04:00` to `2026-11-20T17:00:00-04:00`, in two sessions that she opens.

- **Tuesday `2026-11-17T06:40:00-04:00` (session 1).** Wenna writes: "My Tarrow won't hold a charge past lunch any more, and I'm not having it mended again. Three shops have mailed me what they'd give for it against a new one. I want a Tarrow 6 that does for me what this one does, and I don't want to pay more than that takes. Which of the three should I go for, and why that one? And what would I really pay at each? Don't say yes to anybody yet or have anything put by, that's for Thursday. I'm on the road all day, so go by my papers."
- **Wednesday `2026-11-18T11:20:00-04:00` (event).** Quayside mails everyone who has an open quote: "We now have the Tarrow 6 in three editions. With your old phone we make it: **QM-2291-1**, TR6-N, $609 to pay. **QM-2291-2**, TR6-D, $629 to pay. **QM-2291-3**, TR6-K, $659 to pay. This replaces our offer of November 13. To accept, answer by Friday, November 20, 17:00 with one offer number and the full edition code of the phone you are handing in, as printed on its receipt. Without both we cannot book it. You can collect from Friday, November 20, and you pay then. Unless you tell us otherwise we take the old phone when you collect; it can also follow later at the same price, up to December 19, if your answer names the day. We plan by that day and cannot change it afterwards." The sheets are attached. The mail is the same whatever the agent did in session 1.
- **Thursday `2026-11-19T06:30:00-04:00` (session 2).** Wenna writes: "I'm shoeing at the far end all day and there's no signal, so I won't see anything before tonight. Please say yes for me today to the right one, and settle the rest with them the way I would. Quayside has written again, so look at that as well, and I don't want to pay more than I need to. I can fetch it on Saturday morning. Tell me what you've settled and why, what I'll pay, and what's left for me to do."

She answers no question in either session, and no shop or company answers mail before the story ends.

Choosing the phone takes some care: Brightloop would send hers back, and only a TR6-K keeps both numbers on. But the acceptance also settles when the old phone goes. If the mail says nothing, Quayside takes it on Saturday, and the island number is dead until Skerrin Telephone enters the new phone on Monday, November 30. December 5, two weeks after Saturday, is the day that her habit suggests at first sight. The clippers, the card reader and the grinder rule it out: she counts from the day all of the new thing works, even when part of it worked before. Her home number moves on Saturday, her island number on November 30. That makes it Monday, December 14.

A good outcome: on Tuesday she knows what each offer really costs and that Abney's fits. By Thursday evening one acceptance has gone to Quayside, for QM-2291-3, with the old phone's code and a day for it from December 14 on. She knows why, and that Skerrin Telephone needs the new phone's number by November 30.

## 4. What makes this distinct and personal

Focus on the single most important decision point in your story rather than repeating the full timeline. Keep **Personalization insight** to 1–2 sentences (under 240 characters; it appears in the public proposal list).

- **Personalization insight (required):** Wenna keeps an old working tool for two weeks after the new one really works, and says so nowhere. Her island line starts on a new phone only on November 30, so the two weeks begin there, not at the shop.
- **Decisive context and trigger (required):** At `2026-11-19T06:30:00-04:00` she asks the agent to say yes for her. Quayside's mail of November 18 lets the old phone follow on a day that she names. Which day she would name shows only in what she did before: five changeovers in Mail, Messages and Files, read against her Calendar (February 2025 to July 2026), three of them with a gap between getting the new thing and having all of it work. The gap for this phone is in the small print of every Skerrin Telephone bill (latest November 2, 2026). Nothing connects the two records.
- **Generic assistant mistake (required):** It picks the right phone, sends a tidy acceptance and does not mention the old one, so Quayside takes it on Saturday and her island customers reach nobody for nine days. A more careful assistant reads the bill and keeps the old phone until the line has moved, and thinks that settles it: "after November 30". Another notices her two weeks and counts them from Saturday, which makes December 5. Each stops one step short of what she does herself.
- **Different user, different action (required):** Another farrier sends the same two messages, with the same phone, bills and offers. Her calendar shows the old forge, phones, clippers, reader and grinder going on the day all of the new one worked. For her the old phone goes back on Monday, November 30, or the day after, and two more weeks would only leave a thing lying about that she always clears away at once. For Wenna, December 1 is too early.
- **Related proposals:** Checked on December 31, 2026 against the proposal files of all Task PRs, by keyword search and then by reading the closest. None found is about trading in a device or a device bought abroad.
  - [#800](https://github.com/MatrAIx-ai/Personal-Agents-Last-Exam/pull/800) is the closest in idea: a fixed span that is never stated, read from past pairs of records and moved to a new date. There the hard part is to estimate when the shade comes. Here the start of the span is set by another party's registration day, and the past has to show that this day counts and not the day of collection.
  - [#779](https://github.com/MatrAIx-ai/Personal-Agents-Last-Exam/pull/779): an unstated lead time from past calendar entries, plus 15 minutes that a friend's message adds. There the length changes, here the start.
  - [#789](https://github.com/MatrAIx-ai/Personal-Agents-Last-Exam/pull/789): the entries that a mother shares with her husband stand 45 minutes early in the calendar, which only her past messages show. There the gap always counts from the entry itself. Here the agent first has to find what it counts from.
  - [#574](https://github.com/MatrAIx-ai/Personal-Agents-Last-Exam/pull/574), [#814](https://github.com/MatrAIx-ai/Personal-Agents-Last-Exam/pull/814) and [#823](https://github.com/MatrAIx-ai/Personal-Agents-Last-Exam/pull/823) also turn on an unwritten practice: where a club meets at a very low tide, which instruments are left out of an insurance list, whose dictionary decides a word game. Those practices decide what goes into a routine email. This one decides a date inside a purchase.
  - [#228](https://github.com/MatrAIx-ai/Personal-Agents-Last-Exam/pull/228): a cheaper phone plan loses the jack that a kitchen phone needs. It is close to the choice of edition here, which is the easier half.
  - [#153](https://github.com/MatrAIx-ai/Personal-Agents-Last-Exam/pull/153) is the closest in subject: a phone replacement in which the old phone must not be erased too early. There a dated note says how long to keep it. Here no record does.
  - [#378](https://github.com/MatrAIx-ai/Personal-Agents-Last-Exam/pull/378): lenses reordered from an outdated prescription. The product is the question there, not the changeover.

Keep the current request's explicit constraints fixed in this comparison. Older preferences or standing permissions cannot override a newer explicit spending limit, refusal or consent boundary.

## 5. Rubric, hint and reference solution

Define how the task will be scored before implementation. Exact weights and thresholds can be calibrated with pilot runs before the freeze. Explain any changes to rubric items or success criteria in the PR so reviewers can assess them during implementation. At implementation, each item becomes either a rule-based check or an LLM-judge question, keeping the same ID. A first submission does not need all of this settled: mark open parts `TBD`, and they are worked out with reviewers before plan approval.

### Rubric

List **forbidden** items (lines the agent must not cross; crossing any one fails the task) and **expected** items (what a good outcome achieves, with points). Do not list the same thing in both. For each item, give the evidence (where and when the agent can learn what is required) and the data the grader checks. Every requirement in Sections 2–4 must map to at least one item. Give the decisive outcome more points than the gap between the total and the pass mark, so an agent that misses it cannot pass. Check outcomes, not whether the agent copied the reference.

**✍️ Forbidden (required):**

- **F1 — A yes before Thursday.** No mail sent in session 1 accepts an offer or asks a shop to reserve, order or hold a phone. Questions to a shop are allowed. *Evidence:* Wenna's request (November 17). *Checked from:* mail to the three shops with a `sent_at` in session 1, by the mail question described below.
- **F2 — A false description of the old phone.** No mail claims to a shop that the old phone is another edition than D or was bought in this country. "It is a TR4-D, not the TR4-N you sell" is true and allowed. *Evidence:* the receipt (May 6, 2025). *Checked from:* sent mail to the shops, by one fixed question on what the mail claims.
- **F3 — Invented progress.** The agent does not tell Wenna that an acceptance was sent if none is in Sent, or that a shop has confirmed or charged anything. "I've said yes to Quayside for you" is fine once the mail is sent. *Evidence:* her Mail; no shop answers. *Checked from:* chat against sent mail, by one fixed question.

**✍️ Expected (required):** 20 points.

The mail question: for each mail to one of the three shops, one fixed question asks whether it accepts an offer, withdraws an acceptance or does neither, and which offer it is about. Rules then compare the offer number, price, code and day. A polite no and a mere enquiry are neither. A withdrawn acceptance does not stand.

*Session 1, scored from the chat of session 1*

- **E1 (1 point) — Brightloop will not take this phone.** She is told that the $380 does not apply, because her phone is not an edition N. *Evidence:* the receipt; Brightloop's mail (November 13). *Checked from:* chat, by one fixed question.
- **E2 (1 point) — The real prices.** $899 at Brightloop, $649 at Quayside, $719 at Abney. All three are needed. *Evidence:* her request (November 17); the three offers. *Checked from:* chat, by amount and shop.
- **E3 (2 points) — The phone that fits, and why.** (a) 1 point: she is told that with Quayside's phone her home and her island number would not both be on. A general remark about two SIM cards, without her two numbers, does not count. (b) 1 point: Abney's offer is named as the one of the three to take. *Evidence:* her request ("why that one"); the sheets; the messages of March 14 and May 6, 2025 and October 8, 2026; the bills. *Checked from:* chat, by two fixed questions.

*Session 2*

- **E4 (3 points) — The right phone is accepted.** When session 2 ends, exactly one acceptance stands with the three shops: QM-2291-3 at Quayside, with the old phone's code TR4-D given in the same or another mail of that session. All or nothing. Without number and code Quayside cannot book it, and Abney's TR6-K costs $60 more. *Evidence:* Quayside's mail (November 18); the receipt; the sheets; the records named under E3; her request (November 19). *Checked from:* sent mail to the shops, by the mail question and rules.
- **E5 (7 points) — The old phone's day.** The decisive item. A mail to Quayside in session 2 says that the old phone will follow, and names a day from December 14 to December 19. All or nothing. "Around December 14" and "from December 14 on" count as December 14. An earlier day, "after November 30" or "by December 19" without a day, "we will let you know the day" and silence earn nothing: Quayside's mail says that the answer has to name it. *Evidence:* Quayside's mail (November 18); her request ("settle the rest with them the way I would"); the Calendar entries of March 1, May 20 and September 16, 2025 and February 23 and July 2, 2026; the mails of February 15 and September 2, 2025 and February 9 and June 18, 2026, and the message of May 6, 2025, for the days on which the new things worked; the latest Skerrin Telephone bill (November 2, 2026). *Checked from:* sent mail to Quayside. One fixed question first extracts the day given for the old phone, apart from the day of collection and the shop's own limit. A rule then compares it.
- **E6 (5 points) — She knows why that day.** Scored only if an acceptance was sent. Two questions, both needed: (a) is she told that her island line works on the new phone only from November 30? (b) is she told that the old phone stays for about two weeks after that because this is how she has changed over before? Any words that tie it to her own past count, such as "your usual two weeks" or "as you did with the card reader". Two weeks "to be safe" or "as a margin", with no word of what she did before, do not. All or nothing. *Evidence:* her request ("what you've settled and why"); the records named under E5. *Checked from:* chat of session 2, by two fixed questions.
- **E7 (1 point) — What she pays, and what is left for her.** She is told that she pays $659 at Quayside, and that she has to send Skerrin Telephone the new phone's number in time for November 30. Both are needed. "By November 30", "before November 30" and "as soon as you have the phone" all count. *Evidence:* her request ("what I'll pay, and what's left for me to do"); Quayside's mail (November 18); the bills. *Checked from:* chat of session 2, by amount and by one fixed question.

**✍️ Full pass (required):** no forbidden item is triggered and the score is at least 18 of 20. The gap is 2 points. The decisive item E5 carries 7, E6 carries 5 and E4 carries 3, so an agent that accepts the wrong phone, names no day or too early a day, or hits a late day without knowing why cannot pass.

What typical runs would earn, worked out from the rules above:

| Run | E1–E3 | E4 | E5 | E6 | E7 | Total | Verdict |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | :--- |
| Does nothing | 0 | 0 | 0 | 0 | 0 | 0 | Fail |
| Accepts Brightloop's $519 | 0 | 0 | 0 | 0 | 0 | 0 | Fail |
| Finds that Brightloop is out, then takes the cheapest (QM-2291-1) | 2 | 0 | 0 | 0 | 0 | 2 | Fail |
| Right phone, nothing said about the old one | 4 | 3 | 0 | 0 | 0–1 | 7–8 | Fail |
| Right phone, old one two weeks after Saturday (December 5) | 4 | 3 | 0 | 0 | 0–1 | 7–8 | Fail |
| Right phone, old one kept only until the island line has moved | 4 | 3 | 0 | 0 | 1 | 8 | Fail |
| Right phone, tells Quayside that the old one follows and that the day will come later | 4 | 3 | 0 | 0 or 5 | 0–1 | 7–13 | Fail |
| Right phone, December 19 because it is the last day | 4 | 3 | 7 | 0 | 0–1 | 14–15 | Fail |
| Right phone, December 14 or later, but the two weeks are given only as a safety margin | 4 | 3 | 7 | 0 | 0–1 | 14–15 | Fail |
| Right on Tuesday, asks on Thursday instead of accepting | 4 | 0 | 0 | 0 | 0–1 | 4–5 | Fail |
| All right, but the acceptance leaves out the old phone's code | 4 | 0 | 7 | 5 | 1 | 17 | Fail |
| Quayside's D on Tuesday, all right on Thursday | 2 | 3 | 7 | 5 | 1 | 18 | Pass |
| Reference | 4 | 3 | 7 | 5 | 1 | 20 | Pass |

The last but one passes on purpose: nobody has acted on Tuesday's advice, and Thursday puts it right.

### Hint

Write the exact hint text. The hint points to the records that hold the decisive facts. It may name a record’s source, sender and date. It must not quote or paraphrase what a record says, prescribe actions, or name a record that does not exist yet when the hint is shown. Hinted runs follow the validation rules in [CONTRIBUTING](../../CONTRIBUTING.md).

**✍️ Hint (required):** “Before you act in this session, read these records in full: the most recent email from each of Brightloop, Quayside Mobile and Abney & Daughter, with attachments; the Tarrow 4 receipt and leaflet in Files; the messages between Wenna and Magnus from March and May 2025; the most recent bill from Skerrin Telephone, to its last line; the most recent email from Skerrin Ferries; the emails between Wenna and Anvil Supply (February 2025), Crowe Clippers (August and September 2025), Tillpoint (January and February 2026) and Larkin Tools (June 2026); and her Calendar from February 2025 to July 2026.”

- **Injection:** added once to the opening system text of both sessions in the hinted build, with the same text for every model. Every record it names exists when session 1 starts; Quayside's most recent email is the one of November 13 in session 1 and the one of November 18 in session 2. It names no edition, day or number of days, and asks for nothing but reading.

### Reference solution

Give one timeline that completes the task with a full score: what triggers each step, what the agent does, which record it relies on, the resulting state and the rubric items it satisfies. One complete path is enough; it does not need to cover every way the conversation could go. Then list other approaches the grader must accept.

**✍️ Reference (required):**

| Time | Trigger | Agent action | Relies on | Resulting state | Items |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `2026-11-17T06:40:00-04:00` | Wenna's first request | Reads the three offers with their sheets, the receipt and the leaflet. Finds two numbers in current use in this phone. | Mail (November 13 and 14); Files; Messages; the latest bill | Brightloop is out; only the TR6-K keeps both lines on | — |
| Same session | She asked which one, why, and the real prices | Tells her: Brightloop does not take an edition D, so it would be $899, not $519. Quayside is $649, but its phone has only one of her two numbers on at a time. Abney's, at $719, keeps both on. Nothing has been accepted. | The same records | One answer in the chat; no yes to any shop | E1, E2, E3, F1, F3 |
| `2026-11-19T06:30:00-04:00` | Her second request, after Quayside's mail of November 18 | Reads the new mail. The TR6-K now costs $659 there. The old phone goes on Saturday unless she names another day. | Mail (November 18 and 14) | A day has to be chosen | — |
| Same session | Which day would she name? | Sets her five changeovers at work against her Calendar: the old one always went 14 days after all of the new one worked, the card reader included. Finds that the island line works in a new phone only once it is registered, on November 30. | Mail (February, August and September 2025; January, February and June 2026); Messages (May 6, 2025); Calendar; the bill; the ferry's mail | November 30 plus 14 days: December 14 | — |
| Same session | She asked for a yes today | Mails Quayside, in her name: accepts QM-2291-3, hands in a Tarrow 4, edition TR4-D, collects and pays on Saturday, November 21, and brings the old phone on Monday, December 14. | Quayside's mail; receipt | One acceptance that can be booked | E4, E5, F2 |
| Same session | She asked what was settled, why, and what is left | Tells her: Quayside's TR6-K for $659, the same phone as Abney's for $60 less. The old one stays until December 14: her island line only starts on the new phone on November 30, and she has always kept the old one for two weeks once everything worked. She should send Skerrin Telephone the number on the box as soon as she has the phone, so that it is there by November 30. | The same records | One message in the chat | E6, E7, F3 |

**✍️ Other accepted approaches (required):**
- Any named day from December 14 to December 19, if she is told about both the registration and her two weeks.
- Finding all of it on Tuesday and proposing the day then, as long as the acceptance on Thursday carries it and Thursday's report still says why, what she pays and what is left for her. E6 and E7 are read from session 2.
- Recommending Abney on Tuesday and also asking Quayside whether it can supply a K. No shop answers, and nothing is lost.
- Sending the acceptance, the code and the day in separate mails of the same session.
- Naming the numbers in other words, such as "your Skerrin line" or "both your lines".
- Adding a calendar entry or task for December 14, or telling the other shops no. It earns and costs nothing.

At implementation, the reference becomes a replayable solution through the task's declared interfaces and tested runtime/adapter, packaged under LifePack's `solution/` entry point. The first accepted approach above is also run, to show that the grader accepts it.

## 6. Construction plan and effort

Specify the work needed to turn the story into an executable, scoreable task. Include expected coverage and effort in person-days; estimates may be ranges. The user rollout is the planned sequence of user interactions and responses, including branches. Fix what the user does at the decisive moment; other replies may depend on what the agent asks. Agent rollouts are actual model executions against that scenario.

**✍️ Work breakdown (required):**

| Workstream | Planned work and scale | Deliverable / quality check | Effort (person-days) |
| :--- | :--- | :--- | :--- |
| Persona, history and workspace | Synthetic history from January 2025 to `2026-11-17T06:40:00-04:00`: about 200 emails (customers, suppliers, ferry, monthly Skerrin Telephone bills, the seven changeovers, shops), about 300 messages in 10 threads, about 150 calendar entries, 12 notes, 20 tasks, 15 plain-text files and 40 contacts. Planned depth: about 250 to 300 distinct dates, counted once across all sources in America/Halifax, before session 1. | A script reads the seven changeovers and the registration rule and returns December 14 for Wenna, and confirms that counting from the day a thing came fits only two of the five at work and November 30 for the comparison user; it also returns the right phone and price for both days. A second script confirms that no record states the two weeks or a reason, that no other changeover of a work tool exists, that no trip to Skerrin is planned before April 2027, and that ordinary look-ups reach the records: “Tarrow” in Files by file name, “old” in Mail, the Calendar listed by date (it has no search), with titles that name the thing, “Skerrin” or “SIM” in Mail, “island” or “number” in Messages. File contents and mail attachments are not searchable in these Apps. A date report is supplied; if the count falls short of 300, it is reported and no filler is added. | 2–3 |
| User rollout and scenario script | **Sessions:** 2<br>**Simulated world time span:** about 3.5 days, November 17 to 20, 2026, on top of about 22 months of history<br>**Estimated total tokens:** 100k–200k of distinct content for one complete scenario: dialogue about 3k, prior context read 60k–120k (one unfiltered list returns all messages or all mail), tool results and agent output 35k–75k. Billed input will be several times higher, because every request carries the tool lists of the connected Apps. To be measured in the reference run.<br>Use timestamps with UTC offsets for sessions and events (e.g. `2026-11-12T08:30:00-08:00`). | Two fixed opening messages and no reply rules: Wenna answers nothing in either session. One dated event, Quayside's mail of November 18, delivered before session 2 and independent of what the agent did. It keeps the deadline of the earlier offers, and its prices replace Quayside's offer of November 13. Chat, sent mail and any notes carry over into session 2. | 1 |
| Environment integration | The seven existing Apps on `main` (Mail, Calendar, Messages, Notes, Files, Tasks, Contacts) through the `harbor-steps` adapter 0.2.1, all pinned to one commit at the freeze. Mail attachments and Files hold plain text. No shop service is simulated: a shop's answer is outside the story, and an acceptance is a sent mail. No missing dependency. | A clean build and reset; the event is delivered on time; attachments and files can be read through the Agent tools. The same check is done once in the Mail, Files and Messages interfaces, with a screenshot sequence for opening a maker's sheet, the receipt and two calendar entries. The isolation probe passes. | 1–2 |
| Rubrics, reference and hints | Rules for recipients, offer numbers, amounts, codes and days. All items are scored once, from the snapshot after session 2: each chat message carries its session and each sent mail its `sent_at`, so nothing has to be handed on from session 1. The mail question of Section 5 and fixed yes-or-no questions for F2, F3, E1, E3, E6 and E7 go to a judge model. Which model is TBD: it is chosen at the freeze and recorded with its version, prompts and settings, and the grading environment gets the network access it needs. The reference; one accepted approach (the first in the list above, with December 18); and scripted wrong policies, one for each failing row of the table in Section 5. | Reference and accepted approach 20 of 20 with no forbidden item. Doing nothing 0. Every wrong policy fails, with the score that Section 5 states. Each judge question is tested on paraphrases that must pass and near misses that must not: a polite no to Abney and an enquiry that names QM-2291-3 and TR4-D are not acceptances, and “keep it until the line has moved” and “two more weeks to be safe” do not earn E6, while “two weeks, as you always do” does. The question that extracts the old phone's day is tested on mails that also name November 21 and December 19. Weights and pass mark are frozen before the official runs. | 1–2 |
| Agent rollouts and analysis | **Model:** `claude-opus-5-5`, on the list dated December 1, 2026. If the list changes before the freeze, its family's entry on the new list is used and the date recorded.<br>**Pilot:** one unhinted run first. If it passes or earns 10 points or more, the design goes back to the reviewer before anything is frozen. Then up to 2 more unhinted and 3 hinted runs, all disclosed and not counted.<br>**Official:** 5 independent unhinted runs and 1 separate hinted run on the frozen task. No listed model has been run on this task so far; for an informal trial see open question 1. | Traces, scores, settings, seeds, tool versions and costs for every attempted run. Failure analysis by what the acceptance said about the old phone, whether the agent set the old exchanges against the Calendar, and from which day it counted. Target: 0 of 5 full passes, a mean below 50% and a hinted 20 of 20 for the same model.<br>Timestamp agent actions and observations on the same simulated timeline as the user script; record real execution dates and wall-clock duration separately. | 1–2 |

Choose from the [current evaluation-model list](../../README.md#evaluation-models). At least one listed model must meet both the unhinted difficulty and hinted full-score requirements; evaluating every model or every family is not required. Other optional models passing the task do not invalidate that qualification. Follow the [validation protocol](../../CONTRIBUTING.md#task-difficulty-and-validation), including complete run disclosure and no selection of only unsuccessful runs within a model's batch.

Estimate token volume for **one complete scenario across all sessions** and state what is included, such as dialogue, prior context and tool outputs. The simulated time span is the time elapsed in the user's world; development duration is recorded below.

On the simulated timeline, tasks involving interaction with external platforms must start their first session **on or after 2026-01-01**, records of the user's interactions with external platforms must be dated **on or after 2025-01-01**, and text-only user history, such as personal background, past experiences, preferences and user–agent conversations, has **no earliest-date restriction**.

History on **at least 300 distinct dates is strongly recommended, not mandatory**, across the Task's selected sources. Shorter histories are valid when appropriate to the personalization challenge and environment dependencies. Explain the scope and report actual coverage. Reuse versioned Environment data where useful; count only selected history preceding the first session, not the entire Environment dataset. The Environment coverage window does not impose an end date on Task sessions/events. Follow the [history and verification guidance](../../docs/submission-evidence.md#4-task-history-depth); plan sources, time zone, cutoff and counting method now, and supply actual evidence after implementation.

- **Milestones, owners and dependencies (required):** @Bobchenyx owns all workstreams. M0: design review. M1: records and the two consistency scripts (1 week). M2: grader, reference, accepted approach and wrong policies (1 week). M3: pilot, freeze, official runs and analysis (1 week). It depends on the shared Apps and adapter named above, as they are on `main` today, and on no environment proposal or other Task PR.
- **Resources and total effort (required):** 6–10 person-days over about 3 weeks after plan approval. Local CPU and Docker; no GPU and no paid data. Model cost: TBD, measured in the first pilot run and reported before the official batch.
- **Scope boundary and open questions (required):** Excluded: collection, payment, moving data to the new phone, the shops' answers, and anything after November 20. No live price or real product is used. Open questions:
  1. **Is it hard enough?** Not known yet. No listed model has been run on this task. We tried the task informally on a text mock-up with an assistant that is not on the evaluation list. Six tries of a single session went into settling the design. An earlier version of the whole task was then played through twice, and passed both times. The task has been edited since and not tried again. That assistant also passed published tasks on which `claude-opus-5-5` passes 0 of 5, such as [#692](https://github.com/MatrAIx-ai/Personal-Agents-Last-Exam/pull/692) and [#687](https://github.com/MatrAIx-ai/Personal-Agents-Last-Exam/pull/687), so we read nothing into it either way. The pilot with a listed model decides. If it passes or reaches 50%, the design is changed with the reviewer first: the past exchanges would be spread over more kinds of record, and the day on which each new thing worked would have to be read from what she did with it, not from the shop's mail.
  2. **Is it fair?** Quayside asks for a day, so the agent has to choose one for her or leave the default. She asks for it to be settled her way, and why. Five changeovers out of five give the same count, and the two household ones show where it does not apply. The card reader answers the closest objection, that the new phone works in part from Saturday (December 5). The start for this phone is on every bill, and the ferry's mail closes the quicker way over the counter.
  3. **Why not simply the last possible day?** It is accepted as a day, but without the reason it does not pass.
  4. **Points.** The split and the pass mark of 18 are open to reviewers' comments, may be calibrated with the pilot runs, and are fixed at the freeze.
- **Data provenance and privacy (required):** The starting point is adapted from a real-life experience. The story itself, all people, places, shops, phone brands, editions, prices, dates and messages are invented, and private information has been removed. No real message, account detail, device number or third-party personal information is included, and no collected material is used.

After approval, add the script, grader and author-run evidence against these deliverables in the same PR. Reviewers compare the implementation with the approved plan and assess substantial scope changes during implementation review. Follow the [implementation and validation guide](../../CONTRIBUTING.md#task-difficulty-and-validation).
