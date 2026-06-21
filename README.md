# caveman-cowork-skill

A persistent output-compression mode for Claude (Cowork + Claude Code). Two intensity levels. Strips filler from how Claude *talks* without touching how Claude *writes*.

---

## Why I built this

I'm not a developer. I use Claude through Cowork for writing, thinking, and document work — strategy papers, emails, research, daily notes.

The back-and-forth adds up. Every "Here's what I'll do next", "It's worth noting that", "Let me know if you have any questions" costs tokens without adding anything. I wanted that gone. But I didn't want a terse version of the email I was about to send.

So the rule became: compress how Claude talks *to me*, not how it writes *for me*. That distinction is what this skill is.

Inspired by [amanattar/caveman-claude-skill](https://github.com/amanattar/caveman-claude-skill) — the original. This rethinks it for non-developer users.

---

## The key insight

Caveman is how Claude **talks** — not how Claude **writes**.

Emails, memos, slide copy, reports — any artifact that's the actual deliverable stays in full, normal prose. Caveman only applies to Claude's conversational output *about* the work. This is the thing most compression skills get wrong.

---

## Three states

| Mode | What changes | Savings vs. off |
|------|-------------|----------------|
| Off | Normal Claude | — |
| Lite | Filler gone, grammar intact, full sentence rhythm | ~37% |
| Ultra | Fragments OK, bullets by default, arrows for causality, your abbreviations | ~71% |

---

## Activation

```
caveman on       → lite mode (default)
caveman lite     → lite mode explicitly
caveman ultra    → ultra mode
caveman off      → back to normal
```

Switch levels mid-session at any time. Mode persists until explicitly turned off.

---

## Off → Lite → Ultra (real example)

**Off:**
> "The caching layer checks Redis first, and if the key isn't found, it falls back to the database and writes the result back to Redis before returning."

**Lite:**
> "The caching layer checks Redis first. On a miss, it falls back to the database and writes the result back to Redis before returning."

**Ultra:**
> "Cache miss → DB fallback → write-through to Redis → return."

---

## Personal abbreviations (optional)

Ultra mode is more useful when Claude knows your shorthand. Create a `_System/Glossary.md` file in your workspace to define your own abbreviation set — the skill reads it automatically when ultra activates.

Example format:

```markdown
| Abbreviation | Full term |
|-------------|-----------|
| DB | Database |
| API | Application Programming Interface |
| req | Request |
| res | Response |
```

Without a glossary, ultra abbreviates naturally and avoids anything ambiguous.

---

## How it differs from the original caveman skill

| Feature | [amanattar/caveman-claude-skill](https://github.com/amanattar/caveman-claude-skill) | This skill |
|---------|------|------|
| Intensity levels | lite / full / ultra / wenyan variants | lite / ultra (cleaner split) |
| Grammar in lite | Dropped in "full" | Always preserved |
| Deliverable protection | Not specified | Yes — emails/docs never compressed |
| Personal glossary support | No | Yes (optional `_System/Glossary.md`) |
| Developer-specific defaults | Yes (DB/auth/fn/req/res) | No — bring your own shorthand |
| Target user | Developers | Anyone using Cowork or Claude Code |

---

## Installation

### Cowork
1. Download `SKILL.md`
2. Go to Settings → Skills in the Cowork app
3. Upload `SKILL.md`

### Claude Code
Drop `SKILL.md` into your `.claude/skills/caveman/` folder.

### Optional: personal glossary
Create `_System/Glossary.md` in your workspace with your abbreviation set. Ultra mode reads it at activation.

---

## Recommended: set lite as your default

Add this to your project instructions or CLAUDE.md:

```
Default output register: caveman lite (filler gone, grammar intact).
```

This makes lite the baseline for all sessions without having to activate it each time.

---

## License

MIT
