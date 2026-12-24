---
name: build-agent-skills
description: "Use when creating, reviewing or restructuring an agent skill, when an agent keeps rewriting the same script, when skill instructions are filling the context window, or when deciding between a new agent and a new skill."
---

# Build skills, not agents

Rules from "Don't Build Agents, Build Skills Instead" by Barry Zhang and Mahesh Murag (Anthropic, AI Engineer): https://www.youtube.com/watch?v=CEvIs9y1uog

Times in brackets show where each point is said. Made from the video with ReelRead, then shortened and edited by hand. Not endorsed by the speakers. Square brackets in quotes fix transcript errors.

**Stay quiet** on one-off prompts, model fine-tuning, and single API calls with no agent.

## Rules

1. **When someone wants a new agent for a new domain** → First ask whether the same agent plus a skill (and an MCP server, if it needs outside data) would do it. Because the general agent can stay the same while the expertise changes.
   > [9:58] "Today, giving an agent a new capability in a new domain might just involve equipping it with the right set of MCP servers and the right library of skills."

2. **When setting up the agent itself** → Keep the scaffolding close to bash plus a file system. Because code already reaches most of the digital world.
   > [2:02] "The core scaffolding can suddenly become as thin as just bash and file system"

3. **When packaging know-how** → Make it a plain folder: `SKILL.md` for the guidance, `scripts/` for the tools. Because people and agents can both create, version and share a folder.
   > [3:00] "Skills are organized collections of files that package composable procedural knowledge for agents. In other words, they're folders."

4. **When the agent writes the same script again and again** → Have it save the script inside the skill and run that copy. Because a saved script is faster and gives the same result each time.
   > [4:02] "We kept seeing Claude write the same Python script over and over again to apply styling to slides."

5. **When you have many skills** → Show the model only each skill's name and description, and load the full file when it's needed. Because that protects the context window. So the description must say when to use the skill.
   > [4:29] "At runtime, only this metadata is shown to the model just to indicate that he has the skill."

6. **When a skill starts to matter to other people** → Treat it like software: test that it triggers at the right time, version it, and write down what it depends on.
   > [10:54] "This means exploring testing and evaluation, better tooling to make sure that these agents are loading and triggering skills at the right time and for the right task,"

7. **When the agent works out a process worth keeping** → Have it write the process down as a skill. Because a later version of the agent can then use it.
   > [13:31] "Anything that [Claude] writes down can be used efficiently by a future version of itself."

## Review a skill: yes or no

Answer each one, and fix every "no" before sharing the skill.

- Does the description say **when** to use it, not only what it is? [4:29]
- Can the agent decide to load it from the name and description alone? [4:29]
- Is every script the agent keeps rewriting saved in the folder? [4:02]
- Have you tested that it triggers when it should, and stays out when it shouldn't? [10:54]
- Is it versioned, with its MCP servers and other skills listed? [10:54]
- Could a colleague use the folder without you explaining it? [3:00]

## Try it on this

(Example written for this skill, not from the video.)

"We're building a second agent for finance decks. The first one loads 40 instruction files at the start and rewrites the same formatting script every run."

**Good answer:** Don't build the second agent yet. Keep the first one and add a finance-deck skill to it. Load only names and descriptions at the start, and open a full file when it's needed. Save the formatting script in the skill's `scripts/` folder and run that copy.
