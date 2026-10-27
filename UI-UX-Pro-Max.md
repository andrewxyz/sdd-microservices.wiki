# UI/UX Pro Max

[ui-ux-pro-max](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) is a skill pack for AI coding agents. It bundles searchable design data (79 styles, 192 palettes, 74 font pairings, 119 UX guidelines, 25 chart types, 22 stack guides) and a rule checklist ordered by priority (accessibility first). LearnHub keeps it in `.claude/skills/` next to the spec-kit and security-audit skills.

## What was installed

| Folder | Use in LearnHub |
|---|---|
| `ui-ux-pro-max` | The main skill: style, colour, typography, UX and chart search (`scripts/search.py`) and the review checklist |
| `ui-styling` | Tailwind and shadcn styling guidance (the app uses Tailwind v4) |
| `design-system`, `design`, `brand`, `banner-design`, `slides` | Came with the pack; not used so far. Each adds a short description to the agent's context every session, so they can be deleted if unwanted |

Search works offline with plain Python 3: `python .claude/skills/ui-ux-pro-max/scripts/search.py "neumorphism" --domain style`.

## What was done with it

1. **Review.** The skill's checklist was run over the frontend. Fixed: scrollable tables not reachable by keyboard, low-contrast grey text, small sort buttons, form errors not linked to their inputs (`aria-describedby`), an unnamed progress bar, raw enum text such as `PUBLISHED`. Each fix has a test.
2. **Token layer.** The app had about 400 hard-coded colour classes and no theme. All colours, shadows, radii and motion became semantic tokens in `frontend/src/styles.css`, exposed as Tailwind utilities. Components use only those names.
3. **Three themes tried, one kept.**

| Style | Outcome |
|---|---|
| Motion-Driven (gradients, entrance animation, hover lift) | Rejected by the user; also OS dark mode |
| Minimalism and Swiss Style (black and white, hairlines, square corners) | Rejected |
| **Neumorphism, light only** | **Kept** |

Because everything went through tokens, each switch was mostly a rewrite of one CSS file plus a pass over radius and shadow classes.

## The Neumorphism theme

- One soft blue-grey for page, header, cards and buttons; depth is a pair of shadows (light top left, dark bottom right).
- Raised: cards, stat tiles, tables, header, secondary buttons. Inset: inputs, progress and funnel tracks, the chart panel, and a pressed button.
- Light only on purpose: no dark mode and it does not follow the operating system setting.

## Accessibility trade-offs

The skill rates Neumorphism as high accessibility risk because soft shadows have weak edges. What keeps it usable:

- Text is at least 4.5:1 on all four surface tones; borders, focus rings and chart fills at least 3:1 (computed for 49 pairs).
- Inputs keep a visible 3:1 border next to the inset shadow.
- Focus is a 2px indigo outline; links are underlined; reduced-motion switches transitions off.
- Still weak: raised secondary buttons (Refresh, Sign out, the 7/30/90 toggles) rely on their label and focus ring more than their edge. Add a border if stricter conformance matters.

## How to change the look again

Ask the agent for a target style by name, for example "change to Minimalism and Swiss Style". It should (1) search the style data, (2) edit the tokens in `styles.css` and the radius and shadow classes, (3) recompute contrast for every text and control pair, (4) run `npm run typecheck && npm test && npm run build`, and (5) look at the pages in a browser at desktop and 375 px.

## Pitfalls met

- Docker Hub timeouts during `docker compose up --build`: use `--no-deps frontend` so only the frontend rebuilds, and retry.
- A dev server on another port gets a 403 from the gateway (CORS allows only localhost:9100). To preview on a different port, make the proxy send `Origin: http://localhost:9100`.
- A global find-and-replace of colour classes can produce wrong results in other modes (for example a white overlay that turned dark); view each page in the browser.

## Not done yet

Reduced motion not tested in a real browser; Account, Verify, Learn, Course Detail and My Courses were not inspected in the final style; the chart has no value axis; the Inter font is named but not loaded.
