[English](README.md) | [繁體中文](README.zh.md)

# quote-consultant

Pricing consultant for freelancers — decompose scope, research rates, recommend strategy.

## 說明

Quote Consultant acts as a freelance pricing advisor: decomposing project scope, researching current market rates, recommending a pricing strategy, and optionally generating a professional quotation document.

## 功能特色

- Decomposes project scope into billable work items
- Researches current market rates for the project type
- Recommends pricing strategy (hourly, fixed, value-based)
- Provides min/recommended/premium pricing range
- Chains with `quote-builder` to produce the final document
- Covers software, design, marketing, and professional services

## 使用方式

透過以下觸發語句呼叫 Claude Code 來使用此技能：

- "estimate a project quote"
- "how much should I charge"
- "報價"
- "估價"
- "怎麼報價"
- "定價策略"

## 相關技能

- [`quote-builder`](https://github.com/joneshong-skills/quote-builder)
- [`company-intel`](https://github.com/joneshong-skills/company-intel)
- [`competitive-intel`](https://github.com/joneshong-skills/competitive-intel)

## 安裝

將技能目錄複製到 Claude Code 技能資料夾：

```
cp -r quote-consultant ~/.claude/skills/
```

放置在 `~/.claude/skills/` 的技能會被 Claude Code 自動發現，無需額外註冊。
