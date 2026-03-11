---
name: aesthetic-profile
description: >
  Build an AESTHETICS.md file through a 100-question interview about visual taste.
  Covers color, typography, composition, photography, mood, UI, illustration, brand identity,
  cultural references, and anti-patterns. Outputs a structured aesthetic profile
  usable as a design reference for AI agents, image generation, and UI work.
  Use when: "/aesthetic", "/aesthetics", "/taste", "aesthetic profile", "design taste",
  "visual identity", "build aesthetics", "미감", "취향 프로파일"
---

# Aesthetic Profile Builder

100-question interview → structured AESTHETICS.md file that codifies visual taste.

## Flow

### Step 1: Setup

Determine target:
- **For a person/user**: Ask them directly via Elicitation
- **For an AI character**: Answer based on character personality files
- **For a brand/project**: Answer based on existing brand assets

Determine output path (default: `./AESTHETICS.md` in current project, or `~/.claude/AESTHETICS.md` for personal).

### Step 2: Interview

Read [references/questions.md](references/questions.md) for the full 100 questions.

Ask in **10 batches of 10 questions** (one category per batch) via Elicitation:

1. Color (색) — Q1-10
2. Typography (글꼴) — Q11-20
3. Composition & Layout (구도) — Q21-30
4. Photography & Image (사진) — Q31-40
5. Mood & Atmosphere (분위기) — Q41-50
6. UI & Digital Design (디지털) — Q51-60
7. Illustration & Graphics (일러스트) — Q61-70
8. Brand & Identity (브랜드) — Q71-80
9. Cultural References (레퍼런스) — Q81-90
10. Anti-Aesthetic (금지 목록) — Q91-100

**For each batch**:
- Show the category name
- Present 10 questions with multiple-choice options
- Allow free text for open questions
- After answers, briefly summarize before moving to next category

**Pacing**: Respect user energy. If they want to skip a category, mark it as "TBD" and move on. If they want to stop early, generate from what's been answered.

### Step 3: Generate AESTHETICS.md

Compile answers into a structured file:

```markdown
# AESTHETICS.md

> [One-sentence aesthetic summary from Q50 + Q100]

## Color Palette
- **Base**: [from Q3, Q7, Q8]
- **Accent**: [from Q10]
- **Temperature**: [from Q1]
- **Saturation**: [from Q2]
- **Banned colors**: [from Q4]
- **Palette name**: [from Q5]

## Typography
- **Primary**: [from Q16]
- **Heading style**: [from Q11, Q13, Q14]
- **Body style**: [from Q11, Q12, Q20]
- **Banned fonts**: [from Q15]
- **Size philosophy**: [from Q19]

## Composition
- **Symmetry**: [from Q21]
- **Whitespace**: [from Q22]
- **Grid**: [from Q23]
- **Density**: [from Q24]
- **Corners**: [from Q25]
- **Shadows**: [from Q27]

## Photography
- **Mood**: [from Q31]
- **Film/digital**: [from Q32]
- **Processing**: [from Q37]
- **Texture**: [from Q40]
- **Banned clichés**: [from Q38]
- **References**: [from Q39]

## Mood & Atmosphere
- **Emotional tone**: [from Q41]
- **Time of day**: [from Q42]
- **Season**: [from Q43]
- **Environment**: [from Q44]
- **One word**: [from Q50]

## UI Patterns
- **Density**: [from Q51]
- **Icons**: [from Q52]
- **Buttons**: [from Q53]
- **Dark mode**: [from Q59]
- **Banned patterns**: [from Q60]

## Illustration
- **Style**: [from Q61]
- **Data viz**: [from Q63]
- **Decorative elements**: [from Q67]

## Brand Identity
- **Personality**: [from Q71]
- **Formality**: [from Q72]
- **Min/Max**: [from Q73]
- **Era**: [from Q74]
- **Material metaphor**: [from Q80]

## References
- **Film/TV**: [from Q81]
- **Music**: [from Q82]
- **Architecture**: [from Q83]
- **Art movement**: [from Q85]
- **Admired brands**: [from Q78]

## Banned (Never Do This)
- [from Q91-100, compiled as bullet list]
```

### Step 4: Review & Refine

Show the generated AESTHETICS.md to the user. Offer:
- Edit specific sections
- Add examples or reference images
- Tighten or loosen constraints
- Generate a "quick reference" one-liner for each category

### Step 5: Save

Write the file to the agreed path. If the project has a CLAUDE.md or similar, offer to add an index reference.

## Quick Mode

If the user wants a faster version, ask only the **starred essentials** (20 questions):
Q1, Q4, Q5, Q10, Q11, Q15, Q16, Q21, Q25, Q31, Q38, Q39, Q41, Q50, Q60, Q71, Q73, Q78, Q85, Q100

## For AI Characters

When building an aesthetic profile for an AI character (not a human user), skip the Elicitation step. Instead:
1. Read the character's personality/identity files
2. Answer all 100 questions based on the character's traits
3. Generate AESTHETICS.md directly
4. Present to user for review

This is how an agent develops its own visual taste — by making implicit preferences explicit.
