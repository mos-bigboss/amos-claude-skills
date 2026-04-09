---
name: design-inspiration
description: Reference visual inspiration images when generating or modifying any design. Load and analyze images from the Design Inspiration folder to extract style, color, layout, and typography patterns — then apply that aesthetic direction (without copying) to the current design task. Trigger this skill whenever creating UI, visual assets, DM materials, posters, landing pages, or any visual output.
---

# Design Inspiration Reference Skill

This skill ensures that every design output is informed by a curated library of visual references. Before producing or modifying any design, load and analyze the relevant images from the inspiration folder and extract stylistic direction from them.

## Inspiration Library Location

```
/Users/amos/Library/CloudStorage/OneDrive-個人/Claude Code/Design Inspiration/
```

## Folder Structure Convention

Images are organized into subfolders. Use the subfolder name to understand the context and target aesthetic:

| Subfolder Pattern | Purpose |
|---|---|
| `CompanyName/` | Designs from or inspired by a specific brand (e.g., `Apple/`, `Nike/`) |
| `ProductName/` | Designs for a specific product line |
| `功能區塊/` | UI section patterns (e.g., `Hero/`, `Footer/`, `Navbar/`, `Card/`) |
| `文件別/` | Document or material type (e.g., `燈具DM/`, `型錄/`, `海報/`) |

## Workflow

### Step 1 — Identify the relevant subfolder(s)

Before designing, determine which subfolder(s) contain images most relevant to the current task:
- Building a landing page hero? → Look in `Hero/` or a matching company folder
- Designing a product DM? → Look in the matching product/document folder (e.g., `燈具DM/`)
- General UI work? → Scan root-level images and all applicable subfolders

### Step 2 — Read and analyze the images

Use the Read tool to load each image file from the relevant subfolder. For each image, analyze and extract:

- **Color palette**: Dominant colors, accent colors, background tone (light/dark/neutral)
- **Typography**: Font weight, size contrast, headline vs. body style, letter-spacing
- **Layout**: Grid structure, alignment, white space rhythm, asymmetry vs. symmetry
- **Visual hierarchy**: How attention flows — what's primary, secondary, tertiary
- **Texture & atmosphere**: Gradients, grain, overlays, photography style, illustration style
- **Mood & tone**: Luxury? Playful? Industrial? Editorial? Minimal? Maximalist?
- **Interaction patterns** (if UI screenshots): Hover states, button styles, card treatments

### Step 3 — Synthesize a style direction

Do NOT copy layouts or copy designs directly. Instead, synthesize what you observed into a **style brief**:

```
Style Brief:
- Palette: [extracted colors or described palette]
- Typography: [described approach]
- Layout rhythm: [described spacing/grid approach]
- Mood: [1–2 word direction]
- Signature element: [the one thing that ties it together]
```

### Step 4 — Apply to the current design task

Produce the design using the synthesized style brief as the guiding aesthetic. The output should:
- Feel visually related to the reference images without reproducing them
- Adapt the style to the new content and context
- Still pass the design quality checklist from your design rules

## Design Quality Checklist (always apply)

- [ ] Does not look like a default template or generic AI output
- [ ] Has intentional hover/focus/active states (for UI)
- [ ] Uses clear visual hierarchy — not uniform emphasis
- [ ] Would look believable in a real product or print piece
- [ ] Color, typography, and spacing feel coherent and intentional
- [ ] Mood matches the product/brand context

## Adding New Inspiration Images

When the user adds new images to the inspiration folder:
1. Place them in the appropriate subfolder (create a new one if needed)
2. Follow the naming convention: use descriptive names or leave original filenames
3. Suggested subfolder names:
   - By company: `Apple/`, `Muji/`, `Tesla/`
   - By function: `Hero/`, `Footer/`, `Pricing/`, `Testimonials/`
   - By product: `燈具/`, `家具/`, `電器/`
   - By document type: `DM/`, `型錄/`, `海報/`, `社群貼文/`

## Notes

- Always **mimic style, never copy content or layout directly**
- If multiple subfolders are relevant, synthesize across all of them
- When in doubt, scan the full library and pick the most contextually relevant references
- The style extracted from references should be the starting point — then push it further with your own creative judgment
