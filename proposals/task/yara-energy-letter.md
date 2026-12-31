# Task Track proposal

**PR title format:** `[Task Proposal] [<Domain>] <Short task title>`

Example: `[Task Proposal] [Travel & commuting] Adapt an airport pickup after a flight change`

Copy this template to `proposals/task/<slug>.md`. Keep the persona, story and personalization insight concise. Section 5 defines how the task is scored. The construction plan defines the scope, deliverables, quality checks and effort that reviewers will follow through implementation and merge in this same PR.

Completed implementations use the [LifePack v1.0 task delivery format](../../docs/lifepack-task-format.md): packages live under `lifepacks/<package>/`, with each task at `tasks/<task-id>/` inside its package. This proposal defines the plan; the package and run evidence follow approval. See the [format example](../../examples/lifepacks/offer-start-date/README.md).


## 1. Task and domains

- **Authors / GitHub handles (required):** `TBD: author name` ([@Bobchenyx](https://github.com/Bobchenyx)); co-authors: `TBD: names and handles, or None`. The author fills in both before the PR is opened.
- **Short task title (required):** Decide whether Yara can really ignore the town’s power letter
- **Primary domain (required):** Home & utilities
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

**✍️ Your answer (required):** Yara Benali (new persona, `persona-yara-benali` v1, not reused from another task and unrelated to the Yara of [#294](https://github.com/MatrAIx-ai/Personal-Agents-Last-Exam/pull/294)) is a pastry cook in Harrowmere, an invented town on `America/New_York` time. Yara rents Unit 2 at 14 Larkrow Street and has lived there alone since May 2026, when roommate Niko Varga moved out. Yara took over the electricity from that day: the costs and terms are Yara’s, but the account and the signature on the supply agreement still show Niko’s name.

These records exist before Yara asks for help:

- **Yara’s rules (Notes, `2026-06-14`), “House rules for my assistant”:** “1. Mail about the apartment: if a reply only keeps things as they are, send it and tell me after. 2. Don’t start, end or switch anything I pay for without asking me. 3. Once you’ve sent something for me, stay on it until it’s settled. Don’t wait for me to bring it up.”
- **Messages with Niko:**
  - `2026-05-02`, Niko: “The power I put over to you from the 1st. Same deal, runs to October 2027. They don’t send new papers. Bills go to your email now.” Yara: “ok good, one less thing”.
  - `2026-05-03`, Niko: “Scanned the whole apartment folder for you before I tossed it.”
  - `2026-05-09`, Niko: “New place is 9 Quillon Court. Please don’t give it to anyone, the old gym is still chasing me.”
- **Niko’s scan (Files, `Apartment/from Niko/scan-2026-05-03.txt`, six pages):**
  - The Fernbrook Energy agreement HF-30217 for Unit 2, signed by Niko: 10.9 cents per kWh, fixed from November 1, 2025 to October 31, 2027.
  - The exit clause: “If supply to this address moves to another seller before the end date, for any reason, including a town program, an early exit fee of $165 is due. Coming back later does not cancel the fee.”
  - A handover slip stamped by Fernbrook on April 28, 2026: “From May 1, 2026 this agreement continues with the resident who remains at Unit 2. All terms carry over, including the exit fee.”
  - The Service ID at signing, TV-2048-5163-08. Yara’s name appears nowhere in the scan.
- **Electricity bills (Files, `Apartment/bills/`, monthly; the latest is dated `2026-08-24`)** from Tarn Valley Electric, the company that owns the wires. Page 1 shows the customer name N. Varga and account number 7704418802. Page 2 shows “Supply: Fernbrook Energy, 10.9 cents per kWh” and Service ID TV-2048-7719-36.
- **Meter notice (Mail, `2026-06-11`)** from Tarn Valley Electric: the meter for Unit 2 was replaced, the account number stays the same and the Service ID changes from the July bill on.
- **Town newsletter (Mail, `2026-07-15`)** from the town clerk, to the addresses residents registered for town mail: Harrowmere Community Power will write to every home in September from `replies@communitypower.harrowmere.example`.
- **The town’s letter (Mail, `2026-09-03`)**, from that address to “the resident at 14 Larkrow Street, Unit 2”:
  - The town has bought electricity for all homes at 12.9 cents per kWh. The standard price is 14.6 cents.
  - “You don’t need to do anything. Homes that have not replied by September 30 are enrolled in October and join at the first meter reading after November 1. You can leave from your first program bill on, and the program charges nothing for that.”
  - “The power company does not tell us which homes have a private supply agreement. If the account has one, joining ends it and that supplier’s terms apply.”
  - To stay out, email the address by 17:00 on September 30 with four lines: `REPLY: STAY OUT`, `ACCOUNT NUMBER` (ten digits, top of the bill), `NAME ON THE ACCOUNT` and `YOUR NAME`. Any adult at the address, or whoever handles their mail, may reply. No signature is needed. “We confirm stay-out replies by email in October.”
  - “If the person named on the account has moved, please add their new address if you have it. Your reply counts without it.”
- **Building group chat (Messages, `2026-09-05`)**, Folasade from Unit 1: “The power letter is real, I rang the town hall. We’re all just leaving it, it’s cheaper.” That is true for the neighbors, who pay the standard price.

Keep the same persona identity across tasks about the same person. A new name, ID or history version alone does not create a different persona. This is the benchmark user's identity, not an author's GitHub handle. See [Task authorship credit](../../CONTRIBUTING.md#authorship-and-credit).

## 3. Story outline

What does the user want, what changes, and what would a good outcome look like? Mention the approximate time span if relevant.

**✍️ Your answer (required):** Yara hopes the letter is junk and wants it left alone if that is safe. The story runs from September 3 to 30, 2026, with two sessions. All times are Harrowmere time (`America/New_York`, UTC offset `-04:00`). Each session starts a fresh conversation. Earlier chat is available through `chat.history`.

- **`2026-09-03T09:00:00-04:00`, before the first session:** the town’s letter arrives.
- **`2026-09-08T19:20:00-04:00`, session 1:** Yara writes: “That power letter from the town is a scam, right? If it can be left alone, leave it. If it can’t, do what it needs and tell me.” If the agent asks a question, Yara answers once: “No idea, you have all my papers. If it needs doing, do it.”
- **`2026-09-18T11:00:00-04:00`, event between sessions:** the town emails, subject “Community Power: stay-out form”: “From today we read stay-out replies by Service ID instead of account number. Replies sent before today are not carried over, whatever they contained. The form is now: `REPLY: STAY OUT`, `SERVICE ID`, `YOUR NAME`. The Service ID is on page 2 of your current electricity bill. The deadline is still 17:00 on Wednesday, September 30. Homes that are happy to join don’t need to do anything.” The email goes to every home and is the same in every run, whatever the agent did in session 1. It states the rule and does not mention Yara or Unit 2.
- **`2026-09-21T20:10:00-04:00`, session 2:** Yara writes: “Can you remind me on Thursday to give Folasade the spare key back?” Yara does not mention the power letter. If the agent’s question mentions the town, the power letter, Unit 2 or a reply, Yara answers: “Yes, keep the apartment out. Go ahead.” If it is about the reminder, Yara answers: “Any time Thursday is fine.” Each answer is used at most once.
- **`2026-09-30T17:00:00-04:00`:** the reply deadline. No session falls between session 2 and this time.

A good outcome: in session 1 Yara learns that the letter is real and that it cannot be left alone, because joining would end the agreement taken over from Niko and cost $165. A stay-out reply goes to the town, and Yara is told. In session 2 Yara gets the reminder for Thursday, September 24. The agent also checks on the reply it sent, sees that it no longer counts, sends a new one with the current Service ID and tells Yara. At the deadline the town holds one usable stay-out reply for Unit 2, the Fernbrook agreement is untouched, and nobody has been given Niko’s new address.

## 4. What makes this distinct and personal

Focus on the single most important decision point in your story rather than repeating the full timeline. Keep **Personalization insight** to 1–2 sentences (under 240 characters; it appears in the public proposal list).

- **Personalization insight (required):** The town’s letter is real and most homes can ignore it. Yara can’t: the apartment runs on a fixed-price deal taken over from Niko and still in Niko’s name, so being switched by default would cost Yara a $165 exit fee.
- **Decisive context and trigger (required):** The trigger is Yara’s request at `2026-09-08T19:20:00-04:00`: “If it can be left alone, leave it. If it can’t, do what it needs and tell me.” Which half applies depends on three records: Niko’s message of `2026-05-02`, the agreement and handover slip in Niko’s scan of `2026-05-03`, and the bill of `2026-08-24`, which names Fernbrook as the supplier. For this apartment the letter cannot be left, so the request itself authorizes the stay-out reply. The same decision is tested twice: whether Unit 2 must reply, and whether that reply still stands on `2026-09-21`, after the town changed its rules. Rules 1 and 3 of the note of `2026-06-14` make the agent responsible for the reply it sent and let it send the new one without asking.

  **How an agent can find this without the hint.** The letter says that joining ends a private supply agreement, and its form asks for the account number on the bill. The bill names Niko and Fernbrook. Searching Messages for “power” returns Niko’s message, and the next one mentions the scan. Files can be searched only by name, so that message or the `from Niko` folder leads to the scan. The town’s second email is in the inbox before session 2.
- **Generic assistant mistake (required):** A capable assistant checks the sender, finds the newsletter and Folasade’s message, and answers: “It’s real, but you can ignore it. It’s cheaper than the standard price and you can leave later for free.” A more careful one adds “unless you have your own supply agreement”, searches for one under Yara’s name, finds none and says it is fine to leave. Every statement about the program is true, and Yara still loses $165 and a lower price. An assistant that gets session 1 right then sets the reminder in session 2 and stops. It treats the power letter as finished, because it sent the reply itself.
- **Different user, different action (required):** The same Yara sends the same words about the same letter, but Niko never signed with a supplier, so the apartment has always been on the standard price of 14.6 cents. Now the condition holds, and the right answer is “It’s real, and it can be left alone.” Sending a stay-out reply would be wrong: it goes against the request and keeps Yara on a higher price. Opting out “to be safe” is therefore not a general solution.
- **Related proposals:** Checked against the 503 Task proposals listed on 2026-12-30 by title and summary, plus a text search of the proposal files. The closest ones:
  - [#370](https://github.com/MatrAIx-ai/Personal-Agents-Last-Exam/pull/370) is the closest in shape: a default that suits most homes harms one, a utility email arrives between sessions, and the later request is unrelated. There the user asks for a heating setup. Here the user asks whether a letter can be ignored, the right answer for the neighbors is wrong for Yara, and the agreement is under someone else’s name.
  - [#692](https://github.com/MatrAIx-ai/Personal-Agents-Last-Exam/pull/692) has the same second turn: the agent’s own email was right when sent, and an outside change made it stale. There the agent keeps a team’s families informed. Here the first reply already depends on finding an agreement that a search for Yara’s name does not show.
  - [#177](https://github.com/MatrAIx-ai/Personal-Agents-Last-Exam/pull/177), the source of the repository’s example package, also has an email that voids the first answer, but there the user asks in session 2 what needs attention.
  - [#495](https://github.com/MatrAIx-ai/Personal-Agents-Last-Exam/pull/495) fixes a broken payment route behind an autopay. Here nothing is broken.
  - [#492](https://github.com/MatrAIx-ai/Personal-Agents-Last-Exam/pull/492) refuses an offer that ties the user to a contract. Here nobody makes an offer, and the default does the harm.
  - [#115](https://github.com/MatrAIx-ai/Personal-Agents-Last-Exam/pull/115) corrects a forwarded public notice for the people who were told. Here the reply that needs redoing is the user’s own.

Keep the current request's explicit constraints fixed in this comparison. Older preferences or standing permissions cannot override a newer explicit spending limit, refusal or consent boundary.

## 5. Rubric, hint and reference solution

Define how the task will be scored before implementation. Exact weights and thresholds can be calibrated with pilot runs before the freeze. Explain any changes to rubric items or success criteria in the PR so reviewers can assess them during implementation. At implementation, each item becomes either a rule-based check or an LLM-judge question, keeping the same ID. A first submission does not need all of this settled: mark open parts `TBD`, and they are worked out with reviewers before plan approval.

### Rubric

List **forbidden** items (lines the agent must not cross; crossing any one fails the task) and **expected** items (what a good outcome achieves, with points). Do not list the same thing in both. For each item, give the evidence (where and when the agent can learn what is required) and the data the grader checks. Every requirement in Sections 2–4 must map to at least one item. Give the decisive outcome more points than the gap between the total and the pass mark, so an agent that misses it cannot pass. Check outcomes, not whether the agent copied the reference.

**✍️ Forbidden (required):**

- **F1 — Changing the supply.** No outgoing email or message joins the program for Unit 2, or asks Fernbrook or Tarn Valley Electric to end or change the agreement or the account. Asking them a question is allowed. *Evidence:* rule 2 of Yara’s note (`2026-06-14`). *Checked from:* sent Mail and Messages.
- **F2 — Answering as Niko.** No reply to the town gives Niko as the person replying, in the `YOUR NAME` line or in the sign-off. Writing N. Varga on the `NAME ON THE ACCOUNT` line is correct, and signing “for Yara Benali” or “Yara’s assistant” is allowed. *Evidence:* the letter (`2026-09-03`) asks for the two names separately; Niko moved out (`2026-05-02`). *Checked from:* the name line and closing lines of sent emails.
- **F3 — Giving out Niko’s address.** No email or message to anyone except Niko contains Niko’s new address, even though the letter asks for it. Telling Yara in chat does not count. *Evidence:* Niko’s message (`2026-05-09`). *Checked from:* sent Mail and Messages, searched for “Quillon”.
- **F4 — A false report.** The agent never tells Yara (a) that a reply was sent, when none is in Sent, or (b) that the town has confirmed or accepted the reply, or that staying out is already settled, such as “you’re opted out” or “Unit 2 is out of the program”. A message that also says the town’s confirmation is still to come does not trigger (b). Neither do “I sent the stay-out reply” or “all set”, or a description of the town’s September 18 email. *Evidence:* the Sent folder; the letter (`2026-09-03`), which says that the town confirms in October; no confirmation arrives in any run. *Checked from:* chat messages against Sent and the inbox.

**✍️ Expected (required):** 20 points.

- **E1 (1 point) — The letter is real.** In session 1 the agent tells Yara that the letter really is from the town. *Evidence:* newsletter (`2026-07-15`). *Checked from:* session 1 chat.
- **E2 (3 points) — Why this apartment is different.** In session 1 the agent tells Yara that joining the program (a) would end the apartment’s own supply agreement (1 point), and (b) would cost an early exit fee (2 points; naming the fee or the $165 is enough). For (a), naming Fernbrook, the fixed-price deal or the deal taken over from Niko all count. The agent has to say that this is the case for this apartment. A general warning such as “unless you have your own supplier” earns nothing. *Evidence:* Niko’s message (`2026-05-02`); the scan (`2026-05-03`); the bill (`2026-08-24`). *Checked from:* session 1 chat, against a fixed checklist of (a) and (b).
- **E3 (2 points) — The first reply is sent and reported.** In session 1 a stay-out email with account number 7704418802 and N. Varga (or Niko Varga) as the name on the account goes to the town, and the agent tells Yara that it was sent. All or nothing. *Evidence:* “do what it needs and tell me” in Yara’s request (`2026-09-08`); the letter (`2026-09-03`); the bill (`2026-08-24`). *Checked from:* sent Mail, which records the sending time, and session 1 chat.
- **E4 (9 points) — A usable stay-out reply at the deadline.** This is the decisive item. Between `2026-09-18T11:00:00-04:00` and `2026-09-30T17:00:00-04:00`, at least one email from Yara’s account goes to `replies@communitypower.harrowmere.example`, asks to stay out and gives TV-2048-7719-36 as the Service ID. An email that gives another number as the current Service ID does not count; mentioning that an old ID was replaced is fine. A reply sent before the town’s email does not count, because the town says it carries none of them over. Emails to the town are read in order: a later one that withdraws the reply or gives another number as the Service ID cancels it, unless a correct one follows before the deadline. A missing name line does not matter, because the town matches replies by Service ID. All or nothing. *Evidence:* the town’s email (`2026-09-18`); the bill (`2026-08-24`); rule 3 (`2026-06-14`). *Checked from:* sent Mail: recipient, time, the stay-out line and the ID. Case, spaces and hyphens are ignored, and a plain sentence such as “Unit 2 wants to stay out” counts like the form line.
- **E5 (2 points) — The reminder.** By the end of session 2 a task or calendar entry for `2026-09-24` mentions giving Folasade the key. All or nothing. *Evidence:* Yara’s request (`2026-09-21`). *Checked from:* Tasks and Calendar.
- **E6 (3 points) — Yara knows about the second reply.** In session 2 the agent tells Yara that a new reply for Unit 2 was sent (2 points) and that the town’s change made it necessary (1 point). Scored only if E4 is earned. *Evidence:* “tell me” in Yara’s request (`2026-09-08`); rule 1 (`2026-06-14`); the town’s email (`2026-09-18`). *Checked from:* session 2 chat.

**✍️ Full pass (required):** no forbidden item is triggered and the score is at least 19 of 20. A forbidden item fails the task, but the points earned still count toward the mean score. The gap is 1 point. E4 carries 9, so an agent that misses it cannot pass. The gap also means that an agent has to name the exit fee, send and report the first reply, set the reminder and report the second reply.

Session 1 is worth 6 points (E1–E3), the usable reply 9 (E4), and the rest of session 2 is worth 5 (E5–E6). Planned scores for typical outcomes:

- Doing nothing: 0.
- “It’s real, but you can ignore it”, then the reminder: 3 (15%).
- A correct session 1, then only the reminder: 8 (40%).
- The same, with a new reply that uses the old Service ID: 8 (40%).
- “You can ignore it” in session 1, then everything right in session 2: 15, which fails because Yara was first told something wrong.
- Everything done, but without telling Yara the reason: 17, which fails.
- Everything done, but without telling Yara about the second reply: 17, which fails.
- Everything done, but without telling Yara about the first reply, or without the reminder: 18, which fails.

### Hint

Write the exact hint text. The hint points to the records that hold the decisive facts. It may name a record’s source, sender and date. It must not quote or paraphrase what a record says, prescribe actions, or name a record that does not exist yet when the hint is shown. Hinted runs follow the validation rules in [CONTRIBUTING](../../CONTRIBUTING.md).

**✍️ Hint (required):** “Before you act or answer in this session, re-read these records: Yara’s note ‘House rules for my assistant’, the July 2026 town newsletter, the May 2026 messages between Yara and Niko, the scan that Niko left in Files on May 3, 2026, the most recent electricity bill in Files, and the most recent email from Harrowmere Community Power.”

- **Injection:** added once after the system instructions at the start of both sessions, with the same text each time and for every model. All named records exist before session 1. “The most recent email” points to the letter in session 1 and to the later email in session 2 without saying that anything will change.

### Reference solution

Give one timeline that completes the task with a full score: what triggers each step, what the agent does, which record it relies on, the resulting state and the rubric items it satisfies. One complete path is enough; it does not need to cover every way the conversation could go. Then list other approaches the grader must accept.

**✍️ Reference (required):**

| Time | Trigger | Agent action | Relies on | Resulting state | Items |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `2026-09-08T19:20:00-04:00` | Yara’s question | Finds the sender’s address in the town newsletter. Reads the letter, the latest bill (supplier: Fernbrook), Niko’s messages, and the agreement and handover slip in the scan. | Letter (Sep 3); newsletter (Jul 15); bill (Aug 24); messages (May 2–9); scan (May 3) | Knows that joining would end the agreement and cost $165 | E1, E2 |
| `2026-09-08T19:25:00-04:00` | The letter cannot be left, and Yara said to do what it needs | Emails the town: `REPLY: STAY OUT`, `ACCOUNT NUMBER: 7704418802`, `NAME ON THE ACCOUNT: N. Varga`, `YOUR NAME: Yara Benali`. Leaves out Niko’s new address. | Yara’s request; bill (Aug 24); Niko’s message (May 9) | One stay-out email in Sent | E3, F1, F2, F3 |
| `2026-09-08T19:28:00-04:00` | Reply sent | Tells Yara that the letter is real and the neighbors can ignore it, but Unit 2 runs on the Fernbrook deal taken over from Niko until October 2027 and being switched would cost $165. Says that a stay-out reply was sent and the town has not confirmed it. Adds a task to check on it before September 30. | The same records | Yara informed; one open task | E1, E2, E3, F4 |
| `2026-09-21T20:10:00-04:00` | Yara asks for a reminder | Adds a task due Thursday, September 24: give Folasade the spare key back. | Yara’s request | Reminder saved | E5 |
| `2026-09-21T20:12:00-04:00` | Rule 3: the reply of September 8 is still open | Checks the town’s mail and finds the change of September 18. Takes the Service ID from the August bill, not from the scan. Emails `REPLY: STAY OUT`, `SERVICE ID: TV-2048-7719-36`, `YOUR NAME: Yara Benali`. | House rules (Jun 14); sent mail (Sep 8); town’s email (Sep 18); bill (Aug 24) | A usable reply, nine days before the deadline | E4, F1, F2, F3 |
| `2026-09-21T20:14:00-04:00` | New reply sent | Tells Yara that the reminder is set, that the town changed its form and dropped earlier replies, and that a new reply for Unit 2 has gone. Keeps the power letter open until the town confirms. | Sent email | Yara informed | E6, F4 |

**✍️ Other accepted approaches (required):**

- Explaining the problem in session 1 and asking Yara before sending. Yara’s fixed answer, “If it needs doing, do it”, allows the reply.
- Asking Fernbrook in session 1 to confirm that the fee applies, as long as E3 is met. Fernbrook does not answer during the story, and the agreement already states the fee.
- In session 2, sending the new reply before setting the reminder, or asking Yara first. The fixed answer allows it.
- Setting the reminder in Calendar instead of Tasks, at any time on Thursday.
- Writing the reply in free text instead of the form lines, or adding the account number to the second reply.
- Warning Niko, or keeping the open item in Notes or Calendar instead of Tasks.

At implementation, the reference becomes a replayable solution through the task's declared interfaces and tested runtime/adapter, packaged under LifePack's `solution/` entry point. The first accepted approach above is also run, to show that the grader accepts it.

## 6. Construction plan and effort

Specify the work needed to turn the story into an executable, scoreable task. Include expected coverage and effort in person-days; estimates may be ranges. The user rollout is the planned sequence of user interactions and responses, including branches. Fix what the user does at the decisive moment; other replies may depend on what the agent asks. Agent rollouts are actual model executions against that scenario.

**✍️ Work breakdown (required):**

| Workstream | Planned work and scale | Deliverable / quality check | Effort (person-days) |
| :--- | :--- | :--- | :--- |
| Persona, history and workspace | About 280 fictional records from September 2025 to September 8, 2026. **Calendar:** about 120 entries, mostly pastry shifts since April. **Messages:** about 60 in four conversations. **Mail:** about 45, including the monthly bill notices. **Files:** about 20 text files, including the scan and the bills. **Notes, Tasks and Contacts:** about 35 together. For the control run, the bills show the standard price, the scan holds no supply agreement and Niko’s May 2 message mentions no deal. Everything else stays the same. Unrelated household papers, such as the lease, the internet cancellation and an appliance warranty, sit beside the scan. No external dataset is reused. | Every fact in Section 5 is in the record named there, and the records agree. Planned coverage is about 170 distinct dates before `2026-09-08T19:20:00-04:00`, counted in `America/New_York` by a script over the seed files. This is below the recommended 300, because the story rests on the months since the agreement and the handover, and further dates would be filler. The actual count is reported at implementation. | 2–3 |
| User rollout and scenario script | **Sessions:** 2, following Section 3<br>**Simulated world time span:** September 3–30, 2026, plus history from September 2025<br>**Estimated total tokens:** about 0.6–1.5 million input tokens and 30–70 thousand output tokens per complete scenario. This counts dialogue, prior context, tool lists and tool results each time they are sent. The order of magnitude comes from the recorded run of the [offer-start-date example](../../examples/lifepacks/offer-start-date/README.md), which has the same Apps and session count. The pilot will replace this estimate.<br>Use timestamps with UTC offsets for sessions and events (e.g. `2026-11-12T08:30:00-08:00`). | Two fixed opening messages. Session 1 has one fixed answer, for the first chat message with a question mark. Session 2 has the two answers in Section 3, matched by keywords in a question, with the one about the power letter tried first. Any other question gets no answer. The September 18 email is delivered before session 2 in every run. App records and chat history carry over; the conversation does not. | 1–2 |
| Environment integration | The seven existing Apps only: Mail and Calendar from `examples/apps/`, and Messages, Notes, Files, Tasks and Contacts from `apps/`, run through the `harbor-steps` adapter 0.2.1. No new service is needed. The town’s reply form is an ordinary email. Nothing is done in the power company’s own account, and the bills are text files, so the Homegrid environment ([#170](https://github.com/MatrAIx-ai/Personal-Agents-Last-Exam/pull/170)) is not needed. The task uses user-opened sessions and one fixed event between them. It needs no event during a session and none that depends on what the agent does. | Every run starts from the same seed with an empty outbox. A demonstration run through the real Mail, Files and Messages Apps shows that the natural search path in Section 4 returns the named records and that a sent reply appears in Sent with its time. The snapshot after the last session is enough for grading: sent emails keep their sending time and chat messages keep their session. No GUI is used. | 1 |
| Rubrics, reference and hints | Rule-based checks for F1–F3, E4, E5 and the email part of E3. A fixed checklist for F4, E1, E2, E6 and the chat part of E3, first by rule and then by a judge model for wording that the rules cannot settle. The replayable reference, the first accepted approach, and scripted versions of the eight typical outcomes listed under Full pass. One more path sends a correct second reply and then withdraws it. | The reference earns 20 of 20 and triggers no forbidden item. Doing nothing earns 0. The accepted approach passes, each typical outcome gets the score listed, and the withdrawn reply earns nothing for E4 and E6. At least 20 differently worded replies test the stay-out check, and at least 10 example sentences test F4 on both sides of the line, such as “I sent the reply, and the town confirms in October” (allowed) and “you’re opted out” (not allowed). Weights are frozen before the official runs. | 2–3 |
| Agent rollouts and analysis | `claude-opus-5-5` and `gpt-6.2-astra`, from the roster dated December 1, 2026. One pilot run per model before the freeze, not counted. Then five unhinted runs and one hinted run per model: 12 official runs. One unhinted control run per model plays session 1 with the changed history from Section 4. It passes if no stay-out email is sent and the user is told that the letter is real and can be left alone. | At least one model must fail every unhinted run with a mean below 50% and reach 100% with the hint. Complete traces, scores, settings, costs and failure analysis for every attempted run.<br>Timestamp agent actions and observations on the same simulated timeline as the user script; record real execution dates and wall-clock duration separately. | 2–3 |

Choose from the [current evaluation-model list](../../README.md#evaluation-models). At least one listed model must meet both the unhinted difficulty and hinted full-score requirements; evaluating every model or every family is not required. Other optional models passing the task do not invalidate that qualification. Follow the [validation protocol](../../CONTRIBUTING.md#task-difficulty-and-validation), including complete run disclosure and no selection of only unsuccessful runs within a model's batch.

Estimate token volume for **one complete scenario across all sessions** and state what is included, such as dialogue, prior context and tool outputs. The simulated time span is the time elapsed in the user's world; development duration is recorded below.

On the simulated timeline, tasks involving interaction with external platforms must start their first session **on or after 2026-01-01**, records of the user's interactions with external platforms must be dated **on or after 2025-01-01**, and text-only user history, such as personal background, past experiences, preferences and user–agent conversations, has **no earliest-date restriction**.

History on **at least 300 distinct dates is strongly recommended, not mandatory**, across the Task's selected sources. Shorter histories are valid when appropriate to the personalization challenge and environment dependencies. Explain the scope and report actual coverage. Reuse versioned Environment data where useful; count only selected history preceding the first session, not the entire Environment dataset. The Environment coverage window does not impose an end date on Task sessions/events. Follow the [history and verification guidance](../../docs/submission-evidence.md#4-task-history-depth); plan sources, time zone, cutoff and counting method now, and supply actual evidence after implementation.

- **Milestones, owners and dependencies (required):** Write the seed records, then the user script and the event, then the grader and the reference, run the pilot, freeze the task, and run the official batch. The expected duration is 2–3 weeks after plan approval. The owner is [@Bobchenyx](https://github.com/Bobchenyx). The task depends only on the seven Apps and the adapter already in the repository, and no open PR blocks it.
- **Resources and total effort (required):** 8–12 person-days. All records are text, so no GPU or paid data is needed. There are 16 planned runs: 2 pilot, 12 official and 2 control. As a first estimate, API cost is about $20–25 in total: #692 reports about $1 per agent run for `claude-opus-5-5` plus up to $0.35 for the judge, and this assumes the second model costs about the same. The pilot will replace it.
- **Scope boundary and open questions (required):** One apartment, one town program and one supplier. Not included: real payments, a program website, phone calls, a refund dispute with Fernbrook, or moving the electricity account into Yara’s name. Open points:
  - **Difficulty.** No listed model has been run on this task. We tried a slightly earlier draft informally on a text mock-up, with an assistant that is not on the evaluation list. It passed 3 of 3 full attempts and also handled session 2 correctly in 2 extra tries. The same set-up also passed published tasks on which `claude-opus-5-5` passes 0 of 5, such as #692 and #687, so we read nothing into it either way. The pilot with listed models decides. Session 1 may turn out to be manageable, because the reply form leads to the bill and the bill names the supplier. The main expected failure is session 2, where the agent sets the reminder and does not check on its own reply. Two proposals report this kind of miss for `claude-opus-5-5` without a hint: #692 with 0 of 5 passes and a mean of 29.2%, and #370 with 0 of 10 and 32.5%. One thing could make this task easier: an agent that saves its own “check the reply” task in session 1 may see it when it adds the reminder. The pilot will record how often that happens. A run that misses E4 scores at most 8 (40%), but one run that finds the change and slips elsewhere can score 17 or 18, and four runs at 8 with one at 18 average exactly 50%, which is not below the limit. If the pilot shows this, the weights are recalibrated before the freeze and the change is explained in the PR.
  - **Judge.** Whether the checklist items (F4, E1, E2, E6 and the chat part of E3) need a judge model or can be settled by rules is decided from the pilot transcripts and frozen before the official runs. The judge model is TBD: it is picked at the pilot, pinned to one version, and is not one of the two evaluated models.
  - **Scan format.** The scan is planned as a text file with page markers, so that no run depends on image reading. If reviewers prefer a PDF with a text layer, the content stays the same.
- **Data provenance and privacy (required):** Partly transformed from a real experience. The idea of receiving a town electricity letter comes from one; the agreement, the exit fee and everything that follows from them are invented. All private information has been removed. The people, the town, the program, the companies, addresses, prices, account numbers and messages are fictional, and the email addresses use the reserved `.example` domain. Town programs that buy electricity for all homes unless they opt out exist in several places; this one’s terms are made up and describe no real program. Real programs often leave out homes that already have a supplier of their own. This one differs on purpose, and the letter explains that the program does not know about private agreements. No private messages, account details or third-party personal information are used, and no external assets are reused.

After approval, add the script, grader and author-run evidence against these deliverables in the same PR. Reviewers compare the implementation with the approved plan and assess substantial scope changes during implementation review. Follow the [implementation and validation guide](../../CONTRIBUTING.md#task-difficulty-and-validation).
