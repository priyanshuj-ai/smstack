# smstack

**Your AI-powered personal media agency. In the terminal.**

smstack is a [Claude Code](https://docs.anthropic.com/en/docs/claude-code) skill system that turns your terminal into a full content creation pipeline. It builds your brand profile, researches trending topics, writes posts in *your* voice, fact-checks everything, manages your content calendar, and adapts posts across platforms.

No agencies. No templates. No AI slop. Just expert-level content that sounds like you.

```
/sm_discover  →  Build your brand profile (one-time, 10 min)
/sm_research  →  Find today's topic
/sm_draft     →  Write the post in your voice
/sm_verify    →  Fact-check & optimize
/sm_calendar  →  Plan your content week
/sm_repurpose →  Adapt across LinkedIn, X, Threads
```

---

## How It Works

### 1. Brand Discovery (`/sm_discover`)

A guided conversation that maps your expertise, calibrates your voice, and defines your content pillars. The result is a persistent brand profile that powers everything else.

**What it captures:**
- Your role, expertise, and credibility anchors
- Target audience and 6-month goals
- A dynamic voice blend across 4 archetypes:

```
The Builder     →  Ships things, shares the journey, practical
The Strategist  →  Big picture, industry analysis, frameworks
The Educator    →  Explains complex things simply, teaches
The Insider     →  Raw takes, behind-the-scenes, contrarian
```

- Tone calibration (formality, boldness, data vs. story, authority, polish)
- 4-5 content pillars tailored to your niche
- Competitive landscape analysis

### 2. Topic Research (`/sm_research`)

Searches the web for trending topics, latest developments, and high-engagement angles in your niche. Produces structured topic briefs with pre-researched facts, hook options, and audience framing.

```
/sm_research          →  Auto-research across your pillars
/sm_research trending →  What's hot right now
/sm_research refill   →  Generate a full week of topics
/sm_research bank     →  View your topic bank
```

Each topic brief includes:
- Key facts with source attribution
- 3 hook options (varied patterns, never repetitive)
- Audience relevance framing
- Recommended format and platform

### 3. Post Generation (`/sm_draft`)

Takes a topic and produces platform-ready posts for LinkedIn, X, and Threads. The personality engine activates your calibrated voice blend, shifting the archetype weights based on topic type.

```
/sm_draft              →  Pick from your topic bank
/sm_draft [topic]      →  Draft about a specific topic
/sm_draft quick [topic] →  Auto-pick format, skip selection
/sm_draft batch        →  Draft all ready topics
```

**What makes it different from ChatGPT / generic AI writers:**
- Writes in *your* calibrated voice, not generic LinkedIn-speak
- Dynamic archetype blending shifts tone by topic type
- Banned phrase list prevents AI-sounding content
- Each platform gets a genuine rewrite, not copy-paste
- Hooks are varied across 8 patterns to prevent repetition
- 10 format templates (Hot Take, Case Study, Framework, etc.)

### 4. Verification (`/sm_verify`)

Every factual claim is verified before you publish. The verification pipeline catches false stats, outdated data, and AI-writing tells.

```
VERIFICATION PIPELINE
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
1. Fact-Check    →  Every claim verified via web search
2. Engagement    →  Scored on hook, value, shareability,
   Score            authenticity, clarity (out of 50)
3. Platform      →  Character limits, formatting rules,
   Compliance       hashtag counts, fold optimization
4. Voice Match   →  Archetype alignment, tone dimensions
5. AI Detection  →  Flags and fixes AI-writing patterns
6. Optimization  →  Specific improvement suggestions
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

**False claims block publishing.** Your credibility is your brand.

### 5. Content Calendar (`/sm_calendar`)

Plans your posting week with pillar rotation, platform distribution, and format variety. Tracks your posting streak.

```
/sm_calendar        →  This week's plan and status
/sm_calendar plan   →  Generate next week's plan
/sm_calendar today  →  What should I post today?
/sm_calendar log    →  Track a published post
/sm_calendar streak →  View your posting streak
```

### 6. Cross-Platform Repurposing (`/sm_repurpose`)

Adapts posts across LinkedIn, X, and Threads. Not copy-paste — genuine rewrites that respect each platform's culture, format, and audience.

```
/sm_repurpose          →  Adapt a verified post
/sm_repurpose recycle  →  Refresh high-performing old posts
```

---

## Installation

### Prerequisites

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) installed and configured

### Setup

```bash
# 1. Clone the repo
git clone https://github.com/YOUR_USERNAME/smstack.git

# 2. Run the setup script
cd smstack && ./setup

# 3. Start Claude Code and build your profile
claude
> /sm_discover
```

That's it. The setup script:
- Creates `~/.smstack/` for persistent state (topics, drafts, calendar, etc.)
- Symlinks skills into `~/.claude/skills/` so Claude Code recognizes them
- Makes utility scripts executable

---

## Architecture

### Skill System

Each skill is a self-contained directory with a `SKILL.md` that Claude Code reads as instructions. Skills share references (viral patterns, post formats, platform specs) and a common data layer.

```
smstack/
├── SKILL.md                  ← Main skill (hub)
├── CLAUDE.md                 ← Architecture docs
├── setup                     ← Installation script
├── bin/
│   └── smstack-config        ← Config utility
├── references/
│   ├── viral-patterns.md     ← 8 hook formulas + viral structures
│   ├── post-formats.md       ← 10 post format templates
│   └── platform-specs.md     ← LinkedIn/X/Threads constraints
├── sm_discover/SKILL.md      ← Brand discovery
├── sm_research/SKILL.md      ← Topic research
├── sm_draft/SKILL.md         ← Post generation
├── sm_verify/SKILL.md        ← Fact-checking & optimization
├── sm_calendar/SKILL.md      ← Content calendar
└── sm_repurpose/SKILL.md     ← Cross-platform adaptation
```

### Data Layer

All persistent state lives in `~/.smstack/`:

```
~/.smstack/
├── profile.json          ← Your brand profile
├── config                ← Stack settings
├── topics/               ← Researched topic briefs
├── drafts/               ← Generated post drafts
├── verified/             ← Fact-checked posts ready to publish
├── posts/history/        ← Published post log
├── calendar/             ← Weekly content plans
├── sessions/             ← Session tracking
└── logs/                 ← Operation logs
```

### Content Lifecycle

```
RESEARCH → TOPIC → DRAFT → VERIFY → PUBLISH → LOG
  ready     ready   draft   verified  posted   archived
```

Every piece of content flows through this pipeline. Status is tracked at every stage.

### Voice Engine

The personality engine blends four archetypes with weighted percentages that shift based on topic type:

| Topic Type | Builder | Strategist | Educator | Insider |
|-----------|---------|------------|----------|---------|
| Technical deep dive | 20% | 10% | **40%** | 30% |
| Industry trends | 10% | **45%** | 20% | 25% |
| Product shipping | **45%** | 10% | 20% | 25% |
| Business strategy | 20% | **40%** | 30% | 10% |

Combined with 5 tone dimensions (formality, boldness, data-vs-story, authority, polish), this produces content that sounds distinctly like *you* — not generic AI output.

---

## Principles

### 1. Authenticity Over Virality
Every post sounds like YOU, not a content mill. The voice engine ensures your personality comes through. Chasing virality at the cost of authenticity erodes trust.

### 2. Facts Are Non-Negotiable
Every claim is verified. `/sm_verify` runs a fact-check pipeline — FALSE claims block publishing. Your credibility is your brand.

### 3. Platform-Native, Not Cross-Posted
Each platform gets a genuine rewrite. LinkedIn professionals, X tech audiences, and Threads casual readers have different expectations. Copy-pasting is the fastest way to look amateur.

### 4. Consistency Beats Perfection
A good post every day beats a perfect post once a week. The calendar, streak tracking, and topic bank make daily posting sustainable.

### 5. Expert Positioning Through Depth
Surface-level takes are a commodity. Your posts should demonstrate genuine expertise through specific details, real experience, and original perspectives.

---

## Daily Workflow

```bash
# Morning: find a topic and draft
/sm_research          # or /sm_calendar today
/sm_draft
/sm_verify

# Publish manually on the platform, then:
/sm_calendar log linkedin

# Later: adapt for other platforms
/sm_repurpose
```

## Weekly Workflow

```bash
# Sunday/Monday: plan the week
/sm_research refill
/sm_calendar plan

# During the week: daily flow above

# Friday: recycle top performers
/sm_repurpose recycle
```

---

## Customization

### Your Brand Profile

Everything is driven by `~/.smstack/profile.json`. You can:
- Re-run `/sm_discover` to update your profile
- Run `/sm_discover voice` to recalibrate tone only
- Edit `profile.json` directly for fine-tuning

### Reference Files

The `references/` directory contains the knowledge base:
- **`viral-patterns.md`** — 8 hook formulas, 6 post structures, engagement triggers, platform-specific mechanics
- **`post-formats.md`** — 10 reusable format templates with archetype pairings
- **`platform-specs.md`** — Character limits, formatting rules, adaptation matrices, timing strategies

You can modify these to add your own patterns or adjust platform rules.

---

## Platforms Supported

| Platform | Strength | Format |
|----------|----------|--------|
| **LinkedIn** | Long-form thought leadership | 150-300 words, hooks above fold |
| **X** | Punchy insights, hot takes | Single tweets or 4-8 tweet threads |
| **Threads** | Casual, conversational, community | 100-200 words, personality-forward |

---

## FAQ

**Q: Does this post for me automatically?**
No. smstack generates content — you review, copy, and publish manually. You stay in control.

**Q: Can I use this for topics outside AI/tech?**
Yes. The skill system is topic-agnostic. `/sm_discover` calibrates to your specific niche, whatever it is.

**Q: How is this different from ChatGPT or other AI writers?**
Three things: (1) Voice calibration — it learns how *you* sound, not generic professional-speak. (2) Fact verification — every claim is checked before you publish. (3) Platform-native — each platform gets a genuine rewrite, not copy-paste.

**Q: What if I only use LinkedIn?**
That works. You can skip the other platforms. The calendar and research skills adapt to your platform preferences.

---

## Inspiration

smstack was inspired by [gstack](https://github.com/garrytan/gstack) by [Garry Tan](https://github.com/garrytan). gstack showed what's possible when you build opinionated, production-grade Claude Code skills — smstack takes that same approach and applies it to social media content creation. Thank you Garry for open-sourcing gstack and sparking this.

---

## Built With

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) — Anthropic's CLI for Claude
- Claude Code Skills — the skill system that makes this possible
- Pure markdown + bash — no dependencies, no build step, no npm install

---

## License

MIT License. See [LICENSE](LICENSE) for details.
