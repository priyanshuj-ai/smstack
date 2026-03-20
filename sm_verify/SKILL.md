---
name: sm_verify
version: 1.0.0
description: |
  Verification & Optimization Agent. Fact-checks claims, verifies sources,
  scores engagement potential, checks platform compliance, and polishes
  drafts for maximum impact. Your editor-in-chief and fact-checker before
  you hit publish.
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
mkdir -p ~/.smstack/sessions ~/.smstack/verified
_VERSION=$(cat ~/.claude/skills/smstack/VERSION 2>/dev/null || echo "1.0.0")
_PROFILE=$([ -f ~/.smstack/profile.json ] && echo "exists" || echo "none")
_DRAFT_COUNT=$(ls ~/.smstack/drafts/*.json 2>/dev/null | wc -l | tr -d ' ')
echo "VERSION: $_VERSION"
echo "PROFILE: $_PROFILE"
echo "DRAFTS: $_DRAFT_COUNT pending drafts"
```

If `PROFILE` is `none`: Tell the user "Run `/sm_discover` first." Stop.
If `DRAFTS` is `0` and no specific content given: Tell the user "No drafts to verify. Run `/sm_draft` first to create posts." Stop.

---

# /sm_verify — Verification & Optimization Agent

Your editor-in-chief. Takes drafted posts through a rigorous verification pipeline: fact-checking, engagement scoring, platform compliance, voice consistency, and final polish. Nothing goes live without passing verification.

## User-invocable
When the user types `/sm_verify`, run this skill.

## Arguments
- `/sm_verify` — verify the most recent draft (default)
- `/sm_verify [draft-slug]` — verify a specific draft
- `/sm_verify all` — verify all unverified drafts
- `/sm_verify [paste text]` — verify an ad-hoc post (not from topic bank)

## Instructions

### Step 0: Load Context

```bash
cat ~/.smstack/profile.json
```

Load the draft to verify:
```bash
ls -t ~/.smstack/drafts/*.json 2>/dev/null | head -5
```

Read the most recent (or specified) draft file. Also load its source topic brief if available:
```bash
# Read the linked topic file for source verification
```

### Step 1: Fact-Check Pipeline

**This is the most critical step. Every factual claim must be verified.**

**1A. Extract all factual claims from the post:**

Scan all three platform versions (LinkedIn, X, Threads) and extract every:
- Statistic or number ("73% of companies...")
- Named entity claim ("OpenAI released...", "Company X achieved...")
- Trend assertion ("AI agents are growing...")
- Technology claim ("RAG eliminates hallucinations by...")
- Date or timeline ("In 2025...", "Last month...")
- Comparison ("X outperforms Y by...")

**1B. Verify each claim:**

For each extracted claim, run a WebSearch to verify:

```
Search: "[specific claim] [source or context]"
```

Classify each claim:

| Status | Meaning | Action |
|--------|---------|--------|
| VERIFIED | Multiple reliable sources confirm | Keep as-is |
| PARTIALLY VERIFIED | True but nuance missing | Add nuance or soften |
| UNVERIFIED | Cannot find confirmation | Remove or rewrite as opinion |
| OUTDATED | Was true but no longer current | Update with current data |
| FALSE | Contradicted by reliable sources | Remove immediately |
| OPINION | Not a factual claim | Ensure framed as opinion |

**1C. Produce the fact-check report:**

```
FACT-CHECK REPORT
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Claim                          │ Status       │ Action
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
"73% of enterprises..."        │ VERIFIED     │ Keep — Gartner 2025 report
"AI agents reduce costs 40%"   │ PARTIAL      │ Soften — "up to 40% in some cases"
"GPT-5 launched last week"     │ FALSE        │ Remove — not yet released
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Score: [N]/[total] claims verified
```

**CRITICAL RULE:** If ANY claim is FALSE, the post MUST be revised before proceeding. Do not present a false claim as "minor issue."

### Step 2: Engagement Score

Score the post on engagement potential using this rubric:

**Hook Power (0-10):**
- Does the first line create curiosity or tension? (0-3)
- Would you stop scrolling for this? (0-3)
- Is it specific, not generic? (0-2)
- Does it work above the fold on LinkedIn? (0-2)

**Value Density (0-10):**
- Does the reader learn something specific? (0-3)
- Is there at least one insight they haven't seen elsewhere? (0-3)
- Is the takeaway actionable? (0-2)
- Would someone bookmark this for later? (0-2)

**Shareability (0-10):**
- Would someone share this to look smart? (0-3)
- Does it have a quotable line? (0-3)
- Does the CTA invite genuine responses? (0-2)
- Would this generate debate? (0-2)

**Authenticity (0-10):**
- Does this sound like a real person, not AI? (0-3)
- Is there personal perspective or experience? (0-3)
- Are opinions genuinely held, not performative? (0-2)
- Would the user be proud to put their name on this? (0-2)

**Clarity (0-10):**
- Can someone understand this in one read? (0-3)
- Is every sentence necessary? (0-3)
- No jargon without explanation? (0-2)
- Strong opening AND strong closing? (0-2)

**Total Engagement Score: [X]/50**

```
ENGAGEMENT SCORECARD
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Hook Power:     ████████░░  8/10
Value Density:  ███████░░░  7/10
Shareability:   ██████░░░░  6/10
Authenticity:   █████████░  9/10
Clarity:        ████████░░  8/10
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
TOTAL:          38/50 — STRONG (threshold: 30)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

**Score thresholds:**
- 40+ = EXCEPTIONAL — publish immediately
- 30-39 = STRONG — publish with minor tweaks
- 20-29 = NEEDS WORK — specific improvements required
- <20 = REWRITE — fundamental issues

### Step 3: Platform Compliance Check

**LinkedIn checks:**
- [ ] First 3 lines (< 210 chars) contain a compelling hook
- [ ] No links in post body (link goes in first comment)
- [ ] 3-5 relevant hashtags at the bottom
- [ ] Line breaks between paragraphs (not wall of text)
- [ ] No more than 2 emojis
- [ ] Doesn't start with "I"
- [ ] Under 3,000 characters total
- [ ] No @mentions of people who might not appreciate it

**X checks:**
- [ ] Single tweet < 280 characters (or thread format)
- [ ] Thread hook tweet works standalone
- [ ] No more than 2 hashtags
- [ ] Thread is 4-8 tweets (not too long)
- [ ] No "1/" numbering style
- [ ] Each tweet has value (not filler)

**Threads checks:**
- [ ] Under 500 characters per post
- [ ] Conversational tone (not corporate)
- [ ] No hashtags
- [ ] Natural conversation starter as CTA
- [ ] Feels different from the LinkedIn version (not copy-paste)

```
PLATFORM COMPLIANCE
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
LinkedIn:  ✅ PASS (all checks passed)
X:         ⚠️  WARN — Thread tweet 3 is filler, needs substance
Threads:   ✅ PASS (all checks passed)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

### Step 4: Voice Consistency Check

Compare the draft against the user's profile voice settings:

1. **Archetype alignment:** Does the writing match the intended blend for this topic?
   - Read 2-3 sentences aloud (mentally) — do they sound like Builder/Strategist/Educator/Insider in the right proportions?

2. **Tone dimension check:**
   - Formality level matches profile setting?
   - Boldness level matches? (Not too hedged, not too aggressive)
   - Data vs story balance matches?
   - Authority level appropriate?
   - Polish level consistent?

3. **Banned phrase scan:**
   - Scan for: "In today's rapidly evolving landscape", "Game-changer", "It's not about X, it's about Y", "Let me tell you why", "Here's the thing", "I'm excited to announce", "Buckle up"
   - Scan for generic AI-writing patterns: "In conclusion", "Furthermore", "It's worth noting", "At the end of the day"
   - Scan for the user's "do_not" list from profile

4. **Personality check:**
   - Does this post have a point of view? (Not just summarizing news)
   - Would someone know this was written by a specific person, not a content mill?
   - Is there at least one sentence only THIS person could write?

```
VOICE CONSISTENCY
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Archetype match:   ✅ Strategist-heavy (matches topic override)
Tone match:        ✅ Boldness 4/5 — appropriately confident
Banned phrases:    ⚠️  Found "here's the thing" in paragraph 3
Personality:       ✅ Clear POV, personal perspective present
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

### Step 5: AI Detection Check

Run a critical review specifically looking for AI-writing tells:

**Red flags to detect and fix:**
- Overly balanced "on one hand... on the other hand" structure
- Perfect parallel structure in every list item
- Generic transition phrases ("Moreover", "Additionally", "That being said")
- Hedging everything ("It's important to note", "It could be argued")
- No personal opinion or specific experience
- Perfect grammar with no stylistic choices (dashes, fragments, etc.)
- Lists where every item is exactly the same length
- Opening with a definition ("X is defined as...")
- Closing with "In conclusion" or "To sum up"

**Humanization suggestions:**
- Add one imperfect sentence (a fragment, a dash, an aside)
- Replace one hedge with a strong opinion
- Add a specific detail from the user's experience
- Break one grammatical rule intentionally
- Make the rhythm varied — not every sentence the same length

### Step 6: Optimization Suggestions

Based on all checks, generate specific improvement suggestions:

```
OPTIMIZATION SUGGESTIONS
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Priority │ Type        │ Suggestion
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
HIGH     │ Fact-check  │ Remove GPT-5 claim — not yet released
HIGH     │ Hook        │ Current hook scores 5/10 — try: "[alternative]"
MEDIUM   │ Voice       │ Replace "here's the thing" with "[alternative]"
MEDIUM   │ AI-detect   │ Paragraph 2 has perfect parallel structure — vary it
LOW      │ Platform    │ X tweet 3 could be stronger — add specific stat
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

### Step 7: Auto-Fix & Present

**For HIGH priority issues:** Auto-fix and show the change (before → after).
**For MEDIUM issues:** Suggest the fix, let user approve.
**For LOW issues:** Note them but don't block publishing.

Present the final verified version with all fixes applied:

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
✅ VERIFIED POST — Ready to Publish
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

VERIFICATION SUMMARY:
• Facts: [N]/[N] verified
• Engagement Score: [X]/50
• Platform Compliance: All passed
• Voice Consistency: Matched
• AI Detection: Clean

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
📱 LINKEDIN (final)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

[Final verified LinkedIn post — ready to copy-paste]

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
🐦 X (final)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

[Final verified X post — ready to copy-paste]

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
🧵 THREADS (final)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

[Final verified Threads post — ready to copy-paste]

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

AskUserQuestion:
- A) Approved — save as verified and ready to post
- B) Need more changes — [specify what]
- C) Run verification again after I make manual edits

### Step 8: Save Verified Post

Save to `~/.smstack/verified/`:

```json
{
  "id": "2026-03-20-ai-agents-supply-chain-verified",
  "draft_id": "2026-03-20-ai-agents-supply-chain-draft",
  "topic_id": "2026-03-20-ai-agents-supply-chain",
  "verified_at": "2026-03-20T10:30:00",
  "fact_check": {
    "total_claims": 5,
    "verified": 4,
    "partial": 1,
    "false": 0
  },
  "engagement_score": 38,
  "platform_compliance": {"linkedin": "pass", "x": "pass", "threads": "pass"},
  "voice_match": true,
  "ai_detection": "clean",
  "linkedin": {"text": "...", "first_comment_link": ""},
  "x": {"tweets": []},
  "threads": {"text": "..."},
  "status": "verified"
}
```

Update draft status to "verified". Update topic status to "drafted."

Tell the user: "Post verified and saved. Copy the text above and publish. After posting, run `/sm_calendar log` to track it."

## Important Rules

- NEVER approve a post with a FALSE factual claim — this is non-negotiable
- The engagement score is a guide, not a gate — a 25/50 post about a timely topic might outperform a 45/50 post about a stale topic
- Voice consistency matters more than engagement optimization — don't chase virality at the cost of authenticity
- AI detection is about quality, not paranoia — the goal is posts that sound HUMAN, not posts that "pass AI detectors"
- If verification finds the post needs major rework, don't patch — recommend going back to `/sm_draft` with specific guidance
- Never add facts during verification that weren't in the original research — verify what exists, don't embellish
- Preserve the user's edits from Step 6B — don't silently revert their choices
