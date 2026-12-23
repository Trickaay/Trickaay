  <img src="cross.svg" alt="Cross Dynamics" width="46">     Hi, I'm Richard — Cross Dynamics

**I'm building VisiLang: a language for expressing computation so you can inspect what it means — not just run it. Underneath it is Domain Representation Algebra, the maths of what's preserved when something changes representation.**

I'm a Computing student at The Open University. My work brings together language design, mathematical research and tools that make information easier to work with.

## VisiLang — the language
VisiLang explores how typed computations can be expressed through machine-readable, textual and visual forms, so a computation is easy to inspect: what its inputs mean, which operation is applied, and what the result represents. The first public release brings together:
- **An executable mathematical reference** — defined operations, assumptions and examples.
- **A compiler and runtime** — a typed intermediate representation that lowers to GLSL / SDL3-GPU, developed from earlier Python-hosted DSL work.
- **A small standalone typed language** on the same foundation.
 [Interactive edition](https://trickaay.github.io/visilang/index.html) · [Repository](https://github.com/Trickaay/visilang)
*Repository and the Cross Dynamics portal will be linked here with the first public release.*

## Domain Representation Algebra — the maths underneath
DRA studies **which relationships survive when the same object or calculation changes representation** — drawing, graph, matrix, tensor — and what an observer must measure to recover what was lost. It's early, open research: established results and open questions are kept clearly separate.
→ [Interactive edition](https://trickaay.github.io/index.html) · [Repository](https://github.com/Trickaay/Domain-Representation-Algebra)

## Relativity — VisiLang you can fly
Relativity is a live, interactive Solar System — a real-time gravity simulator whose physics is written in VisiLang and runs on your GPU. Explore it: follow Earth, orbit Saturn, then change the Sun’s mass to see how ten interacting bodies leave their original paths
Open the pipeline inspector to see the VisiLang source, typed IR and generated shader behind the view — with a built-in check comparing the GPU result against a double-precision CPU calculation.

https://github.com/user-attachments/assets/3e6f46fb-991b-4147-9729-5f4873a90b92

→ [Interactive edition](https://trickaay.github.io/relativity/index.html) . [Repository](https://github.com/Trickaay/relativity)

## Asp- Agent State Protocol

Model Context Protocol (MCP) is now the common way an agent reaches its tools. It is a fine transport — but it says nothing about sequence. Every tool is visible at once, in every situation. The agent holds the whole map and has to remember where it is on it.
ASP adds the missing layer. It is an ordinary MCP server, so any MCP-speaking agent already knows how to talk to it — but the only thing it serves is a frame: the current state, its goal, and the handful of tools and transitions that are legal right now.
→ [Interactive edition](https://trickaay.github.io/asp.html) · [Repository](https://github.com/Trickaay/agent-state-protocol)

## i-have-neurodivergence — information by choice
A browser picker and optional assistant skills for expressing communication preferences: the wording, amount of information, number of choices and pacing that suit you. No diagnosis or programming needed.
→ [Try the picker](https://trickaay.github.io/i-have-neurodivergence/) · [Repository](https://github.com/Trickaay/i-have-neurodivergence)

## How I work
I develop ideas through small examples, reference implementations and reproducible checks, and I keep implemented behaviour, experimental results and open research questions clearly identified.

## Collaborate
Contributions that make the work clearer or more useful are welcome:
- A small example someone else can reproduce.
- An explanation or visual that makes an idea easier to follow.
- A bug report with an input and the expected behaviour.
- A mathematical counterexample that exposes a missing assumption.

Where this is heading. I intend for the core mathematics and language to stay free to use and vendor-neutral across research and industry. My long-term goal is an independent, non-profit foundation for DRA and VisiLang — open governance, no exclusive vendor control. The foundation is **proposed, not yet formed**: I currently maintain the work myself. If that direction resonates with you — open governance, research stewardship, early contribution, or simply following the journey — please get in touch.
