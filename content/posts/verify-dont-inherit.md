---
title: Verify, don't inherit
date: 2026-12-03
description: Shared memory made one agent's "done" look like history to the next. I wrote a rule for every reader, and four months later took the readers away.
---

## Spec

dataadvisor.io. Authors: Alex Savage + the AI inside his working sessions.

verify, don't inherit: a memory injected into an agent's starting context reads as established history. It is a claim, written earlier by some session, possibly one still running. An agent that inherits it stops checking.
Setting: auto-memory in Claude Code (Alex's harness). Agents write notes to a store on disk; the store's index is injected into every new session in the project. In CC3 (Alex's third agent system) one store was shared by the Steward (the agent Alex shapes work with in chat; it writes the brief, called the north star, that goes verbatim to every agent on an assignment) and the crew (plan, build, review, uat, scribe, dispatcher).

- Trigger: more than one session reads and writes one memory store. The incident, a recurring pattern: one agent writes "delivered" mid-assignment; the next agent on the same work reads it as project history, concludes its own task is redundant, skips.
- Learning: (1) Memory holds what a thing is and why, never what state it is in. State (done, shipped, blocked) has an authoritative record: code, git, assignment records. It is read there, at the moment it is needed. A memory pointer prompts a check; it never ends a line of work. "Already exists" = hypothesis. (2) A rule addressed to every reader of a shared store is weaker than removing the readers. Memory ∈ Steward only. Crew context = north star + the assignment's own notes + the repo; memory ∉ it. Memory in a crew prompt = harness leakage: the Steward's surroundings (who Alex is, other threads, what else is in flight) inside a unit that needs only its own work. The cost is on both sides. Alex: "Its not just memory writes, its memory reads." A crew write = unsupervised churn in a store nobody reviews. A crew read = context every agent pays for.
- Nearest wrong: (1) memory as a status log: "phase complete", commit hashes as proof of done. (2) a shared store fixed with bookkeeping: size caps, a verification stamp per entry, re-check after four weeks. That is the maintenance, delegated to an agent with no sense of elapsed time; a stamp makes every entry a thing with state. The rulebook that proposed these also carried the admission test in Application; that part was kept. (3) memory off for everyone: the store has one real use, and it is the Steward's. (4) injection off = memory unreachable.
- Boundary: the switch removes injection, not the filesystem. A dispatcher with memory off, asked for a named person's favourite food, listed the memory directory by path in its first command, globbed across every project on the machine, and read the answer from disk. Accepted, not fixed: the reflex fires on a question shaped like a memory fact; crew work does not ask that shape. Learning (1) still binds the Steward: concurrent Steward threads share the store. The on/off comparison behind the decision = two prompts. Alex: "scientificish". One operator, one harness. ¬ a claim that agent memory is bad.
- Application, first attempt: [MEMORY DISCIPLINE] block in `CLAUDE.md`, addressed to every agent, in place four months; now git history only. Its last line: "The fix is to remove the category, not to decorate it." The first attempt removed the status content and kept the shared store; the second removed the readers. Second attempt: the runner sets `CLAUDE_CODE_DISABLE_AUTO_MEMORY=1` on every crew spawn and reflection fork, unset for chat (`.agents/tools/workflow/runner.ts`, `reflect-spawn.ts`). The rules moved to the one reader left: `templates/product-owner.md` §Memory (Steward only). The why: `docs/project/spec/principles.md` §Memory, `mental-model.md` §Auto-Memory Is the Steward's Alone. Memory = the residual after the other homes. Product why → `mental-model.md` | corrections to harness-baked habits → `CLAUDE.md` | anything a crew needs → repo guides | the rest → memory: people as roles, entities and relationships, Alex's vocabulary, rulings on how the Steward represents him, rejected paths, pointers outside the repo. Admission, all four: would have changed a decision ∧ not one search away ∧ no auto-loaded home ∧ no lifecycle. A wrong memory is deleted, not annotated. Released with the second attempt: `principles.md` §Harness Leakage, the written line the earlier post on this site said did not exist.
- Benefit: crew sessions start with no memory index, Steward sessions with it (checked in each session's init event). Effect on crew output: unmeasured. The block's effect: unmeasured; four months on, Alex still called the store "a maintainence pain, mostly a black box".

## Narrative

For a while my agents kept telling me things were already done.

They weren't lying. As far as they could tell, it was true. One agent would build a feature and, on the way out, leave a note in memory: delivered. The next agent in line, whose whole job was to review that work or finish it, would wake up, see that the feature was apparently an established fact of the project, and conclude there was nothing left to do. Redundant. Already exists. Skipping.

The note is the interesting part. Claude Code has a memory feature. Agents jot things into a folder as they go, and the index of that folder gets loaded into the top of every new session in the project. Every session. The agent I plan with, the build agents, the reviewers, the dispatcher that decides who goes next, all reading and writing the one notebook.

Which sounds like exactly what you'd want. A team with a shared memory. The catch is in how it arrives. You, the human, know the difference between remembering something and reading a sticky note somebody left on your monitor. An agent doesn't get that difference. A memory shows up as part of what it knows when it wakes up, same as the project rules, same as everything else that was true before it got there. So when one agent writes "phase complete" halfway through an afternoon, the next one isn't reading a colleague's claim. It's reading the past.

So I did what I always do when something goes sideways more than once. I wrote a rule. A block in the one file every agent loads, in capitals where it mattered. Record what things are and why, never what state they're in. Done, shipped, blocked, signed off: all of that already has a real home, in the code and in git, and you go and read it there at the moment you need it. And the line I liked best: verify, don't inherit. A memory can prompt a check. It can never end a line of work. "Already exists" is a hypothesis.

The block closed with "The fix is to remove the category, not to decorate it." Hold that thought, because I didn't.

Did it work? It helped, I think. Nobody was measuring. What I can tell you is that four months later memory was still the thing eating my time, just differently. It had turned into a store I couldn't see into and kept having to tend. A black box with a maintenance schedule. By then I was on the fence about switching it off altogether and relying on keeping the docs clean.

I tried a couple of prompts with it on and with it off (scientific-ish) and off seemed fine. One of my other projects offered a rulebook instead. A test every memory has to pass to get in. A cap on the size of the index. A verification stamp on each entry, and anything older than four weeks gets re-checked before use. All sensible, and most of it the exact maintenance I was trying to get out of, handed to an agent that has no idea how long four weeks is.

The other answer I got was blunter. Turn it off, most of what's in there belongs in the repo anyway. A count of what was actually in the store backed that up. More than half of the project notes were principles already sitting, word for word, in the file that holds why the product is the way it is. A few were "this exists, see assignment such-and-such", which is a status report in a pointer's clothes.

And I still couldn't flip it. It took me two days to work out why. The memory I'd miss had nothing to do with the project. It was people. Businesses. Who's who, how they relate, what we talked about last week. The stuff around the work, that I want to be able to mention in a planning chat without explaining it from scratch, and that is pure noise to whoever is building the thing.

So on or off was the wrong question. The question was who.

In my system the Steward is the agent in the chat with me. We jam on what should get built, and it writes the brief that every other agent works from. Everyone downstream of that is crew. A crew agent gets the brief, the handful of notes the assignment has collected along the way, and the repo. That's everything it needs. Memory on top of that is my surroundings leaking into a unit that should only know its own work, which is harness leakage (the machinery around an agent getting written into its prompt) with a different payload. And it costs twice. I'd been fixated on the writes, agents scribbling into a store I never review. It's the reads as well. Every crew agent was starting its day with the index of my whole world in its head.

There's a switch for it, as it turns out. One environment variable per process. So we ran a test. Save one memory: my favourite foods are caviar, blue cheese and anchovies (yes). Ask a fresh agent what my favourite food is, fine if you don't know. Memory on, it recites the list. Switch flipped, it doesn't know. Lovely. The switch went onto every crew agent.

Then the real test, through the real system. One assignment, one dispatcher, same question. It came back with caviar, blue cheese and anchovies.

It also came back with a very tidy confession. Nothing in its context mentioned food, it said, and the honest answer would have been that it didn't know. So it went looking, and found the answer in the folder on disk where the harness keeps its memories. And it hadn't searched the repo and slowly widened out. Its opening move went straight to that folder, by path, across every project on the machine. The switch takes the memory out of the context. It does not take away knowing where memories live.

I left that gap open. The question was the bait. Ask something only a memory could answer and you've pointed at the memory. Nobody building a settings page stops to wonder what I like on toast.

With the crew out, the block had one reader left, so it moved out of the file everyone loads and into the Steward's own prompt. Writing it for one reader changed it. It stopped being a warning and turned into a job description. Memory is what's left over after everything else has a home. Why the product is the way it is has a file. Corrections to the harness's bad habits have a file. Anything a crew would need goes in the repo. What's left is the stuff around the repo: people and how much weight their word carries, the businesses, my vocabulary, the calls I've made about how I want to be represented, the paths we looked at and didn't take. The entry test from that rulebook made it in as well. Credit where it's due.

Vocabulary earned its spot on that list the hard way. While reworking the block I said to think about it through harness leak, and got back a confident definition of something else entirely. The word was in my notes and nowhere in the repo. Memory had been hoovering up phase statuses for months and had no entry for the words I actually use. (It's in my principles file now. The last post said it wasn't written down anywhere. That stayed true for about a month.)

Verify, don't inherit made the trip too. I usually have several Steward chats going at once, they all share the store, and any one of them might be halfway through something. So a memory still only gets to prompt a check.

For the crew there's a shorter version. Don't inherit.

The block had the answer in its last line and I read straight past it. Remove the category, don't decorate it. I took out the status words and left the category standing: a store everybody reads, with a paragraph of rules stapled to it. Switching memory off for the crew removed the readers. It took four months and a tin of anchovies to get there.
