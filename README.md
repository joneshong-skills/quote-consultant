[English](README.md) | [繁體中文](README.zh.md)

# quote-consultant

Pricing consultant for freelancers — decompose scope, research rates, recommend strategy.

## Description

Quote Consultant acts as a freelance pricing advisor: decomposing project scope, researching current market rates, recommending a pricing strategy, and optionally generating a professional quotation document.

## Features

- Decomposes project scope into billable work items
- Researches current market rates for the project type
- Recommends pricing strategy (hourly, fixed, value-based)
- Provides min/recommended/premium pricing range
- Chains with `quote-builder` to produce the final document
- Covers software, design, marketing, and professional services

## Usage

Invoke by asking Claude Code with trigger phrases such as:

- "estimate a project quote"
- "how much should I charge"
- "報價"
- "估價"
- "怎麼報價"
- "定價策略"

## Related Skills

- [`quote-builder`](https://github.com/joneshong-skills/quote-builder)
- [`company-intel`](https://github.com/joneshong-skills/company-intel)
- [`competitive-intel`](https://github.com/joneshong-skills/competitive-intel)

## Install

Copy the skill directory into your Claude Code skills folder:

```
cp -r quote-consultant ~/.claude/skills/
```

Skills placed in `~/.claude/skills/` are auto-discovered by Claude Code. No additional registration is needed.
