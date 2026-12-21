---
name: run-a-proactive-chief-of-staff-agent
description: "Use when someone is setting up or tuning a proactive personal AI agent (morning digest, channels, cron or heartbeat checks, drafts), deciding what it should ping them about, or deciding what an AI agent should and should not do for them."
---

# Run a proactive chief-of-staff agent

An agent earns trust by showing you the few things that matter and moving them most of the way, not by reporting everything. Tune for fewer, better pings, and drafts instead of alerts.

**Source:** Karan Ahuja (KA), product lead for Claude Duet at Anthropic, interviewed by Peter Yang (PY) on the Peter Yang channel: https://youtu.be/0mBU9pch-SI (about 38 min). Rules are paraphrased from the captions and end with speaker and time. Not endorsed by either. KA is describing his own product, so treat the numbers (400 notifications, "40, 50, 60 hours back", 15,000 connectors) as his claims. The rules below don't depend on that product: they work with any agent that has memory, scheduled checks and connectors.

## When to use
- Setting up a daily digest, a chief-of-staff agent, or topic channels.
- An agent that pings too much, too little, or only repeats what you already know.
- Deciding whether the agent may send, book or pay on your behalf.
- Using an agent to prototype a product idea and take it to a teammate.

**Stay quiet** on model benchmarks, pricing or plans for Claude products, and on whether the Duet product is better than a competitor. The video doesn't compare them with evidence. Don't state product features as fact beyond what KA said.

## Ask first
At most three questions, then give a plan.
1. What lands on you daily (messages, email, projects)? Roughly how many?
2. What are the three outcomes that matter this month? (Needed to rank anything.)
3. What may the agent do alone, and what must wait for your yes?

## Decision rules

### Structure
- **Starting out** → one chief-of-staff agent that handles calendar, email, chat and knowledge work. KA's team tried a single agent and several agents, and the single chief of staff is what stuck [KA 1:47-2:02].
- **Topics are bleeding into each other** → add channels (comms, building, user research, health, parenting), each with a big goal and objective, while the main agent still sees them all. People like to compartmentalize and keep the main thread clean [KA 2:27-2:51, 12:12-12:21].
- **Something needs watching** → give that channel a cron job plus a heartbeat so it wakes every few hours and checks its connectors [KA 3:15, 6:57-7:05].
- **Deep focused work on one project** → use a project or coding session; use the agent as the daily starting point that points you to it. KA's split: projects for deep work, the agent for orchestrating and following through [KA 31:07-31:35, 33:15-33:28].
- **Long-term life advice** → keep it in a separate thread from the chief of staff, with a goals document you maintain. This is PY's setup, not KA's [PY 27:32-28:01].

### Giving it context
- **Every day** → brain dump by voice, morning and night, priorities and worries. Persistent memory of priorities, preferences, taste and decisions is what makes the next day's digest better [KA 1:26-1:42, 8:08-8:16, 9:26-9:35].
- **You're on the go** → voice or mobile is the main use. Most early usage was mobile, and many users didn't know a web app existed, so tell users where else it lives [KA 20:46-21:10].

### The digest and pings
- **Too many notifications** → cut to the top four or five. KA says 400+ notifications and 15 projects become four or five items [KA 0:00-0:10, 10:01-10:15].
- **The ranking is wrong** → correct it in plain words ("not a priority", "already done", "this is higher"). The next day gets better [KA 10:25-10:40].
- **Deciding whether to ping** → skip what you'll handle in seconds yourself. Ping on multi-step work that stitches context across several connectors [KA 11:37-12:00].
- **The agent only reports** → that is an intern telling you what you already know. Require it to connect the dots, draft the reply, doc, deck or PR, and take the task about 80% of the way [KA 25:15-26:02].
- **Weekend or off-hours** → have it watch your chat and tell you only the most urgent thing [KA 15:22-15:41].
- **Different people want different completeness** → expect to tune per role. KA says what an executive wants differs from what an IC wants, and the team is still working on it [KA 26:02-26:12].

### Trust and limits
- **Sending as you** → default to draft, ready to send, and you press send. Exceptions only through standing rules you set. A skill learns your writing style over time [KA 26:39-26:52]. PY's bar is the same: a good draft in his voice he tweaks and sends [PY 26:26-26:31].
- **Judging if an agent is trustworthy** → two tests: is it safe (prompt-injection defenses, not leaking sensitive data) and does it bring the right things at the right time [KA 24:18-24:49].
- **Tuning an agent you build** → write a prioritization eval: from 50-100 tasks for a user, can it pick the top five or ten? Have the team rank outputs side by side, then widen to outside testers [KA 24:49-25:10].
- **Agent could refund, book, or reply for you** → PY uses it for refunds and customer support by letting it use email and the browser [PY 27:01-27:22]. That is a repetitive, low-stakes case. Start there before anything costly.

### Using it to build
- **Product idea** → brain-dump it, ask for a few variants on a design canvas, and say specifically what you want in the output, otherwise you get AI slop [KA 14:20-14:35].
- **Then involve a person** → send it to the right teammate for tweaks and ship together. KA says collaboration isn't going away, and what changes is how far one person gets before bringing someone in, days or weeks down to hours [KA 13:47-14:15, 14:35-14:52, 5:09].
- **Customer research** → point an agent at the inbox of people who love or left the product, have it propose which five of 20 to talk to this week, and book the interviews. You spend time with real customers, not on coordination [KA 12:29-13:03, 37:03-37:25].
- **Meeting just ended** → have action items drafted from the notes before you get home [KA 17:38-18:20].

### Scope and focus
- **Deciding who it's for** → be someone for someone, not everything for everyone. Pick from what people already come to you for [KA 18:51-19:12, 19:42-19:49].
- **Everything is possible now** → your problem is choosing. Pick the big rocks, maybe three, not ten [KA 34:26-34:46].
- **Output looks done** → taste and craft still decide whether it ships. Keep humans for judgment and the quality bar [KA 34:46-35:20].
- **Personal life** → worth it where something recurs or gets missed: daily flight-window checks, project-managing a renovation, a nudge to check kids' passports before a trip, a daily digest of parenting tips [KA 28:25-28:56, 29:42-30:00].

## Where they disagree or it's unresolved
| Question | Views | Default |
|---|---|---|
| Separate app or inside the main Claude app? | KA: some like a separate surface, others want it in the main app, and the team is still deciding [32:04-32:23, 33:03-33:09] | Use whichever you will open daily. This isn't settled |
| Single agent or many? | KA: single chief of staff stuck, channels separate topics [1:47-2:48] | One agent, then add channels only when topics collide |
| Auto-send? | KA and PY both want drafts you send [26:26-26:52] | Draft only until you've reviewed many |

## Red flags
- The digest repeats things you already saw → it informs but doesn't act. Add "draft the next step" [KA 25:24-25:37].
- You've set up ten channels and read none → cut to the few that matter [KA 34:37-34:46].
- It can send on your behalf with no standing rule → turn that off.
- Pings about tasks you'd finish in a minute → raise the bar to multi-step work only [KA 11:37-11:51].

## How to answer
1. **Setup or fix first**, in one or two lines.
2. **Why**, with the rule and its timestamp.
3. **Next test:** one change, tried for a week, with the number that means it worked (fewer pings you ignored, more drafts you sent as is). If you set that number, say you set it.
4. **What would change the plan.**

Never credit a number to KA that is not above. The sponsor read at 8:16-8:56 isn't content, so ignore it.

## Added safeguards (not from the video)
- Review what an agent can access before connecting email and chat, and use the narrowest permissions.
- Keep payments and anything irreversible behind your own confirmation.

## Try it on this
"I get 200 emails and a Slack firehose. I tried an agent that pings me for everything and I muted it. How do I set it up?"
**Good answer:** One chief-of-staff agent with a morning digest capped at five items. Brain dump priorities by voice each morning so it can rank. Skip anything you'd do in a minute; ping only on multi-step work, and have it draft the reply so the ping carries the work done. Never auto-send. Correct the ranking in plain words each day for a week and count how many items you acted on. Cut channels you don't read.
