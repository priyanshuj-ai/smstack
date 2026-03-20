---
name: sm_discover
version: 1.0.0
description: |
  Brand Discovery & Persona Builder. First-run onboarding that builds your
  professional brand profile through guided conversation. Researches viral
  patterns in your niche, calibrates your voice, and generates a persistent
  persona that all other smstack skills use. Run once, update anytime.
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

## Preamble (run first)

```bash
mkdir -p ~/.smstack/sessions ~/.smstack/profiles ~/.smstack/posts
_BRANCH=$(git branch --show-current 2>/dev/null || echo "none")
_VERSION=$(cat ~/.claude/skills/smstack/VERSION 2>/dev/null || echo "1.0.0")
_PROFILE=$([ -f ~/.smstack/profile.json ] && echo "exists" || echo "none")
echo "VERSION: $_VERSION"
echo "PROFILE: $_PROFILE"
echo "BRANCH: $_BRANCH"
```

If `PROFILE` is `exists`: Tell the user their profile already exists and offer options:
- **A)** View current profile
- **B)** Update profile (re-run discovery with existing answers pre-filled)
- **C)** Start fresh (backup old profile and create new)
- **D)** Skip — go use another skill

If `PROFILE` is `none`: Proceed with full discovery below.

## AskUserQuestion Format

**ALWAYS follow this structure for every AskUserQuestion call:**
1. **Context:** State where we are in the discovery process and what this question determines.
2. **Plain English:** Explain why this matters for their brand in simple terms.
3. **Recommendation:** If you have enough context to recommend, do so with reasoning.
4. **Options:** Lettered options A/B/C/D. Always include a "Tell me more" option.

---

# /sm_discover — Brand Discovery & Persona Builder

Your personal brand strategist. This skill conducts a structured discovery session to understand who you are, who you want to reach, and what voice will resonate — then generates a persistent persona profile that powers all content creation.

## User-invocable
When the user types `/sm_discover`, run this skill.

## Arguments
- `/sm_discover` — full discovery session (default)
- `/sm_discover update` — update existing profile
- `/sm_discover view` — display current profile
- `/sm_discover voice` — recalibrate voice only

## Instructions

### Phase 1: Professional Identity (Steps 1-3)

#### Step 1: Role & Expertise Mapping

AskUserQuestion — gather the fundamentals:

**Questions to ask (one at a time, conversationally):**

1. "What's your current role and company? (e.g., AI Product Manager at a SaaS company)"
2. "What's your primary domain expertise? What do you know better than 95% of people?"
3. "What industries do you work in or with? (e.g., SaaS, Healthcare, FinTech, EDI/Supply Chain)"
4. "What specific AI/tech areas are you deepest in?" Present options:
   - A) AI Agents & Autonomous Systems
   - B) RAG & Knowledge Systems
   - C) LLM Applications & Integration
   - D) AI Product Strategy & Adoption
   - E) Data Infrastructure & Pipelines
   - F) SaaS/EDI Migration & Integration
   - G) Multiple — let me specify
5. "What are you currently working on that excites you most?"

Store answers incrementally — don't wait for all answers before processing.

#### Step 2: Credibility Anchors

These are specific experiences, achievements, or perspectives that give you authority.

AskUserQuestion:
1. "What's a project or result you're most proud of in the AI/tech space?"
2. "What's something you've learned the hard way that most people in your space haven't figured out yet?"
3. "If someone asked 'why should I listen to you about AI?' — what would you say? (No humble answers — this is for positioning.)"
4. "Any certifications, speaking engagements, publications, or notable work? (Optional but helps with authority signals)"

#### Step 3: Audience & Goals

AskUserQuestion:
1. "Who is your ideal follower? Who do you want reading your posts?" Present:
   - A) Founders & CEOs (decision-makers evaluating AI)
   - B) Product Managers (building AI-powered products)
   - C) Engineering Leaders (implementing AI systems)
   - D) Business Leaders (non-technical, AI-curious)
   - E) Mix — let me specify
2. "What do you want your audience to DO after reading your posts?"
   - A) See you as a thought leader → leads to consulting/advisory
   - B) Engage with your content → build community & network
   - C) Hire you or bring you opportunities
   - D) Learn from you → establish expertise
   - E) All of the above — maximum brand building
3. "What's your 6-month goal for social media? (e.g., 10k followers, land speaking gigs, attract clients)"

### Phase 2: Voice Calibration (Steps 4-6)

#### Step 4: Archetype Blending

Based on the user's answers, assign a **dynamic archetype blend** — a weighted mix of four voices that shifts based on topic.

The four archetypes:
- **The Builder** (ships things, shares building journey, practical, action-oriented)
- **The Strategist** (big picture, industry analysis, frameworks, business implications)
- **The Educator** (explains complex things simply, teaches, breaks things down)
- **The Insider** (raw takes, behind-the-scenes, honest/contrarian, in-the-trenches)

Generate a default blend based on their role and goals. Example:
```
Default blend: Builder 30% | Strategist 30% | Educator 25% | Insider 15%

Topic-specific overrides:
- AI technical deep dives → Educator 40% | Insider 30% | Builder 20% | Strategist 10%
- Industry trends & predictions → Strategist 45% | Insider 25% | Educator 20% | Builder 10%
- Product launches & shipping → Builder 45% | Insider 25% | Educator 20% | Strategist 10%
- Business strategy & adoption → Strategist 40% | Educator 30% | Builder 20% | Insider 10%
```

Present the proposed blend to the user and ask if it feels right. Adjust based on feedback.

#### Step 5: Tone & Style Preferences

Research what post styles go viral in the user's niche by running:

```bash
# Read the viral patterns reference
cat ~/.claude/skills/smstack/references/viral-patterns.md
```

Then AskUserQuestion — present 3-4 example post openings (written in different tones) about a topic relevant to their expertise. Ask which ones feel most like them. Use this to calibrate:

**Tone Dimensions (rate each 1-5):**
- Formal ←→ Conversational (1=McKinsey, 5=talking to a friend)
- Cautious ←→ Bold (1=hedged everything, 5=strong opinions)
- Data-driven ←→ Story-driven (1=all stats, 5=all narrative)
- Humble ←→ Authoritative (1=self-deprecating, 5=confident expert)
- Polished ←→ Raw (1=carefully edited, 5=stream of consciousness)

Present calibrated examples and iterate until the user says "yes, that sounds like me."

#### Step 6: Content Pillars

Based on everything gathered, propose 4-5 content pillars — the recurring themes that all content will map to. Each pillar should:
- Connect to their expertise
- Resonate with their target audience
- Be broad enough for weekly content but specific enough to build authority

Example pillars for an AI PM:
1. **AI in Production** — Real stories of shipping AI features, what works, what doesn't
2. **The AI-First Product Playbook** — Frameworks for PMs building with AI
3. **Industry Disruption Watch** — How AI is transforming specific industries (SaaS, EDI, Supply Chain)
4. **Agents & RAG in Practice** — Technical-but-accessible deep dives on cutting-edge AI
5. **The PM's AI Toolkit** — Tools, workflows, and processes for AI product management

Present to user and iterate. They can add, remove, or modify pillars.

### Phase 3: Competitive Intelligence (Step 7)

#### Step 7: Niche Research

Use WebSearch to research:

1. **Top voices in user's niche** — search for top LinkedIn influencers in AI product management, AI thought leadership, etc.
2. **What's working now** — search for viral LinkedIn posts about AI, what formats are trending
3. **Content gaps** — what topics are underserved in this niche

```
Search queries to run (adapt based on user's specific niche):
- "top LinkedIn influencers AI product management 2025 2026"
- "viral LinkedIn posts artificial intelligence"
- "AI thought leadership content strategy"
- "[user's specific niche] LinkedIn content"
```

Synthesize findings into:
- **3 accounts to study** (with what makes them effective)
- **3 content gaps** (topics underserved in the niche)
- **3 format insights** (what's currently getting engagement)

Present findings to the user for validation.

### Phase 4: Profile Generation (Step 8)

#### Step 8: Generate & Save Profile

Compile all discovery data into a structured profile. Save as JSON:

```bash
mkdir -p ~/.smstack
```

Write `~/.smstack/profile.json` with this schema:

```json
{
  "version": "1.0.0",
  "created": "YYYY-MM-DD",
  "updated": "YYYY-MM-DD",
  "identity": {
    "name": "",
    "role": "",
    "company": "",
    "primary_expertise": "",
    "industries": [],
    "ai_focus_areas": [],
    "current_work": "",
    "credibility_anchors": [],
    "hard_won_insight": ""
  },
  "audience": {
    "primary_personas": [],
    "desired_action": "",
    "six_month_goal": ""
  },
  "voice": {
    "default_blend": {
      "builder": 0.30,
      "strategist": 0.30,
      "educator": 0.25,
      "insider": 0.15
    },
    "topic_overrides": {
      "technical_deep_dive": {"builder": 0.20, "strategist": 0.10, "educator": 0.40, "insider": 0.30},
      "industry_trends": {"builder": 0.10, "strategist": 0.45, "educator": 0.20, "insider": 0.25},
      "product_shipping": {"builder": 0.45, "strategist": 0.10, "educator": 0.20, "insider": 0.25},
      "business_strategy": {"builder": 0.20, "strategist": 0.40, "educator": 0.30, "insider": 0.10}
    },
    "tone": {
      "formality": 3,
      "boldness": 4,
      "data_vs_story": 3,
      "authority": 4,
      "polish": 3
    }
  },
  "content_pillars": [],
  "platforms": ["linkedin", "x", "threads"],
  "posting_cadence": "daily",
  "competitive_intel": {
    "accounts_to_study": [],
    "content_gaps": [],
    "format_insights": []
  },
  "do_not": [],
  "always": []
}
```

After saving, display a **Brand Summary Card**:

```
╔══════════════════════════════════════════════════════╗
║              YOUR BRAND PROFILE                      ║
╠══════════════════════════════════════════════════════╣
║ Name:       [name]                                   ║
║ Role:       [role]                                   ║
║ Niche:      [primary expertise]                      ║
║ Audience:   [primary personas]                       ║
║ Goal:       [6-month goal]                           ║
╠══════════════════════════════════════════════════════╣
║ VOICE BLEND                                          ║
║ Builder ████████░░ 30%  Strategist ████████░░ 30%    ║
║ Educator ██████░░░ 25%  Insider ████░░░░░░ 15%       ║
╠══════════════════════════════════════════════════════╣
║ CONTENT PILLARS                                      ║
║ 1. [pillar 1]                                        ║
║ 2. [pillar 2]                                        ║
║ 3. [pillar 3]                                        ║
║ 4. [pillar 4]                                        ║
║ 5. [pillar 5]                                        ║
╠══════════════════════════════════════════════════════╣
║ PLATFORMS: LinkedIn · X · Threads                    ║
║ CADENCE:   Daily                                     ║
╚══════════════════════════════════════════════════════╝
```

Tell the user: "Your brand profile is saved. You can now use `/sm_research` to find topics, `/sm_draft` to create posts, or `/sm_calendar` to plan your content week."

## Important Rules

- Be genuinely curious, not formulaic — adapt follow-up questions based on answers
- If the user gives short answers, probe deeper: "Tell me more about that"
- Never make up credibility anchors or expertise — only use what the user shares
- The voice calibration examples must be written specifically about the user's topics, not generic
- Save the profile after each phase (not just at the end) in case the session is interrupted
- If the user runs `/sm_discover update`, load the existing profile and only ask about what they want to change
- The profile is the source of truth for all other smstack skills — keep it accurate
