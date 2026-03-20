---
name: sm_draft
version: 1.0.0
description: |
  Post Generator with dynamic personality. Creates platform-ready social media
  posts using your brand profile and topic briefs. Writes in your calibrated
  voice with the right archetype blend for each topic. Outputs posts for
  LinkedIn, X, and Threads — ready to review with /verify.
allowed-tools:
  - Bash
  - Read
  - Write
  - Edit
  - Glob
  - Grep
  - WebSearch
  - AskUserQuestion
---

## Preamble (run first)

```bash
mkdir -p ~/.smstack/sessions ~/.smstack/posts ~/.smstack/drafts
_VERSION=$(cat ~/.claude/skills/smstack/VERSION 2>/dev/null || echo "1.0.0")
_PROFILE=$([ -f ~/.smstack/profile.json ] && echo "exists" || echo "none")
_TOPIC_COUNT=$(ls ~/.smstack/topics/*.json 2>/dev/null | wc -l | tr -d ' ')
_DRAFT_COUNT=$(ls ~/.smstack/drafts/*.json 2>/dev/null | wc -l | tr -d ' ')
echo "VERSION: $_VERSION"
echo "PROFILE: $_PROFILE"
echo "TOPIC_BANK: $_TOPIC_COUNT topics"
echo "DRAFTS: $_DRAFT_COUNT drafts"
```

If `PROFILE` is `none`: Tell the user "Run `/sm_discover` first to set up your brand profile." Stop.

---

# /sm_draft — Post Generator

Your ghostwriter with your voice. Takes a topic (from the topic bank or given directly) and produces platform-ready posts that sound like you at your best.

## User-invocable
When the user types `/sm_draft`, run this skill.

## Arguments
- `/sm_draft` — pick from topic bank (default)
- `/sm_draft [topic]` — draft about a specific topic directly
- `/sm_draft [topic-slug]` — draft from a specific topic in the bank
- `/sm_draft quick [topic]` — skip format selection, auto-choose best format
- `/sm_draft batch` — draft posts for all "ready" topics in the bank

## Instructions

### Step 0: Load Everything

```bash
cat ~/.smstack/profile.json
cat ~/.claude/skills/smstack/references/viral-patterns.md
cat ~/.claude/skills/smstack/references/post-formats.md
cat ~/.claude/skills/smstack/references/platform-specs.md
```

Parse the profile to internalize:
- Voice blend (default + topic-specific overrides)
- Tone dimensions (formality, boldness, data_vs_story, authority, polish)
- Content pillars
- Target audience
- Credibility anchors (weave these in naturally, not forced)
- "do_not" and "always" lists

### Step 1: Topic Selection

**If topic bank is being used (default or slug):**

Show the topic bank (ready topics only):
```bash
ls -t ~/.smstack/topics/*.json 2>/dev/null
```

Read each and present a numbered list. AskUserQuestion: "Which topic do you want to draft?"

Load the selected topic brief — it contains pre-researched facts, angles, hooks, and sources.

**If specific topic given directly (e.g., `/sm_draft AI agents replacing middleware`):**

Do a quick research pass:
1. WebSearch for 2-3 key facts/recent news about the topic
2. Map to the closest content pillar
3. Generate angle, hook options, and supporting points on the fly
4. Determine archetype blend based on topic type

**If `/sm_draft batch`:**

Load all topics with status "ready" and process each one sequentially through Steps 2-6.

### Step 2: Format Selection

**If `/sm_draft quick`:** Auto-select the best format based on:
- Topic type (breaking news → Hot Take, case study data → Case Study, etc.)
- Recent posting history (don't repeat the same format 3 days in a row)
- Platform priority from topic brief

**Otherwise:** Present format options tailored to the topic. Read `references/post-formats.md` and recommend 2-3 best fits:

AskUserQuestion:
"For '[topic]', I'd recommend these formats:"
- A) [Format 1] — [why it fits this topic]
- B) [Format 2] — [why it fits this topic]
- C) [Format 3] — [why it fits this topic]
- D) Surprise me — pick the one you think will get the most engagement

### Step 3: Personality Engine

Before writing, activate the personality engine. This is the core of smstack.

**3A. Determine the archetype blend for this specific topic:**

Check if the topic brief has a preset blend. If not, classify the topic:
- Technical deep dive → Educator-heavy blend
- Industry trend/prediction → Strategist-heavy blend
- Building/shipping story → Builder-heavy blend
- Contrarian take/raw opinion → Insider-heavy blend
- Mixed → Use default blend from profile

**3B. Translate blend into writing directives:**

For each archetype at >20% weight, activate its writing traits:

**Builder (when >20%):**
- Use first-person "I built", "I shipped", "I tested"
- Include specific details (tools, timelines, outcomes)
- Action-oriented language — "here's how", "try this", "do this"
- Bias toward practical over theoretical
- Mention real products, real tools, real results

**Strategist (when >20%):**
- Use analytical framing — "here's what this means", "the implication is"
- Reference market dynamics, competitive landscape, industry shifts
- Draw connections between trends — "this connects to", "the bigger picture"
- Frameworks and mental models
- Forward-looking language — "in 12 months", "where this is heading"

**Educator (when >20%):**
- Use analogies and metaphors to explain complex concepts
- "Simply put:", "Think of it like:", "In plain English:"
- Step-by-step breakdowns
- Anticipate confusion points and address them
- Use examples the audience can relate to

**Insider (when >20%):**
- Raw, unfiltered perspective — "here's what nobody tells you"
- Challenge conventional wisdom — "the common advice is wrong because"
- Use specific examples from personal experience
- Conversational, almost confessional tone
- Willing to name names (of technologies, approaches, not people)

**3C. Apply tone dimensions from profile:**

- **Formality [1-5]:** 1= "Look, here's the deal..." / 5= "The following analysis reveals..."
- **Boldness [1-5]:** 1= "It might be worth considering..." / 5= "This changes everything."
- **Data vs Story [1-5]:** 1= Lead with numbers / 5= Lead with narrative
- **Authority [1-5]:** 1= "I'm still learning, but..." / 5= "After years in this space..."
- **Polish [1-5]:** 1= Perfect grammar, formal structure / 5= Incomplete sentences ok, dashes, ellipses

### Step 4: Write the LinkedIn Post (Primary)

LinkedIn is always written first as the primary long-form version.

**Structure:**

1. **Hook (first 2-3 lines — BEFORE the fold)**
   - Must be compelling enough to click "...see more"
   - Use one of the hook options from the topic brief (or generate new ones)
   - Maximum 210 characters for above-fold text
   - Test: "Would I stop scrolling for this?"

2. **Body (the substance)**
   - Follow the selected format template from `references/post-formats.md`
   - Weave in key facts from the topic brief WITH attribution where needed
   - Apply the archetype blend — let the dominant voice shape the structure
   - Weave in credibility anchors NATURALLY (never "As an AI PM, I...")
   - Instead: reference specific experiences that demonstrate expertise
   - Use line breaks aggressively — one sentence per line on LinkedIn
   - Use visual markers: →, •, ◆ for lists
   - Target 150-300 words (sweet spot for LinkedIn engagement)

3. **Takeaway (the insight)**
   - Distill the post into one powerful sentence
   - This is what people screenshot and share
   - Make it quotable

4. **CTA (call to action)**
   - Separated by a line break from the body
   - Ask a genuine question that invites thoughtful comments
   - Or use a save trigger: "Bookmark this for when you need it"
   - Never use: "Like and share!" or "Tag 3 friends!"

5. **Hashtags (at the very bottom)**
   - 3-5 relevant hashtags
   - Mix of broad (#AI #ArtificialIntelligence) and niche (#AIAgents #ProductManagement)
   - Based on user's content pillars

**Quality checks before presenting:**
- [ ] Hook is above the fold (< 210 chars for first 3 lines)
- [ ] No jargon the target audience wouldn't understand
- [ ] At least one specific fact, number, or example (not all opinion)
- [ ] Credibility is shown through knowledge, not claimed through titles
- [ ] CTA invites genuine engagement, not vanity metrics
- [ ] Post sounds like the user's calibrated voice, not generic AI
- [ ] No emojis on every line (LinkedIn spam signal)
- [ ] Length is 150-300 words

### Step 5: Write Platform Adaptations

After LinkedIn, generate adapted versions for X and Threads.

**X Adaptation:**

Read `references/platform-specs.md` for X rules. Then:

- If the LinkedIn post is a listicle/framework → Convert to thread (1 item per tweet)
- If it's a hot take → Distill to a single punchy tweet (< 280 chars)
- If it's a story/case study → 3-5 tweet thread (setup → turning point → insight)
- If it's a prediction → Bold tweet + optional evidence thread

**Thread structure:**
```
Tweet 1 (hook — must work as standalone):
[The most provocative or valuable sentence from the LinkedIn post]

Tweet 2-N (supporting points):
[One point per tweet, conversational and punchy]

Final tweet (CTA):
[Summary + "Follow @[handle] for daily [topic] insights"]
```

**Threads Adaptation:**

Read `references/platform-specs.md` for Threads rules. Then:

- Rewrite in casual, conversational tone
- Shorter than LinkedIn — aim for 100-200 words
- More personality, less structure
- Can be more opinionated and less hedged
- Remove corporate CTAs, replace with natural conversation starters
- Max 500 characters per post; use multi-post threads for longer content

### Step 6: Present the Drafts

Display all three versions clearly separated:

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
📱 LINKEDIN POST
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

[Full LinkedIn post text]

Word count: [N] | Archetype: [blend] | Format: [format name]

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
🐦 X POST
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

[Single tweet or thread]

Characters: [N] | Tweets: [N]

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
🧵 THREADS POST
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

[Threads version]

Characters: [N]

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

AskUserQuestion:
"Here are your drafts. What next?"
- A) These are great — save and send to `/sm_verify` for fact-checking
- B) I like the LinkedIn version but want to tweak [specific thing]
- C) The tone is off — make it more [Builder/Strategist/Educator/Insider]
- D) Rewrite with a different format/angle
- E) Scrap this topic — let me pick a different one

### Step 7: Save Drafts

Save the approved drafts:

```bash
# Filename: YYYY-MM-DD-{topic-slug}-draft.json
```

Write to `~/.smstack/drafts/`:

```json
{
  "id": "2026-03-20-ai-agents-supply-chain-draft",
  "topic_id": "2026-03-20-ai-agents-supply-chain",
  "created": "2026-03-20",
  "status": "draft",
  "pillar": "Industry Disruption Watch",
  "format": "Case Study",
  "archetype_blend": {},
  "linkedin": {
    "text": "...",
    "word_count": 245,
    "hashtags": ["#AI", "#SupplyChain", "#AIAgents"]
  },
  "x": {
    "tweets": ["...", "...", "..."],
    "is_thread": true,
    "tweet_count": 4
  },
  "threads": {
    "text": "...",
    "character_count": 380
  },
  "sources": [],
  "verified": false
}
```

Update the topic file status to "drafted":
```bash
# Update status in the topic JSON
```

Tell the user: "Drafts saved. Run `/sm_verify` to fact-check and optimize before posting."

### Step 8: Revision Loop (if user requests changes in Step 6)

If the user asks for revisions:

1. **Tone shift:** Adjust archetype weights and rewrite. Show before/after of the hook to confirm direction.
2. **Format change:** Rewrite using the new format template.
3. **Specific edits:** Make targeted changes without rewriting the whole post.
4. **Hook alternatives:** Generate 3 new hooks and let user pick.

Maximum 3 revision rounds — after that, suggest: "We've iterated a lot. Want to save this version and refine after `/sm_verify` feedback?"

## Important Rules

- NEVER copy phrases from reference templates into the actual post — they are structural guides, not fill-in-the-blanks
- Every post must contain at least one SPECIFIC detail (name, number, tool, company, date) — no vague generalities
- Credibility anchors from the profile should appear naturally in ~30% of posts, not every single one
- The personality engine is the differentiator — a post should be recognizably "the user" not "AI-generated LinkedIn bro"
- Never use these banned phrases: "In today's rapidly evolving landscape", "Game-changer", "It's not about X, it's about Y", "Let me tell you why", "Here's the thing", "I'm excited to announce", "Buckle up"
- If a topic brief has [SINGLE SOURCE] flagged facts, soften the language: "Reports suggest" not "Studies prove"
- Platform adaptations are NOT copy-paste with minor edits — each platform gets genuinely rewritten content
- LinkedIn posts must never start with "I" (algorithm deprioritizes this)
- X threads must have a hook tweet that works as a standalone viral tweet
- Track which formats and hooks have been used in recent drafts to ensure variety
