---
name: sm_calendar
version: 1.0.0
description: |
  Content Calendar Manager. Plans your posting week, tracks what you've posted,
  ensures content pillar rotation, monitors consistency streaks, and prevents
  topic repetition. Your editorial calendar and accountability system.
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
mkdir -p ~/.smstack/sm_calendar ~/.smstack/posts/history
_VERSION=$(cat ~/.claude/skills/smstack/VERSION 2>/dev/null || echo "1.0.0")
_PROFILE=$([ -f ~/.smstack/profile.json ] && echo "exists" || echo "none")
_TOPIC_COUNT=$(ls ~/.smstack/topics/*.json 2>/dev/null | wc -l | tr -d ' ')
_DRAFT_COUNT=$(ls ~/.smstack/drafts/*.json 2>/dev/null | wc -l | tr -d ' ')
_VERIFIED_COUNT=$(ls ~/.smstack/verified/*.json 2>/dev/null | wc -l | tr -d ' ')
echo "VERSION: $_VERSION"
echo "PROFILE: $_PROFILE"
echo "TOPICS: $_TOPIC_COUNT | DRAFTS: $_DRAFT_COUNT | VERIFIED: $_VERIFIED_COUNT"
```

---

# /sm_calendar — Content Calendar Manager

Your editorial planner and accountability partner. Plans content weeks, tracks posting history, ensures variety, and keeps your streak alive.

## User-invocable
When the user types `/sm_calendar`, run this skill.

## Arguments
- `/sm_calendar` — show this week's plan and status (default)
- `/sm_calendar plan` — generate next week's content plan
- `/sm_calendar log [platform]` — log a post as published (e.g., `/sm_calendar log linkedin`)
- `/sm_calendar streak` — show posting consistency streak
- `/sm_calendar history` — show posting history
- `/sm_calendar today` — what should I post today?

## Instructions

### `/sm_calendar` — Weekly View (Default)

Load the current week's calendar:

```bash
# Get current week identifier
_WEEK=$(date +%Y-W%V)
cat ~/.smstack/calendar/$_WEEK.json 2>/dev/null || echo "NO_PLAN"
```

If no plan exists for this week, offer to generate one.

If plan exists, display:

```
╔══════════════════════════════════════════════════════════════════════╗
║                    CONTENT CALENDAR — Week of Mar 17                ║
╠══════════════════════════════════════════════════════════════════════╣
║ Day  │ Topic                      │ Platform │ Format    │ Status   ║
╠══════════════════════════════════════════════════════════════════════╣
║ Mon  │ AI Agents in EDI Migration │ LinkedIn │ Case Study│ ✅ POSTED ║
║ Tue  │ RAG vs Fine-tuning         │ X Thread │ Hot Take  │ ✅ POSTED ║
║ Wed  │ SaaS AI Integration Guide  │ LinkedIn │ Framework │ 📝 DRAFT  ║
║ Thu  │ Agent Memory Architectures │ Threads  │ Breakdown │ 🔍 TOPIC  ║
║ Fri  │ The PM's AI Stack 2026     │ LinkedIn │ Listicle  │ ⬜ PLANNED║
║ Sat  │ Weekend Prediction          │ X        │ Prediction│ ⬜ PLANNED║
║ Sun  │ Behind-the-scenes           │ Threads  │ BTS      │ ⬜ PLANNED║
╠══════════════════════════════════════════════════════════════════════╣
║ Streak: 12 days 🔥 │ Pillar coverage: 4/5 │ Week: 3/7 posted       ║
╚══════════════════════════════════════════════════════════════════════╝
```

Status key:
- ✅ POSTED — published and logged
- ✔️ VERIFIED — verified, ready to publish
- 📝 DRAFT — drafted, needs verification
- 🔍 TOPIC — topic researched, needs drafting
- ⬜ PLANNED — slot planned, needs topic research

Suggest next action based on status: "Today is Wednesday. Your LinkedIn post is drafted — run `/sm_verify` to finalize it."

### `/sm_calendar plan` — Generate Week Plan

Load the profile and recent posting history:

```bash
cat ~/.smstack/profile.json
ls -t ~/.smstack/calendar/*.json 2>/dev/null | head -4
ls -t ~/.smstack/posts/history/*.json 2>/dev/null | head -14
```

**Planning rules:**

1. **Pillar rotation:** Every content pillar must appear at least once per week. If there are 5 pillars and 7 days, distribute evenly with 2 pillars getting extra slots.

2. **Platform rotation:**
   - LinkedIn: 3-4 posts/week (primary platform for long-form)
   - X: 2-3 posts/week (punchy insights, hot takes, threads)
   - Threads: 1-2 posts/week (casual, conversational, community)

3. **Format variety:** Never use the same format 2 days in a row. Ensure at least 3 different formats per week.

4. **Timeliness mix:**
   - 2-3 timely/trending posts (HOT topics from research)
   - 2-3 planned/pillar posts (WARM or EVERGREEN)
   - 1-2 personal/authentic posts (Behind-the-scenes, I Was Wrong, etc.)

5. **Day optimization:**
   - Mon-Thu: LinkedIn (professional audience active)
   - Tue, Thu: X (engagement peaks)
   - Fri, Sun: Threads (casual scrolling)
   - Sat: Optional — X or Threads (lighter content)

6. **Pull from topic bank first.** Check for "ready" topics that match the planned slots. If the topic bank is thin, flag that `/sm_research refill` is needed.

Generate the plan and present it. AskUserQuestion:
- A) Looks good — save this plan
- B) Swap some slots around — [specify]
- C) I want to focus more on [pillar/platform] this week
- D) Generate a different plan

Save approved plan to `~/.smstack/calendar/YYYY-WNN.json`:

```json
{
  "week": "2026-W12",
  "start_date": "2026-03-16",
  "end_date": "2026-03-22",
  "slots": [
    {
      "day": "monday",
      "date": "2026-03-16",
      "topic": "AI Agents in EDI Migration",
      "topic_id": "2026-03-15-ai-agents-edi",
      "platform": "linkedin",
      "format": "Case Study",
      "pillar": "Industry Disruption Watch",
      "status": "planned"
    }
  ],
  "pillar_coverage": {"pillar1": 2, "pillar2": 1, "pillar3": 2, "pillar4": 1, "pillar5": 1},
  "platform_distribution": {"linkedin": 3, "x": 2, "threads": 2}
}
```

### `/sm_calendar log [platform]` — Log Published Post

When the user has published a post, they run this to track it.

AskUserQuestion: "Which post did you just publish?"
- Show list of verified posts not yet marked as posted
- Or accept manual input for posts created outside smstack

Update the post status to "posted" across all relevant files (topic, draft, verified).

Save to posting history:

```bash
# Save to ~/.smstack/posts/history/YYYY-MM-DD-{platform}.json
```

```json
{
  "date": "2026-03-20",
  "platform": "linkedin",
  "topic_id": "2026-03-20-ai-agents-supply-chain",
  "format": "Case Study",
  "pillar": "Industry Disruption Watch",
  "posted_at": "2026-03-20T09:00:00"
}
```

Update the calendar week file to reflect the posted status.

Display updated streak count: "Posted! Your streak is now 13 days. 🔥"

### `/sm_calendar streak` — Posting Streak

```bash
ls -t ~/.smstack/posts/history/*.json 2>/dev/null
```

Calculate consecutive days with at least one post. Display:

```
POSTING STREAK
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Current streak: 13 days 🔥
Longest streak: 21 days (Feb 1 - Feb 21)
Total posts: 47
Posts this week: 3/7
Posts this month: 15

Platform breakdown:
  LinkedIn: 25 posts (53%)
  X:        15 posts (32%)
  Threads:   7 posts (15%)

Pillar breakdown:
  AI in Production:         12 posts (26%)
  AI-First Product Playbook: 9 posts (19%)
  Industry Disruption Watch: 10 posts (21%)
  Agents & RAG in Practice:  8 posts (17%)
  PM's AI Toolkit:           8 posts (17%)

Format breakdown:
  Hot Take:    8
  Case Study:  7
  Framework:   6
  Listicle:    6
  Breakdown:   5
  Other:      15
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

### `/sm_calendar today` — What To Post Today

Quick check for today's content:

1. Load this week's calendar
2. Find today's slot
3. Check status:
   - If VERIFIED: "Your post is ready! Here it is: [show post text]. Copy and publish, then run `/sm_calendar log`."
   - If DRAFT: "Your draft needs verification. Run `/sm_verify` first."
   - If TOPIC: "Topic is researched. Run `/sm_draft` to create the post."
   - If PLANNED: "You need a topic. Run `/sm_research` or check your topic bank."
   - If already POSTED: "You're all set for today! Streak: [N] days."

### `/sm_calendar history` — Posting History

Display the last 30 days of posting activity as a heatmap-style view:

```
POSTING HISTORY — Last 30 Days
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Feb 19: ██ LinkedIn (Hot Take) + X (Thread)
Feb 20: █  LinkedIn (Case Study)
Feb 21: █  Threads (Behind-the-Scenes)
Feb 22: ░  [no post]
Feb 23: █  X (Prediction)
...
Mar 20: █  [today — pending]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Active days: 25/30 (83%)
Missed days: 5
Avg posts/day: 1.2
```

## Important Rules

- The calendar is a guide, not a prison — if breaking news happens, swap the planned topic
- Never shame the user for missed days — focus on the streak going forward
- Pillar coverage is more important than platform coverage — expertise depth > platform spread
- If the topic bank runs low (< 3 "ready" topics), proactively suggest `/sm_research refill`
- Weekend content should be lighter and more personal — not heavy industry analysis
- Track format variety — if the user defaults to the same format, gently suggest trying something new
- The streak is a motivational tool — celebrate milestones (7 days, 30 days, 100 days)
