<div align="center">

<img src="docs/banner.svg" alt="Unslop — your AI-built site looks AI-built, fix that" width="100%">

# ✨ Unslop

**Your AI-built website looks AI-built. Send this repo to your AI and make it look hand-crafted.**

[![License: MIT](https://img.shields.io/badge/license-MIT-ffb454?style=flat-square)](./LICENSE)
[![PRs welcome](https://img.shields.io/badge/PRs-welcome-ff6b8a?style=flat-square)](./CONTRIBUTING.md)
[![Made for vibe coders](https://img.shields.io/badge/made_for-vibe_coders-10161f?style=flat-square)](https://github.com/byabdullahkhan/unslop)
[![Works with AI builders](https://img.shields.io/badge/works_with-Lovable_%7C_Bolt_%7C_v0_%7C_Cursor_%7C_Replit-10161f?style=flat-square)](#faq)

</div>

Unslop is a UI/UX fix kit for vibe-coded websites — sites built with Lovable, Bolt, v0, Cursor, Replit, or Claude Code that work fine but *look* generated: purple gradients, identical cards, emoji icons, everything centered, five fonts fighting. You don't need design vocabulary. Your AI does. This repo gives it the exact instructions.

**Honest scope:** Unslop fixes *design* — typography, spacing, color, hierarchy, states, copy — and removes the AI look. It does not add award-level movement: no scroll stories, no parallax, no pinned scenes. Those sites are specialist hand-craft, and no prompt kit honestly delivers them. A calm, clear, specific site that looks like a human cared is the promise — nothing more, nothing less.

---

## ⚡ How to use it — 3 steps to start

| Step | What you do |
|------|-------------|
| **1. Copy the link** | Copy this repo's URL (or copy [`AGENT-INSTRUCTIONS.md`](./AGENT-INSTRUCTIONS.md) into your project). |
| **2. Paste it to your AI** | Give it to the same AI that built your site, with the prompt below. |
| **3. It fixes & reports** | Your AI audits, fixes item by item, verifies mobile + desktop, and reports in plain language. |

**Copy-paste prompt for your AI:**

```text
Read the AGENT-INSTRUCTIONS.md file in this repository:
https://github.com/byabdullahkhan/unslop

Follow it exactly. Audit my site's UI, list everything that looks
AI-generated, then fix it item by item. Keep my brand name, logo, and
any colors I say I like. Verify every page on mobile and desktop,
and report what changed in plain language.
```

The instructions bake in ground rules: keep what the owner likes, no giant unverifiable redesign leap, no new features or broken flows, and anything your site doesn't have (no forms, no images) is marked N/A — never faked, never stopping halfway.

## The tell

Visitors can't name it, but they feel it in three seconds: "this was made by AI, nobody cared." That feeling costs trust, signups, and sales — especially when your competitor's site looks like a human sweated over it.

The usual suspects:

- 🌈 **Purple/blue gradient on everything** — the default AI palette
- 🃏 **Rows of identical cards** with emoji icons and lorem-flavored copy
- 🎯 **Everything centered**, same size, same weight — no hierarchy, eye doesn't know where to land
- 🔤 **Random type sizes** — 17px here, 23px there, headings that don't form a scale
- 📏 **Spacing by vibes** — cramped here, cavernous there, nothing on a system
- 🖱️ **Buttons with no states** — no hover, no focus ring, no disabled look; forms that punish instead of guide
- 📱 **Desktop-first** — mobile is a squeezed afterthought with tiny tap targets
- 🤖 **Copy that sounds like a brochure robot** — "Unlock the power of seamless solutions"

## Before / after (the idea)

<img src="docs/before-after.png" alt="Before: purple gradient, centered, emoji cards. After: Apple-clean, white, one accent, real dashboard." width="100%">

| ❌ Before | ✅ After |
|-----------|---------|
| Purple gradient hero | Warm off-white, one deep accent |
| "Unlock Seamless Solutions 🚀" | "Restaurant websites that take orders" |
| 3 identical emoji cards | Varied layout, real photos, specific details |
| Everything centered | Left-aligned, one clear first read |
| Buttons: one flat state | Hover / focus / loading / disabled |
| Mobile: squeezed desktop | Mobile-first, 44px tap targets |

Worked examples in [`examples/`](./examples/), including drop-in design tokens. The design principles behind the fixes — distilled from studying the world's best sites, design only, no movement claims — are in [`docs/design-principles.md`](docs/design-principles.md).

## What gets fixed

| # | Fix | In plain words | Guide |
|---|-----|----------------|-------|
| 1 | Typography scale | A small set of text sizes that belong together | [docs/01-typography.md](docs/01-typography.md) |
| 2 | Spacing system | One ruler for every gap and margin | [docs/02-spacing.md](docs/02-spacing.md) |
| 3 | Color discipline | Neutrals do the work, one accent does the talking | [docs/03-color.md](docs/03-color.md) |
| 4 | Kill the AI look | Gradients, emoji icons, identical cards, center-everything | [docs/04-kill-the-ai-look.md](docs/04-kill-the-ai-look.md) |
| 5 | Hierarchy & layout | One obvious first thing per screen | [docs/05-hierarchy-layout.md](docs/05-hierarchy-layout.md) |
| 6 | Buttons & interactive states | Hover, focus, active, disabled, loading | [docs/06-buttons-states.md](docs/06-buttons-states.md) |
| 7 | Forms | Labels, errors, and help that actually help | [docs/07-forms.md](docs/07-forms.md) |
| 8 | Empty / loading / error states | The screens AI forgets to design | [docs/08-states.md](docs/08-states.md) |
| 9 | Mobile-first responsive | Designed for the phone, enhanced for desktop | [docs/09-responsive.md](docs/09-responsive.md) |
| 10 | Accessibility basics | Contrast, focus, tap targets, alt text | [docs/10-accessibility.md](docs/10-accessibility.md) |
| 11 | Light motion only | Quick UI feedback; decorative animation removed | [docs/11-motion.md](docs/11-motion.md) |
| 12 | Images & icons | Real imagery, one icon family, no emoji UI | [docs/12-images-icons.md](docs/12-images-icons.md) |
| 13 | Human copy | Words a person would actually say | [docs/13-copy.md](docs/13-copy.md) |

## The checklist

[`CHECKLIST.md`](./CHECKLIST.md) — every fix as a tick-box your AI must verify page by page, mobile and desktop, before it may call the job done. Every line ends as ✅ Verified, ✅ Already good, ⏭️ Not applicable, or ⚠️ Needs your action.

## Ground rules baked into the instructions

- **Keep what the owner likes.** Brand, logo, and chosen colors stay unless the owner says otherwise.
- **Item by item, verified.** No giant unverifiable redesign leap.
- **No new features, no broken flows.** This is a polish pass, not a rewrite.
- **Skip what doesn't exist.** No forms? That section is marked N/A, not faked.
- **Identity, not costume.** The look is derived from your business, never copied from a famous site — two businesses in the same trade must not come out looking the same.

## FAQ

**Does it work with Lovable / Bolt / v0 / Cursor / Replit / Claude Code?**
Yes. It's plain instructions your AI reads and follows — no install, no plugin, no account. If your AI can read a link or a file in your project, it can use this.

**What if my AI can't open the link?**
Copy [`AGENT-INSTRUCTIONS.md`](./AGENT-INSTRUCTIONS.md) into your project (or paste its contents into the chat) and tell your AI to follow that file. The link is just the convenient route — the instructions themselves are what matter, and they work the same pasted in.

**Will it redesign my whole site and break things?**
No. It audits first, fixes item by item, keeps your brand and the colors you like, and verifies mobile and desktop after each change. Commit or back up first anyway — good practice before any visual overhaul.

**Is it free?**
Yes, MIT licensed. Personal and commercial projects both fine.

**I like my purple gradient. Will it remove it?**
Only if it's doing the generic-AI-look job. Tell your AI which colors you like and the instructions require keeping them — the fix is discipline (one accent, real neutrals), not a forced rebrand.

**Will this make my site win design awards?**
No. Award sites are built by specialist teams with Webflow, Three.js, and GSAP over weeks — this kit will not pretend otherwise. It removes the tells that make visitors think "AI made this, nobody cared" and replaces vibes-based spacing/type/color with a system. That alone puts you ahead of most AI-built sites.

**Will it add scroll animations and movement?**
No — deliberately. Light UI feedback only (hover, expand/collapse, quick entrances), and decorative animation gets removed, not added. Movement done badly is itself an AI tell.

## Sister repo

Looks hand-crafted now? Make sure it's not wide open: **[🛡️ Vibe Shield](https://github.com/byabdullahkhan/vibe-shield)** — the security fix kit for vibe-coded websites.

## Contributing

Spotted a new AI-design tell, or a fix that works across stacks? Open an issue: the tell, a screenshot description, and the fix in plain language. See [CONTRIBUTING.md](./CONTRIBUTING.md).

## License

MIT. See [LICENSE](./LICENSE).
