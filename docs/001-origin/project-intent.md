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
- Support macos, linux ~~, and windows~~ (port to windows later, see Claude's commentary below)
- Support tui ~~and gui~~ interface ~~, and client-server mode~~ (see Claude's commentary below)
- A headless core, with a defined front-end protocol (like nvim). This core owns the state
- Build with agentic features in mind

(Note: Claude had a point on the scope being too wide and ambitious. Focus on the MVP first)

--------

## Claude's Commentary

_A viability assessment, written 2026-12-13 when there was no code. The Strengths, Risks and Suggestions sections were written against the original constraints, when Windows, the GUI and client-server mode were still in scope. The "Revised assessment" at the end reflects the narrowed constraints above._

**Overall (original constraints)**: Very likely to succeed as a learning project, since the goals define success as understanding. As an editor in daily use, it's achievable but carries high risk, and scope is the main reason.

### Strengths

- **The goals limit the downside.** The understanding goals (what editors are, what made emacs great) pay off even if the MVP never ships.
- **The agentic angle is a real differentiator.** An editor where all state and behaviour can be inspected and changed through a lisp is a very good target for an agent. That's a stronger pitch now than "emacs but in Rust" would have been five years ago.
- **Agents suit much of the work.** Ropes, keymap tables, the terminal renderer, platform glue and test scaffolding are well-understood problems. The rule that the human owns the design while agents do the bulk implementation fits this kind of project.
- **Domain knowledge.** Years of emacs use plus clear complaints (jank, no async, elisp, a bare default setup) is the right starting point.

### Risks

1. **The constraints add up to a multi-year project.** Three operating systems, GUI and TUI, client-server mode, a new lisp, and agentic features would each be substantial alone. Cross-platform GUI text rendering in Rust (font shaping, input methods, bidirectional text, HiDPI) is notoriously hard. Zed wrote its own UI framework (GPUI) to get it right.
2. **Similar projects have stalled.** Remacs (emacs ported to Rust) was abandoned. Xi (a Rust editor with an async core) was abandoned, and its author's retrospectives argue the heavily async, multi-process design made it harder. Read them before committing to "pervasive asynchrony" and client-server mode.
3. **The closest existing project is Lem**, an emacs-like editor written in Common Lisp with GUI and TUI frontends. It has already tried most of these hunches. It's worth studying what it got right and why it hasn't taken off.
4. **"A decent lisp" is undecided, and it's the most important design choice.** Writing a new lisp is a project in itself. Embedding an existing one means taking on its semantics and its limits. Steel, a Scheme written in Rust that has been used for Helix plugins, is one candidate; check its current status.
5. **Emacs's value is mostly its ecosystem** (magit, org, eglot, and so on), not its core. The doom-style "batteries included" plan helps, but whatever gets built in is what users will have for a long time.
6. **The MVP isn't defined yet.** Without a definition, nothing tells you when to stop expanding scope.

### Suggestions

- **Make the first milestone much smaller**: TUI only, one OS, an embedded existing lisp, and editing prose and markdown files. That targets the writing friction named above, and it tests the main idea (a lisp-programmable core) cheaply.
- **Before choosing an architecture, write down the specific emacs features that matter**: buffers as the universal interface, self-documentation, live redefinition, advice and hooks, and so on. This is what keeps the project from drifting.
- **Treat the remaining platforms, the GUI and client-server mode as goals that shape the architecture**, not as MVP requirements.

### Headless core vs. client-server mode

_Added 2026-12-13, after discussing what "client-server mode" was meant to cover._

The goal behind "client-server mode" was the pattern from agent-friendly web applications: a headless backend with a well-defined API, and a UI layer that can change separately, or even be written by agents. For an editor this splits into two separate decisions:

1. **The architecture boundary (headless core).** The core holds buffers, commands, keymaps and the lisp runtime, and knows nothing about rendering. Frontends consume a defined view model or stream of redraw events and send input back. Neovim is the clearest example: UIs such as Neovide and Firenvim attach to `nvim --embed` over a documented msgpack-RPC API. Lem does something similar with its terminal, SDL2 and webview frontends. This costs little to design in early, and it's what makes "TUI first, GUI later" realistic.
2. **The process boundary (client-server mode in the usual sense).** The core runs as a long-lived process and clients connect over a socket, as with emacs's `server-start` and `emacsclient`. This is where Xi ran into trouble: an asynchronous RPC link between frontend and core made cursor and edit synchronisation hard. This can wait, as long as boundary 1 is clean.

**How emacs fits.** Emacs gets the important half right: everything is reachable through one uniform interface, lisp. Much of it runs headless (`emacs --batch`), and an agent can already drive a running emacs with `emacsclient --eval`. In the web analogy, the lisp API is the backend's API. The display engine (`xdisp.c`), however, is deeply tangled up with the core. That causes a large share of the jank, and it's the opposite of a clean separation.

**Two kinds of "UI".** The web analogy merges two layers that are separate in an editor:

- **The rendering frontend**: terminal cells or GPU pixels, input handling, fonts. This is fixed infrastructure that rarely changes and that users don't customise.
- **UI built in lisp out of buffers, windows and overlays**: magit, which-key, completion popups, dashboards. This is where emacs is malleable, and where "an agent writes any UI you want" really happens.

The emacs-style goal is mainly the second layer: a rich, well-documented lisp API for building UI on top of a stable frontend protocol. Agents writing whole frontends is the web model, and it matters less here.

**Implications**

- The "headless core with a defined frontend protocol" constraint captures the important part.
- An early, cheap way in for agents is a socket for evaluating lisp and inspecting the running editor's state. No separate process architecture is needed for that.
- Multi-client and remote setups stay a later goal that this architecture keeps possible.

### Revised assessment

_Added 2026-12-13, against the narrowed constraints: TUI only, macOS and Linux, a headless core with a defined frontend protocol._

**Overall**: Much more viable. Scope was the main risk, and the narrowed constraints remove most of it. A TUI editor on macOS and Linux with a headless core, used daily for your own prose writing, is a realistic target. As a rough estimate, that's months of part-time work with agent help rather than years.

**What changed**

- **The hardest part is gone.** Cross-platform GUI text rendering was the biggest time sink, and it's out of the MVP.
- **Windows later is cheap.** Rust terminal libraries such as crossterm already support Windows, so porting a TUI is mostly testing and fixing edge cases.
- **The headless core costs little and pays off.** It's a design rule for the MVP, not extra features, and it keeps the GUI, multi-client setups and agent frontends possible later.

**Risks that remain, most important first**

1. **Choosing the lisp is now the biggest decision.** It determines how fast lisp-built UI renders, how the concurrency model works, how much you build yourself and how good the error messages are. There are three realistic paths:
   - Embed Steel, a Scheme written in Rust. This keeps everything in Rust.
   - Embed Janet. It's small, mature and written in C.
   - Write your own. This suits the learning goal, but it's also the easiest way to spend a year never reaching an editor.

   Choosing Common Lisp would raise the question of why not build on Lem.
2. **The concurrency model is unresolved and conflicts with "pervasive asynchrony".** Lisp runtimes are usually single-threaded. You need to decide how background jobs (language servers, agents, file watching) hand results back to lisp code without the races or freezes emacs has. Neovim's answer is an event loop with callbacks on the main thread. This is a core design question, and settling it before writing the core is worth the time.
3. **Defining the protocol too early.** "Like nvim" could push you towards an RPC protocol on day one. Defining the boundary as an in-process Rust interface first, and serialising it later, avoids Xi's synchronisation problems while keeping the separation.
4. **The MVP still isn't written down.** "TUI, prose and markdown, programmable in lisp, a socket for evaluating lisp" is a good outline, but it needs explicit done criteria.
5. **Ecosystem and sustained effort.** These are unchanged, but they matter less now that the target is your own daily use rather than adoption by others.

**Verdict**: The project no longer depends on solving many hard problems at once. It depends on two design decisions, the lisp and the concurrency model, plus discipline about the MVP. Those are exactly what the "understanding first" approach is built for, so they're the right next focus, before writing any code.
