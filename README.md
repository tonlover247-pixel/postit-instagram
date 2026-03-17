# PostIT Instagram Skill

> Voice-matched Instagram Reels scripts, Carousels, and Stories — scheduled via Postiz. Zero setup. Just talk.

A Claude Code skill that handles your entire Instagram content workflow. Reels that reach new audiences, Carousels that get saved, Stories that drive engagement — all voice-matched, all algorithm-aware, all scheduled via Postiz.

**2 API keys minimum. 90 seconds setup. Always asks format first — never assumes.**

---

## What It Does

- **Reels** — Full script with scene directions, text overlays, cover concept, caption, audio direction
- **Carousels** — 8-10 slides with visual notes (text default → Canva, or AI-generated via fal.ai)
- **Stories** — 4-5 story sequence with interactive elements (polls, questions, sliders) to amplify main posts
- **Voice Matching** — Every caption and script sounds like *you*
- **Algorithm Rules Built In** — Save CTAs, hashtag placement, cover concepts, Stories timing — all handled
- **Weekly Calendar** — Optimal 3-5 post cadence, researched and scheduled
- **Competitor Analysis** — Decode any profile, get 3 angles to outperform them
- **Analytics Reports** — Plain English insights on what's driving real reach

---

## Instagram Algorithm Rules (Baked In)

| Rule | Why |
|------|-----|
| Saves optimised on every CTA | Saves are the #1 algorithm signal on Instagram |
| No links in captions | Instagram doesn't make them clickable — always "link in bio" |
| 5-10 niche hashtags at end | Unlike X, hashtags still help on Instagram |
| Cover concept on every Reel | First frame = grid thumbnail — must look good static |
| Stories posted AFTER main post | Stories amplify reach on existing content |
| Carousels reshown to non-engagers | Instagram gives carousels a second chance automatically |
| Line breaks in captions | Dwell time on caption = algorithm signal |

---

## Requirements

- [Claude Code](https://claude.ai/code) installed
- [Postiz](https://postiz.com) account with Instagram connected (free tier works)
- [Groq](https://console.groq.com) API key (free)
- [fal.ai](https://fal.ai) key (optional — only for AI carousel slide images)

---

## Install

```bash
/skill install github:tonlover247-pixel/postit-instagram
```

Then say:
```
"Make me a Reel about why most people quit their fitness goals in January"
```

Claude asks your preferred format, then generates everything.

---

## Usage

```
"Make me a Reel about [topic]"
"Create a carousel on [topic]"
"Write my Stories for today"
"Plan my Instagram week"
"Analyse @competitor"
"How am I doing on Instagram?"
"I want my content to feel more raw and authentic"
```

---

## Format Guide

| Format | Best For | Algorithm Benefit |
|--------|---------|-------------------|
| Reels | Reaching new audiences, growth | Explore page exposure |
| Carousels | Deep value, tutorials, lists | Reshown to non-engagers (second chance) |
| Stories | Engaging existing followers | Drives traffic to main posts |

---

## Carousel Options

**Default (no extra key):**
Claude writes slide content + visual notes. Paste into [Canva Instagram Carousel template](https://www.canva.com) to design.

**With fal.ai (optional):**
Claude generates actual slide images in your aesthetic. Add fal.ai key during setup.

---

## Privacy & Security

- API keys stored locally in `config/config.json` (gitignored)
- Never sent anywhere except Postiz, Groq, and fal.ai (if enabled)
- Never commit your `config/` folder

---

## Part of the PostIT Skill Ecosystem

| Skill | Platform | Status |
|-------|----------|--------|
| [postit-tiktok](https://github.com/tonlover247-pixel/postit-tiktok) | TikTok | ✅ Live |
| [postit-x](https://github.com/tonlover247-pixel/postit-x) | X / Twitter | ✅ Live |
| [postit-linkedin](https://github.com/tonlover247-pixel/postit-linkedin) | LinkedIn | ✅ Live |
| [postit-repurpose](https://github.com/tonlover247-pixel/postit-repurpose) | All platforms | ✅ Live |
| postit-instagram | Instagram | ✅ Live |
| postit-threads | Threads | Coming |
| postit-youtube | YouTube | Coming |

---

## License

MIT-0 — do whatever you want with it.

---

Built with Claude Code. Part of the [PostIT](https://github.com/tonlover247-pixel) project ecosystem.
