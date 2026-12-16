# Slide conventions — INTL-I103

House style for every RevealJS deck in `slides/`. **Claude: read this before editing any deck.** It exists so sixteen lectures feel like one course, and so my hand edits survive.

---

## 0. Rule zero — never overwrite my edits

I edit these files directly, constantly, and my values are deliberate. Assume any file on disk is newer than anything you have.

**Before touching a deck, re-read the file from disk.** Not a copy from earlier in the conversation, not a copy from a previous turn — the current file. Then make a **surgical edit**: replace only the specific block being changed, and write back a file that is otherwise byte-identical.

Never do any of these:

- Write a cached or reconstructed copy of a file back over mine
- "Restore" a value to a previous default because a slide looks unbalanced to you
- Rephrase my wording while editing something adjacent to it
- Normalize font sizes, image heights, column widths, or spacing across slides for consistency

If a number of mine looks wrong to you, **say so and leave it alone.** Flagging is welcome; silent correction is not. This has gone wrong before: figure heights I had raised were reset to smaller defaults because the whole file got rewritten from a stale copy.

Typos in my prose: point them out, don't fix them silently.

---

## 1. Figures — bigger than you think

The single most common mistake is timid sizing. On a projector at the back of a 60-person room, a figure that looks generous on a laptop is too small.

**Always size by height, never by width percentage.** `width="100%"` combined with the theme's `img { max-height: 70vh }` rule distorts the aspect ratio — the image renders wide and squashed. Use the `.fig` class, which sets `max-height: none; width: auto`:

```markdown
![](img/day01/chart.png){.fig height="640px" fig-alt="…"}
```

**Working heights** (slide canvas is 1600×900):

| Use | Height |
|---|---|
| A figure that is the point of the slide | **600–750px** |
| A figure beside a text column | **440–740px** |
| Supporting or decorative image, meme, photo row | **260–380px** |

Start at the top of the range and come down only if it genuinely collides with the heading or the caption. When in doubt, go bigger.

**Never shrink an existing height.** If a figure won't fit, cut text or trim the bullet list instead.

---

## 2. Layout

**Two columns: use an inline-style flex row.** Do *not* add custom classes to Quarto's `.columns` / `.column` divs — that breaks the layout and the columns stack vertically.

```markdown
::: {style="display:flex; flex-direction:row; align-items:center; gap:3rem; min-height:640px;"}

::: {style="flex:0 0 33%;"}
terse bullets here
:::

::: {style="flex:1; text-align:center;"}
![](img/day01/chart.png){.fig height="740px" fig-alt="…"}

[Source: …]{.cite}
:::

:::
```

- Figures go **in a column beside the text**, or centered with a short line underneath — never stacked awkwardly above a wall of prose.
- **Narrow the text column and let it wrap** to give the figure more room. Terse bullets beside a big figure, not the reverse.
- A figure that is the whole point of a slide goes in a `.fig-slide` wrapper, which centers it vertically and horizontally.
- `align-items: center` on the flex row is what vertically centers the columns against each other. Keep it.

---

## 3. Type

- **Bump body text on sparse slides.** If a slide has only a few lines, add `font-size: 1.2em`–`1.3em` on a wrapper div. Text that leaves the bottom third of the slide empty is a defect, not a clean look.
- Use `justify-content: space-evenly` on a `min-height` flex column to distribute a handful of short paragraphs down the slide.
- Headings, dividers, and the `.plan-table` are set in `custom.scss`. Don't override them per-slide.

---

## 4. Structure

- Every deck opens with a **Today's Plan** slide: a `.plan-table` listing the day's sections with plain-language "what we'll cover" descriptions.
- Most decks carry a **Big Question** callout above that table, framing the day's intellectual stakes. **Week 1 is the exception** — it's the course overview and has no Big Question. Don't add one.
- **Section titles in the plan must match the section-divider slides exactly.** The plan is a memory anchor for when students hit each divider.
- Section dividers are `# Title {background-color="#990000"}`.
- Sources go under the figure as `[Source: …]{.cite}`.

---

## 5. Terminology

- "Course logistics," not "how the course works"
- "Assessment," not "grading" or "how you're graded"
- Case write-ups: **handwritten, in class, no laptops or phones, no AI**
- **No rubrics** are distributed for case write-ups — never promise one

---

## 6. Editing checklist

Before handing a deck back:

1. Re-read the file from disk first — is my version newer than yours?
2. Did you change anything you weren't asked to change? Put it back.
3. Every image sized with `.fig` + `height`, no `width="…%"`
4. Every two-column block is an inline-style flex row
5. Div nesting balances (`:::` opens == closes)
6. Every referenced image exists in `slides/img/dayNN/`
7. Section titles still match the Today's Plan table

Quarto isn't available in Claude's cloud environment, so a render is always my check, not its. Claude should say what it verified and what it couldn't.

---

## 7. Deck size and rhetoric (added 2026-08-29)

- **12–15 content slides, hard cap.** Content slides exclude the title slide, the Today's Plan / overview slide, section-divider slides, and the concluding slide. If the material doesn't fit, cut material — don't shrink type.
- **Every deck ends with a concluding slide** that (a) summarizes the day's main findings and (b) points to questions or topics for next time. This is required, not optional.
- **Visuals first.** People learn concepts better from visuals that encode spatial relationships than from reading text. Prefer an empirical figure (real data, sourced) over a stylized graphic, and a stylized graphic over bullets. A wall of text is a defect.
- **Slides are core material, not a lecture script.** They carry what students need to know; Sarah's delivery supplies the connective tissue, examples, and elaboration. Keep wording sparse and econ-oriented.
- **Intuition before vocabulary.** Open a topic with a puzzle, example, or figure; define terms after students have a reason to care. Never open a section with a vocabulary lesson.
- **Empirical anchoring.** Where a claim rests on evidence, name the finding (and the study, in compact cite form) rather than asserting the conclusion.
- **In-class activities (writing prompts, discussions) are announced on the Today's Plan slide, not given their own slides.**

### Progressive disclosure in tables

To reveal a table row by row (so students aren't hit with the whole thing at once), write the table as **raw HTML** and put `class="fragment"` on each `<tr>` after the first:

```html
<table>
<thead><tr><th>Term</th><th>What it means</th></tr></thead>
<tbody>
<tr><td>first row — visible immediately</td><td>…</td></tr>
<tr class="fragment"><td>appears on click</td><td>…</td></tr>
<tr class="fragment"><td>appears on next click</td><td>…</td></tr>
</tbody>
</table>
```

Markdown pipe-tables can't do this — the switch to HTML is what buys the row-level control. The theme's `.reveal table` styling applies to raw HTML tables too; use `<strong>`/`<em>` instead of `**`/`*` inside cells. Works the same on any element (list items via `::: {.fragment}`, images, callouts).

---

## 8. Lessons from the Day 10 rebuild (added 2026-09-25)

Day 10 (`day10-isds.qmd`) is the reference deck — Sarah: "so much better than anything you've produced before." Carry these forward.

### Analytic progression

- Build each deck as an argument, the way Day 8 runs: **definitions → what function does it serve? → if it's harmful, why does it persist (the puzzle) → what explains it / what can be done.** Day 10: case debrief → why there are no global rules (puzzle) → how firms manage the risk anyway → consequences and controversy.
- Lead each section with the big concept and the key figure, diagram, or empirical result; bullets are annotation, not the content.
- End each section with the question the next section answers — a bridge ("Siemens was disciplined by national law, not an international regulator. Why isn't there one?"). This is different from teasing later content ("as we'll see Wednesday…"), which is never used.
- Case debriefs: lay out the evidence (e.g., a timeline of what changed when), then pose the analytic question. State Sarah's own reading of the case in the takeaways, in her terms (for Siemens: enforcement *and* a leadership change that made a change in corporate culture possible).
- Before inventing, mine her prior years: `_archive/Fall 20XX/Week N/` lesson plans and PPTs hold her discussion prompts ("Why would firms want to sign on?"), tables, screenshots, and her own figures.

### Language

- Academic register, not finance-bro or management-speak: "credible commitment," "distributional conflict," "capital exporters/importers," "extraterritorial reach" — not "de-risk," "play," "leverage" as a verb, "asked on a loop."
- Every factual claim traces to an assigned reading, the case, a teaching note, or her own figures, with a compact `.cite` beneath. Anything supplied from memory is flagged to her, not silently shipped.

### Filling the slide (the white-space problem)

- Content should occupy the whole body (~690px below the title). An empty bottom third is a defect.
- Wrap text and card slides in `::: {.d10-fill}` (flex column, `space-evenly`, `min-height: 690px`, 1.1em). On sparse slides (takeaways, looking ahead, card grids) add `style="font-size:1.2em;"` to `1.3em`.
- Cards: use `.info-card-lg` (~30px), not bare `.info-card` (~20px). Four cards → a 2×2 grid, not a cramped row.
- Hero figures at 640–720px. Two figures side by side (~560px) are fine when the comparison is the point.
- Two related screenshots on one slide: stack them with `::: {.r-stack}` and put `.fragment` on the second, rather than shrinking both.
- Use pale fills (`#f8e0e0`) behind crimson text; never a saturated red card background.

### Render and look

Quarto *can* be installed in Claude's cloud workspace (the `.deb` from quarto-cli GitHub releases), so §6's note is out of date for that environment. Stage `custom.scss`, the logo, and the deck's images; render; screenshot every slide with Playwright with all fragments shown; fix sizing; repeat. Navigate by `Reveal.getIndices(section)` — dividers create vertical stacks, so `Reveal.slide(i)` skips slides.

### Reusable CSS (the "Day 10" block at the end of `custom.scss`)

- **Timeline:** `.tl` › `.tl-item` › `.tl-year` + `.tl-mark` + `.tl-card`; color roles `.tl-warn`, `.tl-law`, `.tl-reform`, `.tl-host`, `.tl-exp`, `.tl-civil`, `.tl-vol`; `.tl-legend` with `<span style="--c:#hex">`. Put `.fragment` on each `.tl-item` to reveal in sequence.
- **Process diagram:** `.flow` › `.flow-step` (with `.flow-title`) and `.flow-arrow`; `.flow-state` for a shaded step.
- **Pull quote:** `.big-quote` (+ `.big-quote-sm`) with `<span class="attrib">`.
- **Tables:** `.d10-table` for a large two-column table (first column crimson/bold).
- **Layout:** `.d10-fill`, `.d10-lg`, `.d10-colhead`.

### Gotchas

- A `###` heading inside a slide opens a new, broken slide section in revealjs. Use `<div class="d10-colhead">` for column headings.
- Pandoc attributes put the class first: `::: {.fragment style="…"}`, not `{style="…" .fragment}`.
- In a flex row, a card with `height:100%` overflows onto the next block; let `align-items: stretch` handle equal heights.
