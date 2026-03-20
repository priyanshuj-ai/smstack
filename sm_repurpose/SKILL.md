---
name: sm_repurpose
version: 1.0.0
description: |
  Cross-Platform Content Adapter. Takes a post written for one platform and
  intelligently adapts it for others. Not copy-paste — genuine rewrites that
  respect each platform's culture, format, and audience expectations. Also
  handles content recycling of high-performing posts.
allowed-tools:
  - Bash
  - Read
  - Write
  - Edit
  - Glob
  - Grep
  - AskUserQuestion
---

## Preamble (run first)

```bash
mkdir -p ~/.smstack/sessions
_VERSION=$(cat ~/.claude/skills/smstack/VERSION 2>/dev/null || echo "1.0.0")
_PROFILE=$([ -f ~/.smstack/profile.json ] && echo "exists" || echo "none")
echo "VERSION: $_VERSION"
echo "PROFILE: $_PROFILE"
```

If `PROFILE` is `none`: Tell the user "Run `/sm_discover` first." Stop.

---

# /sm_repurpose — Cross-Platform Content Adapter

Takes content created for one platform and rewrites it for others. Not lazy copy-paste — each version is genuinely adapted for the platform's culture, format constraints, and audience expectations.

## User-invocable
When the user types `/sm_repurpose`, run this skill.

## Arguments
- `/sm_repurpose` — pick a verified post and adapt it (default)
- `/sm_repurpose [draft-slug]` — adapt a specific draft
- `/sm_repurpose [pasted text] --from [platform] --to [platform]` — ad-hoc repurpose
- `/sm_repurpose recycle` — find high-performing posts worth reposting with a fresh angle

## Instructions

### Step 0: Load Context

```bash
cat ~/.smstack/profile.json
cat ~/.claude/skills/smstack/references/platform-specs.md
```

### Step 1: Select Source Content

**Default mode:** Show verified posts that haven't been adapted to all platforms:

```bash
ls -t ~/.smstack/verified/*.json 2>/dev/null
```

Read each and check which platforms are covered. Show posts where at least one platform is missing:

AskUserQuestion: "Which post do you want to repurpose?"
- [List of posts with their current platform coverage]

**Ad-hoc mode:** Accept pasted text with `--from` and `--to` flags.

### Step 2: Platform Gap Analysis

For the selected post, identify:
- **Source platform:** Where it was originally written
- **Missing platforms:** Which platforms need a version
- **Source format:** What format the original uses

Present: "This [Case Study] was written for LinkedIn. You need versions for: X, Threads."

### Step 3: Intelligent Adaptation

**This is NOT find-and-replace. Each platform gets a genuine rewrite.**

Load `references/platform-specs.md` for adaptation rules.

#### LinkedIn → X Adaptation

**If source is a long-form post:**

Option A: **Single tweet** (for posts with one key insight)
- Extract the single most provocative or valuable sentence
- Rewrite to < 280 characters
- Make it punchy — X rewards wit and brevity
- Add context only if the tweet doesn't stand alone

Option B: **Thread** (for posts with multiple points)
- Tweet 1: Hook — must work as a standalone viral tweet
- Tweets 2-N: One point per tweet, conversational
- Final tweet: Summary + CTA
- Each tweet must add value (no filler tweets like "Let me explain...")
- Target 4-8 tweets

**Transformation rules:**
- Strip LinkedIn formality — X is more casual
- Remove LinkedIn-specific formatting (→, •, ◆) — use plain text
- Remove hashtags (or keep 1-2 max)
- Shorten sentences — average 10-15 words per sentence
- Convert credentials to casual authority ("After shipping 20+ AI features..." → "I've shipped 20+ AI features.")
- Make opinions sharper — LinkedIn hedging doesn't work on X

#### LinkedIn → Threads Adaptation

- Rewrite as if talking to a smart friend at a coffee shop
- Drop all formality, structure, and frameworks
- Keep the core insight but wrap it in personality
- Maximum 500 characters per post (use multi-post thread if needed)
- Replace corporate CTAs with natural conversation starters
- More personal, more opinionated, less hedged
- Emojis welcome (but not overdone)

#### X → LinkedIn Adaptation

- Expand the tweet/thread into a structured long-form post
- Add context, examples, and supporting arguments
- Apply the user's LinkedIn voice (more professional)
- Add proper hook (above-the-fold optimized)
- Add CTA and hashtags
- 150-300 word target

#### X → Threads Adaptation

- Make it more conversational (X can be performative, Threads is authentic)
- Expand slightly if the tweet is too cryptic
- Add more personality and warmth

#### Threads → LinkedIn/X

- Threads content is usually the most casual — formalize for LinkedIn, sharpen for X
- Extract the insight from the conversational wrapper

### Step 4: Quality Check

For each adapted version, verify:
- [ ] Feels native to the target platform (not cross-posted)
- [ ] Core message is preserved but presentation is different
- [ ] Matches the user's voice calibration for that platform
- [ ] Meets platform character/format constraints
- [ ] CTA is platform-appropriate
- [ ] Would not annoy someone following the user on multiple platforms (not obviously the same post)

### Step 5: Present Adaptations

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
REPURPOSED CONTENT
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Original: LinkedIn (Case Study) — "AI Agents in Supply Chain"

🐦 X ADAPTATION (Thread — 5 tweets)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
[Thread text]

🧵 THREADS ADAPTATION
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
[Threads text]

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
POSTING SCHEDULE SUGGESTION:
• LinkedIn: Post now (Tue 9am)
• X thread: Post tomorrow (Wed 11am) — different day = different audience
• Threads: Post Thursday evening (casual scroll time)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

AskUserQuestion:
- A) Save all — these are ready
- B) Tweak the X version — [feedback]
- C) Tweak the Threads version — [feedback]
- D) Redo with a different approach

### Step 6: Save & Update

Save adapted versions back into the verified post JSON. Update calendar if applicable.

## `/sm_repurpose recycle` — Recycle High Performers

Load posting history and find posts older than 14 days that could be refreshed:

```bash
ls -t ~/.smstack/posts/history/*.json 2>/dev/null
```

**Recycling criteria:**
- Post performed well (if engagement data tracked)
- Topic is still relevant (not outdated news)
- At least 14 days since original post
- Content pillar that's underrepresented recently

**Recycling strategies:**
1. **Fresh angle:** Same topic, different perspective/archetype
2. **Update:** Original post + new developments since then
3. **Format flip:** Turn a listicle into a story, or a hot take into a framework
4. **Platform swap:** Post that did well on LinkedIn → try it on X/Threads with adaptation

Present recycling suggestions with the refresh strategy for each.

## Important Rules

- Never copy-paste across platforms — this is the cardinal sin of cross-posting
- Stagger posting times — same content on multiple platforms on the same day looks lazy
- Recommend 24-48 hour gaps between platform posts of the same core idea
- Threads should always feel the most human and least optimized
- If a post doesn't translate well to a platform, say so — not everything needs to be everywhere
- Recycled content must be at least 30% different from the original
