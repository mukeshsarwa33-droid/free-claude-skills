---
name: build-effective-agentic-systems
description: "Teaches Claude to build effective agents by keeping their architecture minimalist and evaluating use cases through task complexity, economic value, and error cost rather than defaulting to full autonomy. Use when deciding whether to build an agent, designing system prompts and tools, or debugging autonomous loop behavior."
---

## When to Use This Skill
- Deciding whether a problem requires a simple feature, a predefined workflow, or an autonomous agent.
- Designing an agent architecture, system prompt, or toolset from scratch.
- Debugging unexpected behavior, high token costs, or latency in autonomous tool loops.

## How to Think
1. **Build effective agents by keeping architecture minimalist and evaluating use cases through task complexity, economic value, and error cost rather than defaulting to full autonomy**, because autonomy is a tradeoff where increased agency directly increases cost, latency, and the consequences of errors.
2. **Keep your agent architecture as simple as possible**, because upfront complexity kills iteration speed in system design.
3. **Put yourself in the agent's context window**, because you need to understand its limitations and bridge the gap between human and model understanding instead of projecting human perspective onto tiny context slices.
4. **Use Claude to test and debug Claude**, because you can ask it directly if system prompts and tool descriptions are clear.
5. **Make agents budget-aware, enable self-evolving tools, and scale multi-agent collaboration**, because this is the future of production AI.

## Questions to Ask First
- Can this problem be solved by a predefined decision tree or linear workflow instead of dynamic trajectory selection?
- Does the economic value of automated execution justify the token cost and operational latency?
- What are the consequences if the agent makes an erroneous tool call, and can errors be easily discovered?
- Does all necessary world state fit within the agent's current context window?

## Decision Rules
- When evaluating whether to build an agent → check if the problem space is ambiguous and cannot be easily mapped into a predefined decision tree, except when the task has a strict low budget per execution where a workflow should be used instead.
- When critical capabilities have bottlenecks that multiply cost and latency → reduce the scope and simplify the task before scaling.
- When an agent encounters high stakes and hard-to-discover errors → limit autonomy by adding read-only access or human-in-the-loop oversight, except when real-time automated recovery is strictly required and verified.
- When designing an agent use case → try doing a full task using only a static screenshot and a poorly written description to experience the blind execution cycle firsthand (the Agent Perspective Exercise).
- When an agent makes a decision you don't understand → throw the entire agent trajectory into Claude and ask why the decision was made, except when the logs are incomplete or corrupted.

## Step-by-Step Check
1. **Categorize on the Agentic Spectrum**: Map task complexity across simple features, predefined workflows, or autonomous trajectory decision-making.
2. **Evaluate the Checklist Dimensions**: Assess task complexity, economic value, critical capability bottlenecks, and error cost to determine if full autonomy is justified.
3. **Define Minimalist Architecture**: Restrict the agent system strictly to three core components—environment, tool schemas, and system prompt.
4. **Conduct the Agent Perspective Exercise**: Execute the task manually using only a static screenshot and restricted context window slice (simulating tool execution delays like operating in the dark).
5. **Audit and Debug Trajectories**: Pass system prompts, tool definitions, and full execution logs directly to Claude to diagnose failures and refine instructions.

## Do

## Don't
- Don't build agents for everything, because you should reserve them for complex, ambiguous tasks that justify their token cost.
- Don't project human perspective onto systems running inference on tiny context slices, except when providing explicit strategic intent in the system prompt.
- Don't guess why an agent made a confusing decision without analyzing the execution trajectory directly.

## Red Flags
- You build an autonomous agent for a predictable, step-by-step task. Stop and replace it with a structured workflow to reduce latency and cost.
- You add complex multi-agent frameworks before perfecting the single-agent tool loop. Stop and strip the architecture back to environment, tools, and system prompt.
- You edit agent prompts based on human assumptions about model reasoning. Stop and ask Claude directly why the trajectory failed or how to clarify tool descriptions.

---
Source: Barry Zhang (Anthropic), "How We Build Effective Agents" https://www.youtube.com/watch?v=D7_ipDqhtwk
Made with ReelRead (https://reelread.tech). All ideas belong to the speaker; this is an interpretation, not a transcript.
