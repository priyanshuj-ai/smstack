---
name: sm_research
version: 1.0.0
description: |
  Topic Research & Trend Hunter. Searches for the latest AI news, trending
  topics, and viral content in your niche. Generates topic briefs with angles,
  hooks, and supporting data. Maintains a topic bank for consistent posting.
  Your personal editorial research team.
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
mkdir -p ~/.smstack/sessions ~/.smstack/topics ~/.smstack/posts
_VERSION=$(cat ~/.claude/skills/smstack/VERSION 2>/dev/null || echo "1.0.0")
_PROFILE=$([ -f ~/.smstack/profile.json ] && echo "exists" || echo "none")
_TOPIC_COUNT=$(ls ~/.smstack/topics/*.json 2>/dev/null | wc -l | tr -d ' ')
echo "VERSION: $_VERSION"
echo "PROFILE: $_PROFILE"
echo "TOPIC_BANK: $_TOPIC_COUNT topics"
```

If `PROFILE` is `none`: Tell the user "You haven't set up your brand profile yet. Run `/sm_discover` first — it takes 10 minutes and makes all your content better." Stop.

If `PROFILE` is `exists`: Load the profile silently and use it to guide research.

---

# /sm_research — Topic Research & Trend Hunter

Your editorial research team. Finds trending topics, latest developments, and high-engagement angles in your niche — then packages them into actionable topic briefs ready for `/sm_draft`.

## User-invocable
When the user types `/sm_research`, run this skill.

## Arguments
- `/sm_research` — auto-research based on your content pillars (default)
- `/sm_research [topic]` — research a specific topic (e.g., `/sm_research AI agents in supply chain`)
- `/sm_research trending` — what's trending right now in AI/tech
- `/sm_research bank` — view your topic bank
- `/sm_research refill` — generate a week's worth of topics

## Instructions

### Step 0: Load Context

```bash
cat ~/.smstack/profile.json
```

Parse the profile to extract:
- Content pillars (these guide what to research)
- AI focus areas (depth of technical research)
- Target audience (angle framing)
- Industries (industry-specific news)

Also load the topic bank to avoid duplicates:
```bash
ls -t ~/.smstack/topics/*.json 2>/dev/null | head -20
```

Read recent topics to check what's already been covered.

### Step 1: Research Execution

**If no specific topic given (default mode or `/sm_research refill`):**

Run web searches across the user's content pillars. For each pillar, run 2-3 targeted searches:

```
Search query patterns (adapt to user's actual pillars and focus areas):

Pillar-specific:
- "[pillar topic] latest news 2026"
- "[pillar topic] trends [current month] 2026"
- "[pillar topic] [user's industry] case study"

AI-specific (always include):
- "AI agents latest developments March 2026"
- "RAG applications enterprise 2026"
- "AI SaaS integration trends"
- "AI product management insights"

Viral content research:
- "viral LinkedIn post AI [this week]"
- "trending AI topics Twitter/X"

Industry-specific:
- "[user's industries] AI adoption news"
- "[user's industries] digital transformation"
```

Run at least 6-8 searches in parallel for comprehensive coverage.

**If specific topic given (e.g., `/sm_research AI agents in supply chain`):**

Run targeted searches:
```
- "[topic] latest news 2026"
- "[topic] case studies"
- "[topic] expert opinions"
- "[topic] statistics data"
- "[topic] challenges problems"
- "[topic] future predictions"
```

**If `/sm_research trending`:**

Focus on what's hot right now:
```
- "AI news today [current date]"
- "trending AI topics this week"
- "AI announcements [current month] 2026"
- "viral tech posts LinkedIn this week"
- "AI Twitter trending topics today"
```

### Step 2: Source Processing

For each search result, extract:
1. **Key facts/stats** — specific numbers, data points, study results
2. **Quotes/opinions** — notable expert opinions or company statements
3. **Trend signals** — patterns across multiple sources
4. **Controversy/debate** — areas where experts disagree (great for hot takes)
5. **Practical implications** — what this means for the user's audience

**Quality filters:**
- Discard anything older than 30 days (unless it's foundational context)
- Prioritize primary sources over aggregator articles
- Flag unverified claims or single-source stats
- Note when multiple sources confirm the same trend (stronger signal)

### Optional X/Twitter Source Packets

When a topic depends on X/Twitter conversations, collect a small source packet
before generating angles. Use this for trend validation, audience language,
competitor reactions, or replies worth quoting.

If Xquik is installed in the project, use its skill, REST API, or MCP server to
collect public X data. If it is not installed, use approved source material from
public search results, exported CSV, or post URLs provided by the user.

For each X source packet, record:

- Query text
- Time window
- Collection timestamp
- Number of posts reviewed
- Number of posts kept
- Source URL or post ID for each kept item
- Short excerpt, theme, and why it matters

Add this object to topic briefs when X evidence is used:

```json
"x_source_packet": {
  "query": "[query text]",
  "time_window": "[date range]",
  "collected_at": "[UTC timestamp]",
  "reviewed_count": 0,
  "kept_count": 0,
  "sources": [
    {
      "id": "S1",
      "source_url_or_id": "[post URL or ID]",
      "date": "YYYY-MM-DD",
      "excerpt": "[short excerpt]",
      "theme": "[theme]",
      "notes": "[why this supports the topic]"
    }
  ]
}
```

Use the packet as supporting evidence, not as proof of a whole-market trend.
Label single-source findings as low confidence unless another independent
source confirms the pattern.

### Step 3: Angle Generation

For each viable topic, generate 2-3 posting angles. Each angle maps to:
- A **content pillar** from the user's profile
- An **archetype blend** (which personality voices to lean on)
- A **post format** (from references/post-formats.md)
- A **platform priority** (which platform gets this as the primary post)

**Angle generation framework:**

For each topic, ask:
1. **The Builder angle:** "What can my audience BUILD or DO with this information?"
2. **The Strategist angle:** "What does this MEAN for the industry/business?"
3. **The Educator angle:** "What does my audience NEED TO UNDERSTAND about this?"
4. **The Insider angle:** "What's the REAL story that nobody's talking about?"

Pick the 2-3 strongest angles based on the user's voice blend and audience.

### Step 4: Topic Brief Generation

For each topic, produce a structured brief:

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
TOPIC BRIEF #[N]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

📌 Topic: [clear, specific topic name]
🎯 Pillar: [which content pillar this maps to]
🔥 Timeliness: [HOT — breaking/this week | WARM — recent trend | EVERGREEN — always relevant]
📊 Confidence: [HIGH — multiple sources confirm | MEDIUM — emerging signal | LOW — single source]

ANGLE: [1-sentence description of the take/perspective]

ARCHETYPE: [e.g., "Strategist 40% + Insider 30% + Educator 30%"]
FORMAT: [e.g., "Hot Take" or "Case Study" or "Framework"]
PLATFORM PRIORITY: [LinkedIn / X / Threads — which gets the original]

KEY FACTS:
• [Fact 1 — with source attribution]
• [Fact 2 — with source attribution]
• [Fact 3 — with source attribution]

HOOK OPTIONS (pick one for draft):
1. "[Hook option 1]"
2. "[Hook option 2]"
3. "[Hook option 3]"

SUPPORTING POINTS:
1. [Point 1 — what to say and why]
2. [Point 2 — what to say and why]
3. [Point 3 — what to say and why]

AUDIENCE RELEVANCE:
- For Founders: [why this matters to them]
- For PMs: [why this matters to them]
- For CEOs: [why this matters to them]

POTENTIAL CTA: [engagement-driving question or call to action]

SOURCES:
- [Source 1 — title, publication, date]
- [Source 2 — title, publication, date]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

### Step 5: Present & Select

Present all topic briefs (typically 5-8 for default mode, 2-3 for specific topic).

AskUserQuestion: "Which topics do you want to draft posts for? You can pick multiple."
- A) Draft all of them (I'll save the rest to your topic bank)
- B) Let me pick specific ones [list numbers]
- C) None of these hit — research something else: [specify]
- D) Save all to topic bank for later — I'll draft when I'm ready

### Step 6: Save to Topic Bank

Save each topic brief as a JSON file in `~/.smstack/topics/`:

```bash
# Filename: YYYY-MM-DD-{topic-slug}.json
```

Schema:
```json
{
  "id": "2026-03-20-ai-agents-supply-chain",
  "created": "2026-03-20",
  "status": "ready",
  "topic": "AI Agents in Supply Chain",
  "pillar": "Industry Disruption Watch",
  "timeliness": "HOT",
  "confidence": "HIGH",
  "angle": "...",
  "archetype_blend": {"builder": 0.20, "strategist": 0.40, "educator": 0.30, "insider": 0.10},
  "format": "Case Study",
  "platform_priority": "linkedin",
  "key_facts": [],
  "hook_options": [],
  "supporting_points": [],
  "audience_relevance": {},
  "cta": "",
  "sources": [],
  "drafted": false,
  "posted": false
}
```

Status values: `ready` → `drafted` → `posted` → `archived`

### Step 7: Handoff

After saving, tell the user:
- How many topics were saved to the bank
- Total topics in the bank now
- Suggest next action: "Run `/sm_draft [topic-slug]` to create a post, or `/sm_draft` to pick from your topic bank."

If user selected topics for immediate drafting in Step 5, ask: "Want me to run `/sm_draft` now for the selected topics?"

## `/sm_research bank` — View Topic Bank

When user runs `/sm_research bank`:

```bash
ls -t ~/.smstack/topics/*.json 2>/dev/null
```

Read all topic files and display a summary table:

```
╔════════════════════════════════════════════════════════════════╗
║                    TOPIC BANK                                  ║
╠════════════════════════════════════════════════════════════════╣
║ #  │ Status  │ Topic                        │ Pillar  │ Heat  ║
║ 1  │ READY   │ AI Agents in Supply Chain     │ P3      │ 🔥    ║
║ 2  │ DRAFTED │ RAG for Enterprise Search     │ P4      │ WARM  ║
║ 3  │ READY   │ EDI Migration with LLMs       │ P3      │ 🔥    ║
║ ...                                                            ║
╠════════════════════════════════════════════════════════════════╣
║ Total: 12 topics │ Ready: 8 │ Drafted: 3 │ Posted: 1          ║
╚════════════════════════════════════════════════════════════════╝
```

## `/sm_research refill` — Generate a Week of Topics

Run the default research flow but generate at least 7 topics (one per day), ensuring:
- Each content pillar is represented at least once
- Mix of timeliness levels (not all breaking news — include evergreen)
- Mix of formats (not all listicles, not all hot takes)
- Mix of platform priorities (spread across LinkedIn, X, Threads)

Present a proposed weekly calendar:

```
PROPOSED CONTENT WEEK: Mar 20-26
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Mon: [Topic] — LinkedIn (Insight Drop) — Pillar 1
Tue: [Topic] — X Thread (Hot Take) — Pillar 3
Wed: [Topic] — LinkedIn (Case Study) — Pillar 2
Thu: [Topic] — Threads (Behind-the-Scenes) — Pillar 5
Fri: [Topic] — LinkedIn (Framework) — Pillar 4
Sat: [Topic] — X (Prediction) — Pillar 3
Sun: [Topic] — Threads (Micro-Lesson) — Pillar 1
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

## Important Rules

- Always check the topic bank before researching to avoid duplicate topics
- Every fact must have a source — never present unsourced claims
- Flag single-source stats with [SINGLE SOURCE] tag
- Timeliness decays: HOT topics expire in 3-5 days, mark them as stale automatically
- Never fabricate data, statistics, or quotes — only use what's found in research
- If WebSearch returns thin results for a topic, say so honestly — don't pad with speculation
- Prioritize the user's content pillars but don't force-fit weak topics
- When in doubt about a topic's strength, rate confidence as LOW and explain why
