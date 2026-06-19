# cognitive-fable · 认知寓言

A Claude Code / Agent **skill** that explains any concept by telling an *indirect fable* — you understand the idea through the story, and only realize what it was teaching at the very end.

> 用一则寓言「间接」讲透一个概念：全程不出现概念名、不用术语，让故事本身承载意义，结尾才让你恍然「原来讲的是这个」——这种「读着读着就懂了」的方式，比硬啃定义记得更牢。

## Usage

Trigger it by asking for a fable about a concept, e.g.:

- `给我讲个认知寓言：陌生化`
- `用寓言讲讲 机会成本`
- `讲个寓言帮我理解 古德哈特定律`

It outputs three parts: **the fable** → **a concept analysis** (what it is + how each story element maps to the concept) → **two check questions** (one tests understanding, one tests transfer).

## What's inside

The skill bakes in a method to keep the fables sharp and un-clichéd:
- ≤1000-word fable, 2–3 characters, indirect reveal (no concept name / jargon until the end)
- **Anti-cliché blacklists** — imagery / place-names / structures / characters / openings that LLMs overuse (clocks, rivers, "echo city", traveler-asks-sage, the watchmaker…), all to be avoided
- Preferred cold angles: non-human POV, concrete modern jobs, micro-scale scenes

## Install

Drop the `cognitive-fable/` folder into your skills directory (e.g. `~/.claude/skills/`).

## Credits

Based on the fable-prompt idea from **Amanda Askell (Anthropic)**, with refinements (anti-template constraints + specified-concept input + the two check questions) popularized by **数字生命卡兹克**. This repo packages that methodology as a reusable skill.
