# Free Claude Skills, made from great talks

> Skills that make Claude think like Karpathy, Hickey, Munger and more. Free, credited, one `SKILL.md` each.

⭐ **If this is useful, star the repo** so more people can find it.

Free skills for Claude, each built from one talk or video. A skill here is not a summary. It keeps the speaker's values, do's and don'ts, red flags and way of thinking, and each story is turned into a rule you can reuse.

They were made with [ReelRead](https://reelread.tech/?utm_source=github&utm_medium=readme), a video-to-skill tool: paste a YouTube link, get a `SKILL.md` that makes Claude think the way the speaker does.

## The skills

| Skill | From the talk | Use it when |
|---|---|---|
| [build-effective-agentic-systems](skills/build-effective-agentic-systems/SKILL.md) | Barry Zhang (Anthropic), [How We Build Effective Agents](https://www.youtube.com/watch?v=D7_ipDqhtwk) | Deciding whether to build an agent and how to design it |
| [three-era-software-and-vibe-coding-architecture](skills/three-era-software-and-vibe-coding-architecture/SKILL.md) | Andrej Karpathy, [Software Is Changing (Again)](https://www.youtube.com/watch?v=LCEmiRjPEtQ) | Choosing between code, neural nets and prompts |
| [build-simple-software-without-interleaving](skills/build-simple-software-without-interleaving/SKILL.md) | Rich Hickey, [Simple Made Easy](https://www.youtube.com/watch?v=SxdOUGdseq4) | Judging software design by simplicity, not familiarity |
| [master-human-misjudgment-and-incentives](skills/master-human-misjudgment-and-incentives/SKILL.md) | Charlie Munger, [The Psychology of Human Misjudgment](https://www.youtube.com/watch?v=b6ZJnk2i2lM) | Diagnosing failures caused by incentives and bias |
| [manage-small-business-finances-and-budgeting](skills/manage-small-business-finances-and-budgeting/SKILL.md) | Cliff Ennico, [Starting a Small Business, Part 5](https://www.youtube.com/watch?v=1N47MaGpJAM) | Pricing, startup budgets and break-even |
| [choose-your-path-to-entrepreneurial-income](skills/choose-your-path-to-entrepreneurial-income/SKILL.md) | Cliff Ennico, [Four Paths to Entrepreneurial Success](https://www.youtube.com/watch?v=f52KnX_vc0M) | Choosing between starting, buying, franchising or joining a startup |
| [work-with-ai-like-a-coworker](skills/work-with-ai-like-a-coworker/SKILL.md) | AI Edge, [Claude's Creator: How the Top 0.1% Use AI](https://www.youtube.com/watch?v=ieCjJKl5TOU) | Getting better results from AI: briefs, risks, proof and memory |
| [run-a-proactive-chief-of-staff-agent](skills/run-a-proactive-chief-of-staff-agent/SKILL.md) | Karan Ahuja (Anthropic) with Peter Yang, [I Lead Claude Duet. Here Are My 10 Favorite Use Cases](https://www.youtube.com/watch?v=0mBU9pch-SI) | Setting up a morning digest or personal agent that pings less and drafts more |
| [build-agent-skills](skills/build-agent-skills/SKILL.md) | Barry Zhang and Mahesh Murag (Anthropic), [Don't Build Agents, Build Skills Instead](https://www.youtube.com/watch?v=CEvIs9y1uog) | Writing or reviewing a skill, or choosing between a new agent and a new skill |

More are added as they pass our quality check.

## Install a skill in 30 seconds

**Claude Code:** copy a skill folder into `~/.claude/skills/` (all projects) or `.claude/skills/` (one project):

```bash
git clone https://github.com/mukeshsarwa33-droid/free-claude-skills
cp -r free-claude-skills/skills/build-effective-agentic-systems ~/.claude/skills/
```

**Claude.ai:** zip a skill folder, then go to Settings > Capabilities > Skills and upload the zip.

Then ask Claude something the skill covers. It loads when the task matches the `description` in its front matter.

## Make your own from any video

Go to [ReelRead](https://reelread.tech/?utm_source=github&utm_medium=readme), paste a YouTube link and download the `SKILL.md`.

## Credit and takedown

Every idea belongs to the original speaker. Each skill links its source talk and is an interpretation, not a transcript or an endorsement. If you are a speaker or rights holder and want a skill changed or removed, open an issue and it will be taken down.

---
Made with [ReelRead](https://reelread.tech/?utm_source=github&utm_medium=readme): paste a YouTube link, get a Claude skill.
