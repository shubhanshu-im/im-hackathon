# Demo Video Script — IndiaMART OpenProject Ticket Automation

> Recording flow: one continuous video covering **both agents**. Spoken time targets ≈ **3:30**; total video runtime with on-screen agent activity will land around **5–7 min**. You don't have to talk over every second — the `⏸` beats are pauses for the screen to speak. Aim for ~110 words/minute, clear demo cadence (slower than conversation).

---

## 0:00 — Cold open  ⏱ ~0:25

**🎬 On screen:** VS Code with the project directory visible. Two agent files in the file tree: `openproject-onboarding.agent.md` and `openproject-generic-ticket.agent.md`.

**🗣 Say:**

> Every new hire at IndiaMART loses their first two days the same way — re-typing the same ten access requests into OpenProject. And every existing engineer has lost a sprint to ticket ping-pong, where the approver asks "what version, what logs, what's the urgency?" two days after submission.
>
> Both problems are about the same thing — ticket quality at submission time. We built two Claude Code agents that fix both ends of it. Let me show you.

---

## 0:25 — Setup beat  ⏱ ~0:10

**🎬 On screen:** Quick pan across the two `.agent.md` files. Highlight that they're plain Markdown — no SDK, no framework.

**🗣 Say:**

> Each agent is a single Markdown file. No framework, no SDK. Claude Code reads the file and acts on it.

---

## 0:35 — Demo 1 begins: Onboarding agent  ⏱ ~0:15

**🎬 On screen:** Open a fresh Claude Code chat. Type the invocation: `use openproject-onboarding to file my onboarding tickets`. Press Enter.

**🗣 Say:**

> First demo — the **onboarding agent**. I'm a fresher named Shubhanshu. The agent already has my KT doc and the fresher-template in this directory. I just ask it to file my onboarding tickets.

⏸ **(pause ~3 seconds)** — let the agent's first response render: it reads `KT Documentation - Bhargabi.md` and `onboarding-ticket-draft.md`.

---

## 0:50 — KT-driven access list  ⏱ ~0:20

**🎬 On screen:** Agent prints the list of tools it extracted from the KT doc — VPN, GitLab, Kibana, Devtron, Grafana, GCP logging, OpenProject upstream buckets, etc.

**🗣 Say:**

> Watch what just happened. The agent read the team's Knowledge Transfer doc and pulled out every tool name a fresher would need — VPN, GitLab, Kibana, Devtron, Grafana, GCP buckets, the LMS Arch Sheet — all the things I wouldn't know to ask for because I haven't seen them yet.

⏸ **(pause ~2 seconds)**

---

## 1:10 — Per-tool bucket assignment  ⏱ ~0:25

**🎬 On screen:** First `AskUserQuestion` popup fires — e.g. *"Which bucket should the Devtron access ticket go to?"* with option 1 labeled "Devops (Recommended — KT marks Devtron as Devops team)". Click the recommended option. Next tool. Next tool.

**🗣 Say:**

> Different tools belong to different teams. Devtron and Grafana are owned by Devops. VPN, GitLab, the OpenProject upstream buckets are owned by Server Admin. The agent groups tools by owning team and asks me to confirm each one — the recommended bucket is option one, so I click through fast.

⏸ **(let the user confirm each tool — narrate one or two clicks; pauses are fine)**

---

## 1:35 — Type selection per bucket  ⏱ ~0:15

**🎬 On screen:** Agent fires the type pick-list per unique bucket. For Server Admin → Support recommended. For Devops → Task recommended.

**🗣 Say:**

> Now per bucket, the agent fetches the live ticket-type list from OpenProject's HAL API and asks which type. Support for Server Admin. Task for Devops. Both pre-selected as the recommended default.

---

## 1:50 — Parallel-tab fill  ⏱ ~0:25

**🎬 On screen:** Headed Chrome window opens. Two tabs open in parallel — one for `sa`, one for `mktpl-devops`. Both fill via slow keystrokes. The CKEditor body fills line by line.

**🗣 Say:**

> Real Chrome opens. Two tabs in parallel — one ticket per owning team. The agent types into the Subject and the description editor using slow keystrokes. That's because OpenProject's description field is CKEditor wrapped in Angular reactive forms — if you DOM-inject the text, Angular doesn't detect the change and Save silently wipes it. Slow keystrokes make Angular's change detection fire on every character.

⏸ **(let the slow-keystroke fill play out fully — this is the visual hero moment, maybe 20 seconds of screen activity; only say the line above once, then let the screen speak)**

---

## 2:15 — Review-first gate  ⏱ ~0:15

**🎬 On screen:** Both tabs are filled. Agent takes screenshots. Chat shows: *"Each ticket looks right? Reply 'save tab 1', 'save tab 2', 'save all'..."*

**🗣 Say:**

> Filled, but **not saved**. The agent stops before clicking Save and waits for me. That rule isn't optional — we got bit on May 11 when a stray click submitted a form mid-flow and created two duplicate tickets the on-call rejected. So now Save is never automatic.

⏸ **(pause ~2 seconds; type `discard` or `save all` depending on whether you want to actually create tickets)**

---

## 2:30 — Transition  ⏱ ~0:10

**🎬 On screen:** Fade or switch to a new Claude Code window. New chat.

**🗣 Say:**

> That covers the fresher path. But what about everyone else — the engineer filing a bug at 3 PM on Tuesday? Different problem.

---

## 2:40 — Demo 2 begins: Generic agent + scoring  ⏱ ~0:20

**🎬 On screen:** Fresh Claude Code chat. Type: `use openproject-generic-ticket to file a ticket`. Press Enter. Agent confirms login.

**🗣 Say:**

> Second agent — the generic ticket agent with **quality scoring**. The pain it solves is different. You file a half-baked bug ticket, the approver comments "what's the repro, what's the env, where are the logs?" two days later, you reply, they re-check — three days lost. The fix is to grade the ticket **before** it's submitted, and refuse to submit if it would just bounce back.

⏸ **(let the agent open Chrome and confirm login)**

---

## 3:00 — Bucket and type, in form order  ⏱ ~0:15

**🎬 On screen:** AskUserQuestion fires for bucket → user picks `sa`. Then for ticket type → user picks `Support`. Then for input mode → user picks `Type it myself — Manual`.

**🗣 Say:**

> First it asks bucket, then ticket type — same order as the OpenProject form. Then it asks how I want to draft — describe it in plain English and let it write the ticket, or type Subject and Body myself. I'll go manual to see the scoring catch a bad draft.

---

## 3:15 — The deliberately-bad first draft  ⏱ ~0:25

**🎬 On screen:** User pastes a Subject + a paragraph body — no `## H2` headings, just prose. Agent processes.

**🗣 Say:**

> I paste a real-looking incident report — production app can't connect to the database, observed issues, affected servers, error message. Looks fine, right?
>
> Watch the score.

⏸ **(let the agent print its scoring breakdown)**

**🎬 On screen:** Output shows:
```
Score: 0/100 — Tier: REJECT (<50)
Gates: 1 of 4 pass ✗
Missing: ## Problem statement, ## What I've already tried, ## Urgency
```

**🗣 Say:**

> Score zero. Tier REJECT. Three deterministic gates failed — no problem-statement heading, no "what I've tried", no urgency. The agent refuses to even open the form. That's the point — an approver would have bounced this back in two days; the scorer catches it in two seconds.

---

## 3:40 — Auto-restructure and re-score  ⏱ ~0:25

**🎬 On screen:** User picks "Switch to Describe mode — I'll restructure what you sent". Agent regenerates the body with proper sections, leaves honest `[TO FILL]` markers where evidence is missing.

**🗣 Say:**

> I tell it to restructure what I sent. It keeps every fact I provided, fits them into the Support template with six H2 sections, and — crucially — it doesn't fabricate. Where I didn't give it diagnostics or a Kibana link, it inserts a `[TO FILL]` marker so the gap is visible.
>
> New score: 66 out of 100. Tier: ASK FOR MORE INFO.

⏸ **(let the rubric breakdown render on screen for a beat — it shows each criterion's score and the missing-info hint)**

---

## 4:05 — Iterative gap-filling  ⏱ ~0:25

**🎬 On screen:** Three `AskUserQuestion` popups fire in sequence — what diagnostics did you run, how urgent, do you have logs. User answers each.

**🗣 Say:**

> Now the agent asks me — concretely — for the three biggest score-gaining gaps. What diagnostics have I already run? How wide is the impact? Do I have a Kibana link? These aren't generic questions; they're picked from the rubric items where I scored under fifty percent.

⏸ **(let the user click through; this should feel fast)**

---

## 4:30 — Re-score and AUTO-ROUTE  ⏱ ~0:15

**🎬 On screen:** Updated body. New score: **91/100**, Tier: AUTO-FILL + ROUTE.

**🗣 Say:**

> Fold in the answers. Re-score: ninety-one. Tier AUTO-FILL plus ROUTE. The deterministic gates pass and the LLM rubric is happy. Now — and only now — does the agent open the form.

---

## 4:45 — Dry-run fill + review gate  ⏱ ~0:25

**🎬 On screen:** New Chrome tab opens at `/projects/sa/work_packages/new?type=23`. Subject fills. Description fills via slow-keystroke. All six `## H2` headings render in CKEditor.

**🗣 Say:**

> Same slow-keystroke pattern as the onboarding agent — the description field is the same CKEditor-on-Angular trap. Subject in. Body in. Six H2 sections rendered live in the editor. Screenshot taken. **Save not clicked.** Same hard rule.

⏸ **(let the slow-keystroke play out — another visual hero moment, ~15 seconds of screen activity)**

---

## 5:10 — Close  ⏱ ~0:25

**🎬 On screen:** The filled, unsaved form. Then cut back to a clean slide or the agent files in VS Code.

**🗣 Say:**

> Two agents, two pain points, one pattern. The onboarding agent collapses two days of access setup into one chat for new hires. The generic agent kills the back-and-forth cycle for everyone else by grading a ticket before it gets submitted — refuse below fifty, ask for more between fifty and seventy, auto-fill above seventy, sanity-check the bucket above eighty-five.
>
> Both agents are plain Markdown files in a project directory. Anyone on the team can fork the rubric, add a bucket, change a tier threshold. No build step, no deployment. That's the hackathon-ready part.

---

## 5:35 — End card

**🎬 On screen:** Title card: *"OpenProject Ticket Automation — IndiaMART · Shubhanshu Sahu"*

---

# Pacing notes

- **Spoken total:** ~3:30 (closer to 4:00 with natural pauses)
- **Video total:** ~5:30–6:00 with on-screen agent activity in pauses
- **Hero moments to NOT talk over** (just let them play):
  1. Parallel-tab CKEditor fill in onboarding demo (~0:20)
  2. The score = 0 → REJECT reveal (~0:08)
  3. The score = 66 → 91 transition with the rubric breakdown (~0:10)
  4. The final slow-keystroke fill in generic demo (~0:20)
- **If you run long**, trim the 3:00 (bucket/type order) and 2:30 (transition) segments — both are connective tissue.
- **If you run short**, expand the 1:50 segment (parallel-tab fill) by narrating one specific tool — e.g. "watch the Devtron line appear in the Devops tab while the GitLab line appears in the SA tab".

# Recording tips

- Pre-stage both demos so the KT doc and the bad first-draft message are already in your clipboard or in a scratch file — typing while narrating is hard.
- For demo 2, the "bad first draft" Subject + Body that produced the score 0 last run:
  ```
  Subject: Production Application Unable to Connect to Database Server
  Body: Hi Server Admin Team,
  The production application is currently unable to establish a connection
  with the database server since approximately 10:15 AM IST.
  Observed Issues: ... (no `## H2` headings)
  ```
  This deliberately fails the gates, which is the demo. Use it verbatim.
- Speak slower than feels natural. Demo voiceovers always come out fast on playback.
