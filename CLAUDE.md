# smstack — Social Media Stack

## What is this?
A Claude Code skill system for professional social media brand building. Functions as a personal media agency — brand discovery, topic research, content generation, fact-checking, content calendar management, and cross-platform adaptation.

## Skills
- `/sm_discover` — Brand discovery & persona builder (run first)
- `/sm_research` — Topic research & trend hunting
- `/sm_draft` — Post generation with dynamic personality engine
- `/sm_verify` — Fact-checking & engagement optimization
- `/sm_calendar` — Content calendar & streak tracking
- `/sm_repurpose` — Cross-platform content adaptation

## Architecture
- Each skill is a directory with a `SKILL.md` file
- Shared references in `references/` (viral patterns, post formats, platform specs)
- Utility scripts in `bin/` (config management)
- All persistent state in `~/.smstack/`
- Skills are registered as symlinks in `~/.claude/skills/smstack/` via `setup`

## Workflow
1. `/sm_discover` → one-time brand profile setup
2. `/sm_research` → find topics (daily or weekly batch)
3. `/sm_draft` → generate posts (daily)
4. `/sm_verify` → fact-check & optimize (before publishing)
5. `/sm_calendar log` → track published posts
6. `/sm_repurpose` → adapt for other platforms

## Key Design Decisions
- Profile-driven: All content generation uses the persona profile from `/sm_discover`
- Fact-first: `/sm_verify` blocks publishing of posts with false claims
- Platform-native: Each platform gets a genuine rewrite, not copy-paste
- Voice-calibrated: Dynamic archetype blend (Builder/Strategist/Educator/Insider) shifts based on topic type
- Persistent state: Topics, drafts, verified posts, and posting history are all tracked in `~/.smstack/`

## Platforms Supported
- LinkedIn (primary — long-form thought leadership)
- X / Twitter (threads and punchy insights)
- Threads (casual, conversational, community)
