---
title: "A Skill Is a Contract, Not a Script"
description: "An agent skill is not a script of steps. It is a contract on what the agent may claim. The test of a trustworthy skill: what does it forbid?"
pubDate: "Dec 14 2026"
heroImage: "../../assets/blog/a-skill-is-a-contract/hero.webp"
tags: ["ai", "programming", "architecture", "productivity"]
slug: "a-skill-is-a-contract"
---

_James Coombs is a design engineer who writes and maintains the agent skills a frontend org runs on its plans, its pull requests, and its merges: the reusable instruction sets a coding agent loads to do a task. The ones that survive contact with real work all share a property that has nothing to do with the steps they automate._

The self-review skill has a line most people would cut for being obvious: for each of six bug patterns, report what you checked and what you found, even when the answer is "nothing." Not "flag the bugs." State, per pattern, what you looked at and how it came back, clean cases included.

That reads like busywork until you notice what it forbids. It forbids silence. A pattern the agent skipped and a pattern that came back clean produce identical output, unless the skill makes the agent say which one it was. The skill isn't automating the review. It's making the agent answer for the part it would otherwise leave implicit, the gap between "I looked and it was fine" and "I didn't look."

That is the pattern, and once I had written a few skills I stopped finding it only in the review ones.

## Steps versus gates

Plenty of useful skills are scripts: a good sequence of steps for a task, packaged so nobody retypes it. Do this, then this, here's the output format. A skill that injects a house chart style or scaffolds a new file is pure capability, and that is exactly what it should be. A script tells the agent how to proceed. It isn't built to tell the agent when it may not.

The skills I lean on for anything that has to be _right_ do the second thing. Each one has a gate: a condition that has to hold before the agent may proceed or call the work done. There's an old idea from software design for this, design by contract, where a function states a precondition (what must be true before you call it) and a postcondition (what it guarantees on return). Point that at an agent and the interesting half is the postcondition: what the agent has to be able to show before it's allowed to say the thing is done.

The analogy breaks in exactly one place, and it's the place that matters. A programming runtime enforces a contract; it aborts when the assertion fails. A skill enforces nothing. It's natural-language instruction to a model that may or may not comply, so the gate can't guarantee the postcondition actually holds. What it does instead is weaker and still worth a great deal: it converts an implicit "looks good to me" into an explicit claim the agent has to make out loud, in a form a second party can check.

That's the whole reframe. The steps are the cheap, copyable part. What makes a skill worth trusting is the postcondition it forces into the open.

## The test: what does it forbid?

So there's a fast way to size up a skill. Ask what it prevents. If the answer is "nothing, it just gets you there faster," it's a script, and it will fail the first time faster is the wrong direction. The skills that have earned a permanent place in my workflow all have a line you can point to where the agent is made to stop, or show its work, or hand the decision back to a person.

The sharpest version is the gate that binds the agent at the moment it's defending its own work. Reviewed-plan runs its final assessment in the same session that wrote the plan, so the agent is [judging its own output](/blog/context-is-a-contaminant/), which nothing does well. The skill's answer is a rule aimed inward: the agent may wave off a reviewer's finding only by pointing at a file anyone can open, never by arguing it was misread. A skill that only constrains the other party is a preference. A skill that constrains the agent under the pressure to cut a corner is a contract.

It isn't only the review skills. The skill I'm using to write this has a calibrate step that folds my editing corrections back into its own rules, and one of its gates is a refusal: one correction is a data point, not a rule, so do not change the ruleset from a single instance. No code, no reviewer, same move. The gate isn't "verify the output." It's "you are not entitled to conclude a pattern exists yet," aimed straight at the skill's own eagerness to learn.

## Accountable, not correct

Be clear about what this buys, because it's less than it sounds. A gate that demands an artifact can be handed a bad artifact. The contract doesn't make the agent correct. It makes the agent accountable, which is smaller and still the point: the weak spot is now a claim sitting on the surface, where an independent check, another agent or a person, has a shot at it, instead of dissolved into a confident summary. You can't catch what was never said.

## What didn't work

The mistake I made most was writing gates as advice. "Prefer evidence to assertions" is advice; the agent nods and keeps going. A gate has to change what the agent is allowed to _output_, and a rule the model can satisfy with a well-worded sentence isn't a gate, it's a suggestion with good posture. The test I use now is blunt: if a rule doesn't change what the agent is permitted to emit, it isn't part of the contract. It's a comment.

The other mistake was making the contract too strict, which fails the same way no contract does. A gate that costs more than the task can pay gets routed around, and the [adoption side of that](/blog/the-verification-gap/) is its own argument. The short version is that the bar has to be one people will actually clear on the small change, or it won't be standing for the large one.

## Where this leaves you

Next time you write a skill, or size up one someone hands you, skip the step list. Find the line where the agent is told it may not proceed, and check that the condition on that line is something a second party could verify. If there's no such line, and the skill's job was to make something trustworthy, you don't have a contract. You have a script with good intentions, and it will help you do the wrong thing faster.
