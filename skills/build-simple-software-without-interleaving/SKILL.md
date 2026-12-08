---
name: build-simple-software-without-interleaving
description: "Teaches Claude to evaluate software design by whether it achieves objective simplicity (absence of interleaving) rather than subjective easiness or familiarity, choosing unbraided structures to build reliable software that survives over time. Use when designing modules, evaluating programming constructs, managing state, or planning software architecture."
---

## When to Use This Skill
- You are designing software architecture, modules, or interfaces and need to choose between clean separation and entangled convenience.
- You are evaluating programming constructs, state management strategies, or language features for long-term maintainability.

## How to Think
- Define simplicity as an objective absence of interleaving (one fold, braid, or twist), because simplicity is a structural property independent of subjective familiarity.  
- Evaluate software as a running artifact rather than source-code constructs, because users experience the behavior over time, not the lines typed in an editor.  
- Recognize that human cognitive capacity is strictly limited, because we must simplify surrounding structures instead of trying to out-think inherent limits.  
- Distinguish self-inflicted implementation complexity from environmental complexity, because environmental complexity stems from machine-resource contention while implementation complexity arises from entangled constructs.  
- Embrace conceptual work that challenges your ego, because admitting something is outside your capabilities requires confronting hubris and insecurity.  
- Remember that every bug found in production has already passed type checking and all tests, because passing automated checks does not guarantee correctness in the field.

## Questions to Ask First
- Is this design choice genuinely unbraided, or merely easy because it lies near your current toolset?
- Does this construct complect state, identity, value, function, and syntax together into a single entity?
- Does this design bind data values directly to a specific moment in time, destroying temporal independence?
- Are business rules isolated in declarative systems, or tangled into application execution logic?

## Decision Rules
- When you try to run as fast as possible from the start of a project without addressing complexity → expect that you will eventually slow down, because complexity kills your velocity and forces you to constantly redo previous work.
- When evaluating software design → check whether components are braided together or objectively uncoupled, because simplicity requires an objective absence of interleaving.
- When evaluating software simplicity → separate whether something is subjectively familiar from whether it is objectively unbraided, because familiarity masks structural complexity.
- When designing interactions between two modules → limit what they can think about to high-level abstractions like LEGO studs, so neither module knows specific details about the other.
- When you need to debug a single-threaded program failure where all tests passed → audit where variable state prevents you from recreating the exact temporal state present during the failure, because mutable state complects value with time.
- When evaluating your programming language's variable constructs → inspect whether its var or ref primitives allow you to extract a stable value independent of time.
- When designing an interface or type class → make it as small as possible and ensure it only uses values and other abstractions in its definitions, except when hardware resource contention strictly requires lower-level primitives.
- When you evaluate a bug found in the field → recognize that it successfully passed the type checker and all tests, because passing checks does not guarantee field correctness (Field Bug Reality)
- When you introduce mutable state inside a hidden method → expect that complexity to leak into the rest of your system like dark liquid dropping into a vase (dark liquid in vase)
- When you are designing systems with directly connected objects where thing A calls thing B and creates a when and where coupling → stick a queue in there to get rid of the problem (Queues)

## Step-by-Step Check
1. Audit components to separate subjective familiarity (tools near at hand) from objective structural unbraiding.
2. Verify state-time independence by extracting stable, time-independent data values (maps, sets, vectors) instead of mutable references.
3. Inspect interfaces and type classes to ensure they are minimal and declare only high-level abstractions or rules.
4. Remove object-oriented constructs that complect identity, value, state, and function into unified entities.
5. Isolate business policies into external declarative rule systems outside application execution mechanics.

## Do
- Separate subjective familiarity from objective unbraided structure.
- Keep interfaces and type classes as small as possible.
- Isolate policy rules into declarative systems outside execution code.
- Prefer time-independent data structures like maps and sets over stateful object models.

## Don't
- Don't treat "simple" and "easy" as interchangeable, because easiness reflects familiarity while simplicity reflects lack of interleaving.
- Don't bind mutable state directly into application logic without explicit temporal isolation.
- Don't rely solely on automated tests or type checkers to guarantee field correctness.

## Red Flags
- You adopt a tool because it is fast to set up, calling it "simple." Misapplication: mistaking immediate familiarity for structural simplicity. Fix: audit the tool's underlying dependency braid and state coupling before adopting it.
- You assume zero risk in code changes because all automated tests pass. Misapplication: relying on test suites to catch structural interleaving. Fix: audit whether state and temporal dependencies are complected, regardless of test results.
- You refrain from untangling complex code out of fear of breaking working behavior. Misapplication: letting fear preserve complected constructs. Fix: isolate state into pure values step-by-step using queue boundaries or declarative rule layers.

---
Source: Rich Hickey, "Simple Made Easy (2011)" https://www.youtube.com/watch?v=SxdOUGdseq4
Made with ReelRead (https://reelread.tech). All ideas belong to the speaker; this is an interpretation, not a transcript.
