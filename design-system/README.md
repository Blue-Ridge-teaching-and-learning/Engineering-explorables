# Blue Ridge Engineering Explorables

The visual system for Blue Ridge Community College's interactive engineering lessons: short simulations that run in a laptop browser, mirrored to a smart board, or in a Meta Quest 3 through ManageXR. The first is *Same question, three sizes* (beam-scale.vercel.app). Next: Move the boulder (levers), rigging, XYZ coordinates, G-code, and the robot arm.

**Source of truth.** Brand decisions follow the *Blue Ridge Brand & Style Guidelines* (Feb 2019). Where this system adds something the guidelines don't cover (load and failure colors, readouts, the headset panel), it says so and builds only from the guidelines' colors and type.

**Who uses this, and where.** An instructor stands in a shop classroom under bright fluorescent light, with the lesson mirrored to a smart board. One student is in a headset and the rest of the room watches and calls out predictions. That room decides most of this system: a light theme that holds up on a washed-out projector, big readable type, color that means something, and nothing that needs explaining before students start.

## Principles

1. **The consequence is the content.** Every action ends in something visible in the scene and one plain sentence about it. If a control changes nothing a student can see, remove it.
2. **Drawn like a drawing.** Title blocks, dimension lines, a results log. The engineering drawing gives the system its structure, because students will read real drawings in DFT 151 and on the job.
3. **The brand, used as the guidelines show it.** The full-color logo on white, the four Pantone colors, Forma DJR Banner headings with the navy-then-light-blue two-tone, rounded section tabs. Never a recreated mark.
4. **Color is a signal, never decoration.** Gold means load or hazard. Red means failure. Green means it held. Blue and orange-red mean stretched and squeezed. Nothing is colored "to look nice."
5. **Build the idea, buy the job.** These explorables teach the concepts students can't see. Packaged job-site safety training covers procedures. Don't rebuild what can be licensed.

## Content fundamentals (voice)

- **Naming, per the guidelines:** "Blue Ridge Community College" on first reference, then "Blue Ridge" or "the College". Never "BRCC".
- Second person, present tense, short sentences: "Add a sandbag and watch the middle."
- **Consequence first, then cause, then the next move:** "Crack. Laid flat, the 2×10 failed at 4 sandbags. Try it on edge."
- Real numbers with units, metric and US both where the trades use US: "27 mm (1.1 in)".
- Trade names (jack stud, choker hitch, W36 girder), explained once in plain words.
- Predictions come before any control is available. Wrong answers get feedback specific to that wrong choice and a way to fix just that one.
- No exclamation marks except for genuine surprise in feedback ("It rolled over!"). No emoji. No "Great job!"

## Visual foundations

### Color
The four brand colors, exactly as the guidelines give them:

| Guidelines name | Pantone | Web | Token |
| --- | --- | --- | --- |
| Dark blue | 287C | #273A80 | `brcc-navy` |
| Light blue | 7683C | #406DAA | `brcc-ridge` |
| Red | 485C | #E12526 | `brcc-red` |
| Gold | 1235C | #FDB71A | `brcc-gold` |

Two themes: **Shop floor** (light, the default for projection) and **Night shift** (dark, for dim rooms). On screen, each color carries one meaning:

| Meaning | Tokens | Rule |
| --- | --- | --- |
| Brand / structure | `brcc-navy`, `brcc-ridge`, `brand-block`, `navy-ink` | Title block, headings, primary button, selected choice, world signage. Text on navy or light blue is `on-navy` (white). |
| Load / hazard | `brcc-gold`, `gold-soft`, `on-gold` | Weights, sandbags, the add-load button, danger zones. Text on gold is ink, never white (white on gold is 1.8:1). |
| Failure | `brcc-red`, `fail-ink`, `fail-soft` | The crack, the snap, permanent set. Always with words. |
| Held | `pass`, `pass-soft` | It held; the pattern is confirmed. Green is this system's addition. |
| Forces | `tension`, `compression`, `idle` | Members only, always labelled stretched / squeezed / idle. |
| Neutrals | `surface`, `surface-raised`, `surface-sunken`, `ink`, `ink-muted`, `line`, `control-border` | Tinted toward the brand navy, never cream. `line` is for dividers only; outline controls with `control-border`. |

Every text pair passes 4.5:1 in both themes; the ratios are in each token's note.

### Type
- **Headings: Forma DJR Banner**, the logo's own family, kerning 0. Medium for lead words, Bold for the key word, just as the logo sets "Blue" Medium and "Ridge" Bold. It loads from Blue Ridge's Adobe Fonts subscription (fonts.adobe.com/fonts/forma-djr-banner). Where a page isn't allowed to load the College's kit, the stack falls back to Helvetica Neue and then Arial, as the guidelines direct.
- **Body: Helvetica Neue, kerned −30** (`letter-spacing: -0.03em`), falling back to Arial.
- **Readouts: IBM Plex Mono.** Not a brand face: it's there only for numbers a student reads (sag, loads, coordinates, G-code), so digits line up in the log.
- Body text stays at 16px or above on desktop; lines are capped at 65ch.

**Two-tone headings.** The station heading sets its lead words in navy and its key word in light blue: "Same question, *three sizes*". One per view.

**Section tabs.** Rounded labels in a brand color ("Predict", "Test", "Why"), as the guidelines use for "Logo Usage" and "Colors". Gold tabs take ink text on screen.

### Shape and space
- Radii stay small (`radius-sm` 2px, `radius-md` 6px, `radius-lg` 10px for the panel).
- One **drafting chamfer** (`chamfer`, 14px) per element: the gold sheet cell and a pressed choice. It's a machining detail, not a stand-in for the summits.
- Spacing on a 4px base: `space-1` to `space-12`. Panels use `space-4` gutters and `space-6` between groups.
- No glassmorphism, gradients, drop-shadow cards, decorative grids or side-stripe borders.

### The 3D world
Overcast daylight (`world-sky`) so materials read true: `world-lumber`, `world-steel`, `world-concrete`, `world-asphalt` on `world-ground`. Objects are true scale unless the readout says otherwise ("drawn 10× larger so you can see it"). Stations share one site: the workbench, the ditch, the girder over the road, and next the boulder, the crane and the robot cell. Brand signage in the world uses the logo files on white sign faces, or the mountain icon at full color.

### Motion
- Scripted consequences ease out (exponential, about 0.3–0.6 s); never bounce.
- Failure is the one abrupt moment: a crack sound, a buzz in the controllers, then the pieces settle.
- In a headset, the camera never moves unless the player's head moves. Teleport only.
- Honor `prefers-reduced-motion`: jump to the end state.

### Sound and haptics
A creak that grows as a part nears failure, a sharp crack when it breaks, a low groan for steel yielding. Controller pulses scale with load. Sound starts only after the first tap or click.

## Iconography
Text glyphs only: ✓ ✕ ! i in the callout glyph cell, − and + in the stepper. No icon font, no emoji. Diagrams in the scene do the illustrating.

## Logo
The official marks are in **Logos**, with the guidelines' rules beside them. In short:
- The full-color logo goes on white or light backgrounds, with about 25% of its width as clear space on every side.
- The mountain icon is never rotated. Use it at full color, or as a watermark at 15–25% opacity.
- Never recreate the logo or the icon.
- Department names go below the logo in a lockup made by Marketing. Ask them for an "Engineering" lockup rather than building one.

## Accessibility
- Every explorable has a **text walkthrough** that teaches the same idea without the 3D view, and an instructor note on what the model simplifies.
- All desktop controls are real buttons with keyboard focus (`focus` ring); feedback sits in a live region.
- Force colors always come with words; tension and compression also differ in lightness.
- One deliberate departure from print: gold tabs and buttons use dark text on screen, because white on the brand gold doesn't meet contrast.
- Still to test with real learners and assistive technology: screen-reader flow through the 3D scene, and headset comfort for students prone to motion sickness.

## Using this system
Link `components/bundle.css` and the tokens, then build panels from the `bx-` classes: TitleBlock, Heading and Section tab, Button and Choice, Stepper, Callout, DimensionReadout, ForceLegend, ResultsLog. The headset panel draws the same tokens onto a canvas (see HeadsetPanel). Each station is a single HTML file using A-Frame 1.6, hosted on Vercel, and deployed to the Quests as a ManageXR WebXR link that opens in Wolvic.
