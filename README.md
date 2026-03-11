# aesthetic-profile

A [Claude Code](https://docs.anthropic.com/en/docs/claude-code) skill that builds an `AESTHETICS.md` file through a 100-question interview about visual taste.

AI agents lack inherent aesthetic sense — they converge on training data averages (the "AI slop" problem). This skill makes visual preferences explicit and machine-readable, turning vague taste into actionable design constraints.

## Install

```
claude install-skill https://github.com/80x24/aesthetic-profile
```

## Usage

Trigger with `/aesthetic`, `/taste`, or "build my aesthetic profile".

### What it does

100 questions across 10 categories, asked in batches via interactive prompts:

1. **Color** — palette, temperature, saturation, banned colors
2. **Typography** — fonts, weight, spacing, banned fonts
3. **Composition** — symmetry, whitespace, grid, corners, shadows
4. **Photography** — mood, film/digital, processing, references
5. **Mood & Atmosphere** — tone, time of day, season, one-word essence
6. **UI & Digital** — density, icons, buttons, dark mode, banned patterns
7. **Illustration** — style, data viz, decorative elements
8. **Brand & Identity** — personality, formality, era, material metaphor
9. **Cultural References** — film, music, architecture, art movement
10. **Anti-Aesthetic** — banned trends, clichés, instant rejections

### Output

A structured `AESTHETICS.md` with:
- Explicit preferences per category
- Banned patterns ("never do this")
- Cultural references and inspirations
- One-word aesthetic summary

### Quick Mode

20 essential questions for a fast profile. Use when time is limited.

### For AI Characters

The skill can also self-profile — an AI agent answers the 100 questions based on its own personality files, making implicit preferences explicit.

## Structure

```
aesthetic-profile/
├── SKILL.md                     # Workflow + output template
└── references/questions.md      # 100 questions with choices
```

## License

MIT
