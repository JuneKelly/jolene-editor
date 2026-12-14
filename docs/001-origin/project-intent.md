---
title: Jolene - Project Intent
author: June M. Kelly
date: 2026-12-12
status: draft
---

# Jolene - Project Intent


## Context

I use emacs. Or, I should say, I _have used_ emacs. A lot. On-and-off over the years. I like emacs very much, and I also find it frustrating to work with sometimes due to what I can only describe as 'jank' and a general feeling that the foundations are more shaky than I'd like them to be.

In idle moments over the years, I have wondered about building my own text editor. I had always dismissed that notion as too difficult to practically achieve. And besides, who would ever use such a thing? Nowadays, with agentic AI assistance, that kind of project seems more achievable. I've been through the valley and wilderness of agentic AI adoption at work. I've seen what it's good at and where its limits are. I have developed an appreciation for the kind of deep focus and understanding I used to experience in my previous projects, and an appreciation for what agentic AI can do to speed up some parts of the process.

Even if this project goes nowhere, in the exploration of it I will learn more about what emacs is, what I like and don't like about it, and the intricacies of building a text editor. When you learn, you can't really fail. Learning is its own kind of victory.


## Goals

In no particular order, my goals are to:

- Develop an understanding of what text editors are, and the problem domain they attempt to solve
- Understand what made emacs great, and what its shortcomings are
- Design a modern text editor which preserves the spirit of emacs
- Implement that design, to an MVP level of quality
- See where it goes from there
- Explore how I can use agentic AI to handle some of the grunt-work, without surrendering my own capacity to think and understand


## Hunches

**Emacs is worth preserving in spirit**: I suspect that the general outline of emacs is worth preserving, worth drawing lessons from and extrapolating. I believe this is especially true today, in a time when agentic AI is opening the way toward generally malleable user-defined software. When so much of what is being built today reminds one of emacs, it may be time to revisit emacs and see what can be taken forward.

**A better lisp**: I suspect that much of the trouble with emacs is down to the nature of elisp. It's just not a good language. I think `jolene` should use a better lisp at its core.

**Agentic AI can build, but it can't think**: In my experience, agentic AI can build software well. But even the best models seem to make fatal errors in reasoning and judgement when allowed to 'chew on their own tail' for long enough, such that they need to be guided by human practitioners who actually understand the problem space, the solution space, and the implementation. It is also tempting to abdicate such understanding to the agents, leaving us unable to weigh in when we need to. I suspect the correct division of responsibility for this project is to use agents to help with research, validation, exploration, and brute implementation, but to retain understanding and intent with the human operators.

**A modern tech stack**: Much of the jank of emacs seems to stem from the tech stack. A lack of pervasive asynchrony, an _old_ core that few people can work on. A program that still feels like wading through wet cement despite the incredible increase in speed of computers over the last decades. Fatal bugs on some platforms (like macOS) that remain unresolved for months or years at a time. Building on top of a modern tech stack could solve a lot of these problems (or at least lay the foundations to enable them to be solved as they arise)

**Agentic integration**: Emacs already resembles the kind of software that is now emerging in the agentic era, bundles of 'headless' functionality exposed as uniform APIs and via text, plus a malleable UI layer, with the user being able to modify the software at-will. This is similarity is something to explore. If the foundations are built right, a user can ask an agent to write lisp code to implement any feature or UI the user could ever want, with little friction.

**Writing tools are more important than ever**: As agentic AI has taken over more of 'writing the code', and I have spent more time feeding instructions to it, I find I spend more time working with prose text than before. I notice more unpleasant friction in my writing workflows, especially in the triangle of interaction between my brain, the document, and the agent.

**The best aspects of doom emacs could be integrated into the foundation**: Does anyone really want to use emacs without which-key and a sane keybinding scheme? Is the austerity of default emacs actually worth anything at this point? I think this project could afford to bake in more of the features everyone expects to have these days (like helix tried to do), so less needs to happen in the realm of third-party packages.


## Constraints

A non-exhaustive list of constraints and guidelines:

- Build for the human user first
- Agents assist in the project, they don't lead
- Understanding comes first, then action, then more understanding
- Build upon a modern stack, like Rust
- Use a decent lisp instead of elisp
- Support macos, linux ~~, and windows~~ (port to windows later, see [agent commentary](project-intent-agent-commentary.md))
- Support tui ~~and gui~~ interface ~~, and client-server mode~~ (see [agent commentary](project-intent-agent-commentary.md))
- A headless core, with a defined front-end protocol (like nvim). This core owns the state
- Build with agentic features in mind

(Note: Claude had a point on the scope being too wide and ambitious. Focus on the MVP first — see [agent commentary](project-intent-agent-commentary.md))
