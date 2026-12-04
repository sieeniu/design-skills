---
name: design-iteration
description: Run the owner-in-the-loop design loop - static, clickable HTML prototypes in numbered iterations, checked with headless screenshots before showing, with every owner decision recorded so it never comes back. Use when exploring or refining how a screen, a character/mascot or a colour system should look, before anything is built in the product code.
---

# Design iteration

A loop for finding a look together with the owner: build a few variants, check them yourself, show them, write down what the owner decided, build the next iteration from exactly that. Prototypes are throwaway static HTML, not product code, so the loop works the same for any stack.

## Files

Keep everything under one design folder in the project (for example `product/design/`):

```
design/
  direction-notes.md          decisions of the owner, dated, newest at the bottom
  references/                 screenshots the owner supplied + README.md describing them
  moodboard/                  output of visual-direction-research, colour swatch pages
  prototypes/
    <date>-<topic>/           iteration 1
    <date>-<topic>-v2/        iteration 2, and so on
      index.html              comparison page: one card per variant, screenshot + one-line idea
      <variant>.html          one self-contained page per variant
      notes.md                what this iteration answers, point by point
      progress.md             where work stopped, so it can be resumed
      screens/                screenshots of every state
      .work/                  generator, screenshot script, assets
```

## The loop

### 1. Read before you build

- `direction-notes.md` in full. A decision written there is settled; do not offer it again unless the owner reopens it. The owner's corrections win over any recommendation from a moodboard or from these skills.
- The previous iteration's `notes.md`, if any.
- The project's `DESIGN.md`, if one exists.

The first iteration of a new direction starts from references and a moodboard (`visual-direction-research`, `extract-design-md`), not from a blank page.

### 2. Decide the shape of this iteration

- **Iteration 1 of a topic:** 2-4 clearly different variants, each with a name that describes its idea (not "A/B/C"), the same realistic content in all of them, and an honest "risk" line per variant.
- **Later iterations:** change only what the owner asked for. When the owner liked parts of two variants, the next iteration merges them. When an open question remains, show it as two concrete options side by side rather than asking in prose.

Write the plan for the iteration at the top of `notes.md`: every point from the owner's last feedback, numbered, with what you will do about it.

### 3. Build

- **One self-contained HTML page per variant**: inline CSS and JS, inline SVG, no network, no build step to open it. Fonts and logos are embedded or system-provided.
- **Generate pages with a script in `.work/`** (any language; a standard-library script is enough). Each iteration's generator imports the previous one and overrides only what changes. That keeps iterations fast and makes the diff between them obvious.
- **Same content everywhere**: realistic data from the real product, including the awkward cases (long titles, many items, empty state, waiting state).
- **Both themes and both sizes from the start**: light/dark switch, and a layout that works at phone width (about 390px).
- **Real interactions where they decide the feel**: the main clicks, state changes and motion. Motion is CSS or the Web Animations API and respects `prefers-reduced-motion`.
- **States reachable by URL**: `?theme=dark|light`, `?static=1` (freezes timers and looping motion for screenshots), and one parameter per interesting state (`?state=confirm`, `?panel=open`). Screenshots and the owner both use them.

Update `progress.md` after each step (`build ok. Next: screenshots.`), so a cut session resumes where it stopped.

### 4. Check before showing

Never show an iteration you have not looked at.

- Open every page headless and confirm there are no console errors.
- Screenshot every state: desktop (e.g. 1440x900) and phone (390 wide), dark and light, plus each URL state. Keep the script in `.work/` so the next iteration reuses it. Headless Chrome cannot go below ~500px wide; wrap the page in a 390px iframe for phone shots.
- Look at the screenshots yourself: clipped text, overlaps, wrong theme colours, empty areas, anything that contradicts `direction-notes.md`. Fix and re-shoot.
- Build `index.html` with a thumbnail and a one-line idea per variant.

### 5. Show

Give the owner the path to `index.html`, then for each variant: the idea in one sentence, what changed since the last iteration, and the risk. Point to the specific states worth clicking. Ask what works and what does not; do not ask them to pick from a list of your own preferences.

### 6. Record the decision

After the owner answers, append a dated section to `direction-notes.md`:

```
## <date> - after iteration N (`prototypes/<folder>/`)

- **<short decision in bold>** - detail or the owner's own words.
- Open: <question carried to the next iteration>.
```

Keep the owner's wording where it carries the reason ("smells of AI", "looks like horns"). Move answered items out of the "Open" list. When a decision is really a reusable rule (not a one-off preference for this screen), hand it to `learn-taste` so it lands in `DESIGN.md`.

Then go back to step 1.

## Rules that proved themselves

- **Show colours, never quote hex.** The owner judges colour on a swatch or a real screen, not on a code.
- **Colour comes last.** Work in neutrals (black, white, greys) until the characters, layout and motion are accepted, then pick the accent on real screens. Then show more options than feels necessary; three is too few.
- **Variants can be mixed.** Keep independent dimensions (e.g. mascot palette vs. accent colour) switchable separately so the owner can combine them.
- **Third-party marks follow their owners' rules.** Use official logo files, keep the clear space, do not recolour, dim or animate a mark when its brand guidelines forbid it. Names and settings that come from an external provider are shown exactly as the provider returns them, not translated into your own words.
- **Small sizes are real sizes.** Characters and icons at 16-26px get checked (and animated, if the large ones are) just like the large ones.
- **Prototypes are not the product.** When the look is settled, the result moves into the design system (`build-ui`, `build-figma-library`) as a separate, explicit task.

## Related skills

- `visual-direction-research`, `extract-design-md` - references and moodboard before iteration 1.
- `animate`, `choreograph`, `emil-design-eng`, `review-animations` - motion inside the prototypes.
- `learn-taste` - turn recorded decisions into durable rules.
- `build-ui` - building the accepted look into the product.
