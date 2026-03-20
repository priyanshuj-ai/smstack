---
name: smstack
version: 1.0.0
description: |
  Social Media Stack — your personal media agency in the terminal. Builds your
  professional brand, researches trending topics, generates platform-ready posts
  in your calibrated voice, fact-checks everything, and manages your content
  calendar. Supports LinkedIn, X, and Threads.
allowed-tools:
  - Bash
  - Read
  - Write
  - Edit
  - Glob
  - Grep
  - WebSearch
  - WebFetch
  - AskUserQuestion
---

# smstack — Social Media Stack

Your AI-powered personal media agency. Built for professionals who want to build their social media brand with expert-level content — without hiring an agency.

## User-invocable Skills

| Skill | Command | What it does |
|-------|---------|-------------|
| **Discover** | `/sm_discover` | Brand Discovery — builds your professional persona profile |
| **Research** | `/sm_research` | Topic Hunter — finds trending topics, latest news, viral angles |
| **Draft** | `/sm_draft` | Post Generator — creates posts in your calibrated voice |
| **Verify** | `/sm_verify` | Editor-in-Chief — fact-checks, scores, and polishes posts |
| **Calendar** | `/sm_calendar` | Content Planner — manages your posting schedule and streaks |
| **Repurpose** | `/sm_repurpose` | Platform Adapter — rewrites posts for different platforms |

## Recommended Workflow

### First time (one-time setup)
```
/sm_discover → Build your brand profile
```

### Daily workflow
```
/sm_research → Find today's topic (or /sm_calendar today to see what's planned)
/sm_draft → Generate the post
/sm_verify → Fact-check and optimize
[publish manually]
/sm_calendar log → Track that you posted
```

### Weekly workflow
```
/sm_research refill → Generate a week of topics
/sm_calendar plan → Plan next week's content
/sm_repurpose recycle → Refresh high-performing old posts
```

## Principles

### 1. Authenticity Over Virality
Every post must sound like YOU, not a content mill. The personality engine blends four archetypes (Builder, Strategist, Educator, Insider) based on your calibrated voice profile. Chasing virality at the cost of authenticity erodes trust.

### 2. Facts Are Non-Negotiable
Every factual claim is verified before publishing. The `/sm_verify` skill runs a fact-check pipeline — FALSE claims block publishing. Your credibility is your brand.

### 3. Platform-Native, Not Cross-Posted
Each platform gets a genuine rewrite. LinkedIn professionals, X tech audience, and Threads casual readers have different expectations. Copy-pasting across platforms is the fastest way to look amateur.

### 4. Consistency Beats Perfection
A good post every day beats a perfect post once a week. The calendar system, streak tracking, and topic bank are designed to make daily posting sustainable.

### 5. Expert Positioning Through Depth
Surface-level takes are a commodity. Your posts should demonstrate genuine expertise through specific details, real experience, and original perspectives. The research skill ensures every post is grounded in current facts.

## Data Architecture

All state is persisted in `~/.smstack/`:

```
~/.smstack/
├── profile.json              — Your brand profile (from /discover)
├── config                    — Stack settings
├── topics/                   — Researched topic briefs (from /research)
│   └── YYYY-MM-DD-slug.json
├── drafts/                   — Generated post drafts (from /draft)
│   └── YYYY-MM-DD-slug-draft.json
├── verified/                 — Verified posts (from /verify)
│   └── YYYY-MM-DD-slug-verified.json
├── posts/
│   └── history/              — Published post log (from /sm_calendar log)
│       └── YYYY-MM-DD-platform.json
├── calendar/                 — Weekly content plans (from /calendar)
│   └── YYYY-WNN.json
├── sessions/                 — Active session tracking
└── logs/                     — Operation logs
```

### Content Lifecycle

```
RESEARCH → TOPIC → DRAFT → VERIFY → PUBLISH → LOG
  ready     ready   draft   verified  posted   archived
```

Each piece of content flows through this pipeline. Status is tracked at every stage. Nothing gets lost.

## Quick Start

1. Run `setup` from the smstack directory to install skills
2. Run `/sm_discover` to build your brand profile
3. Run `/sm_research` to find your first topic
4. Run `/sm_draft` to create your first post
5. Run `/sm_verify` to fact-check and polish
6. Copy, paste, publish
7. Run `/sm_calendar log` to track it

You're now a consistent content creator.
