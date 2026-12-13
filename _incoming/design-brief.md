# Design Brief — Veronique Wei Huang, architect's portfolio

*Version of 13 Dec 2026. Source of truth: this brief + `reference.html` (the finished Home page, working, offline) + `street.svg` (the master illustration) + `content.md` (all text).*

## 0. How to use this with another AI or tool

1. Give the AI **all files in this folder** (or at least `design-brief.md` and `reference.html`).
2. Paste a prompt from `prompts.md`, for example "Build the About page".
3. Ask it to list any assumption it made. Check the result against section 9 (do and don't).

Master instruction (already in `prompts.md`): *Build in exactly the style of the brief and reference page. Reuse the tokens, type scale, components and rules. Plain HTML, CSS and a little vanilla JavaScript that works on GitHub Pages. No frameworks. Do not add colours, fonts, shadows or effects that are not in the brief. If something is not covered, choose the quietest option and tell me what you chose.*

## 1. Concept

An architect's portfolio that is **tectonic and poetic**. *Tectonic*: built from flat plates, thin frames, joints and small displacements, like a section drawing. *Poetic*: white space, a light serif, one italic quote that changes each month. It should feel like a quiet painting, not a template. Restraint is the main rule: few lines, few colours, nothing decorative that does not carry meaning.

## 2. Principles

1. **Flat plates, few hairlines.** Flat pale-stone fills. Lines are 1px or thinner, light, used sparingly.
2. **Displacement is the signature.** One plate sliding off another: the cut-and-slid buildings in the street, the faint dashed fault lines. (Cards no longer use a shifted slab. See section 7.)
3. **One accent at a time.** The street carries orange and peach. The interface carries a quiet slate-teal. Never both loudly in the same area.
4. **White and air.** Pure white background, wide spaces above and between things.
5. **Type does the poetry.** Light serif for names and titles, small tracked capitals for labels, one italic quote.
6. **Pixel retro is only a whisper.** Only the tiny "Project image" slot labels and the small square before the active nav item use a pixel idea. Nothing else.
7. **Text, not pills.** Buttons are plain words with a hairline underline.

## 3. Design tokens

### Colour
| Token | Value | Use |
|---|---|---|
| ink | `#1B1B1A` | text, ground line, active underline |
| frame | `rgba(27,27,26,.55)` | hairline frame of cards and pop-up (full ink on hover) |
| text-body | `#33322F` | paragraphs |
| text-quote | `#4A4843` | monthly quote |
| text-muted | `#6B6862` | labels, type, year, inactive nav |
| hairline | `#DAD8D2` | rules in list view, tables, footer |
| white | `#FFFFFF` | page background, pop-up sheet |
| slot | `#F7F6F3` | empty image slot |
| stone A / B / C | `#EDEBE5` / `#E2DFD6` / `#F6F5F1` | plates in the street illustration |
| accent (interface) | `#3F5B66` | link hover, the "(09)" count, card title on hover |
| orange (street only) | `#F27C2E` | sun, crane arm, A-frame, gable, bracing |
| peach (street only) | `#FAD2AE` | canopy, fins, crane load, sail |

### Typography
Google Fonts: Cormorant Garamond (300, 400, italic 300/400), Inter (300, 400, 500), Silkscreen (labels in empty image slots only).

| Role | Style |
|---|---|
| Site name (logo) | Cormorant Garamond 400, 30px/1, letter-spacing .01em, mixed case, one line, one style (no italic, no caps) |
| Label / nav / buttons | Inter 500, 11px/1, letter-spacing .18em, UPPERCASE, `#6B6862` |
| Section heading | Label style at 13px, ink, with superscript count "(09)" in accent, 9px |
| Card title | Cormorant Garamond 300, 24px/1.22 |
| Card type | Cormorant Garamond italic 400, 16px/1.3, `#6B6862` |
| Card year (in the frame edge) | Cormorant Garamond italic 400, 15px/18px, letter-spacing .14em, `#6B6862` |
| Monthly quote | Cormorant Garamond italic 400, 19px/1.35, `#4A4843`, then "— Author" as a label |
| Pop-up title | Cormorant Garamond 300, 46px/1.08 (34px on phones) |
| Pop-up subtitle | Cormorant Garamond italic 400, 20px/1.3, `#6B6862` |
| Pop-up body | Inter 400, 15px/1.85, `#33322F`, max 62ch |
| Pop-up detail values | Inter 400, 14px/1.5 |
| Next / previous project title | Cormorant Garamond 300, 24px/1.2 |
| Image-slot label | Silkscreen 10px, uppercase, letter-spacing .08em (placeholders only) |

Never use Silkscreen (or any pixel font) for names, titles or buttons.

### Spacing and layout
- Container: `max-width:1600px; margin:0 auto; padding:0 72px` (24px on phones). Wide content, calm side margins.
- Header height 88px. **No rule under the header.**
- Street block starts 110px below the header. Works section `padding:96px 0 40px`.
- Cards: 3 columns, gap `48px 32px`. At ≤1000px 2 columns. At ≤760px 1 column.
- Footer: 1px `#DAD8D2` top rule, `padding:24px 0 40px`, "© 2026 Veronique Wei Huang" as a label.

## 4. Site map

Works (Home, with project pop-ups) · Sketch · Note · About · Contact. Home and the project pop-up are finished. The rest follows the same system (section 10).

## 5. Home page, top to bottom

1. **Header.** Logo left. Nav right: WORKS, SKETCH, NOTE, ABOUT, CONTACT. Plain labels, each `padding:12px 4px`, `margin:0 16px`. The active item has a 1px ink underline and a small 5px ink square before it. On hover the underline draws in from the left (scaleX, .3s). Below 760px the nav is hidden (a mobile menu still has to be designed).
2. **Street banner** (section 8). Centered, 60% of the container width, with a half-pixel ground line across the full container width under it.
3. **Caption under the street.** Left: month and year as a label ("DECEMBER 2026"). Right: the monthly quote in italic serif and "— Author". Changes automatically by month.
4. **Selected Works (09).** Heading left; **Grid / List** toggle right (section 6). Then nine cards.
5. **Footer.**

No "Let's connect" section on Home. Contact has its own page.

## 6. Buttons and toggle (text style)

- Nav links and the Grid / List toggle are the same component: a label (see typography) with a hairline underline that is hidden by default, drawn on hover, and always visible when active.
- Grid / List: two labels side by side, 24px apart, no pill, no border. Implemented with two hidden radio inputs placed before the cards (`#vgrid`, `#vlist`) and sibling selectors. It works without JavaScript.
- Pop-up controls "Close ×", "Prev", "Next" use the same underline-on-hover treatment.

## 7. Project card (Grid view)

Structure: `a.card > .plate > .pic` (image slot) plus `.yr` (year), then `.cap > .t` (title) and `.meta > .m` (type).

- **Frame.** The whole card has a 1px hairline frame (`rgba(27,27,26,.55)`), padding `14px 14px 20px`. On hover the frame becomes full ink. No shadow, no offset slab, no image movement.
- **Image.** Inside the frame, like a mounted print. Ratio 4/3, `object-fit:cover`, no radius, no border of its own. Empty slot: `#F7F6F3` with a small Silkscreen label ("Project image" or "Coming soon").
- **Year in the frame edge.** The year sits on the top edge of the frame, 22px from the right, with a white background and `0 10px` padding so it breaks the line, like an inscription. It turns accent on hover.
- **Text** sits 20px under the image: title (serif 24px), then the project type in italic serif underneath.
- **No numbers, no arrows, no badges, no vertical text, no ruler lines.**
- **List view.** The frame, image and edge-year are hidden. Each project becomes a row `grid-template-columns:1fr 220px 80px` (title, type, year), 26px vertical padding, 1px `#DAD8D2` top border, and a final bottom border.
- Each card links to its pop-up, for example `href="#a-zenith-factory-showroom"`.

## 8. Project pop-up (the project page)

A project opens as a **pop-up over the Home page**, not a new page. Built with CSS `:target`, so it works without JavaScript and every project has a shareable address like `…/#a-zenith-factory-showroom`.

- **Overlay.** Fixed, full viewport, scrim `rgba(27,27,26,.32)`. Clicking the scrim closes it. The page behind does not scroll (`html:has(.modal:target){overflow:hidden}`).
- **Sheet.** White, centered, `max-width:1240px`, 24px from the viewport edges (full-screen on phones), 1px frame `rgba(27,27,26,.55)`, inner padding `0 56px 64px`, scrolls inside itself. Opens with a short rise (translateY 14px to 0, opacity, .35s). No animation if the visitor prefers reduced motion.
- **Top bar** (sticky, white): "Selected Works" label on the left, "Close ×" on the right. Esc also closes (a few lines of JavaScript). Closing returns to `#works`.
- **Header.** Title (serif 46px), subtitle in italic serif (for A-Zenith: "Showroom & Facade Renewal").
- **Two image columns** (`1fr 1fr`, gap 48px, 48px under the header): **Visualisation** and **Process**. Each has a small label, a framed image (1px frame, 10px mat, ratio 3/2), then a row with a counter ("1 / 7") on the left and **Prev / Next** text buttons on the right. The slider is CSS-only (hidden radios plus labels); each slide has its own counter and Prev / Next. Slides wrap around.
- **Text and details** (`7fr 5fr`, gap 80px, 72px below the images). Left: paragraphs. Right: a details list with rows `130px 1fr`, 1px `#DAD8D2` rules: Location, Year, Status, GFA, Role, Office, Collaborator.
- **Previous / Next project** at the bottom (80px below, 1px rule above): label "Previous project" / "Next project" with the title in serif 24px, left and right aligned. Wraps around nine projects. Title turns accent on hover.
- ≤760px: sheet full-screen, columns stack, title 34px.
- Only A-Zenith is filled with real content (see `content.md`). The other eight use the same template with a single image slot and "Project description to be added."

## 9. The street banner (signature element)

Ten small icons, one per project, as flat pale-stone plates with a few hairlines. Redrawn from the architect's original pixel-art street. Master drawing: `street.svg` (and Appendix A).

- **viewBox** `0 84 1044 222`. The bottom edge (y = 306) is the ground and plates sit flush on it.
- **Placement.** `width:max(60%,420px); max-width:100%; margin:0 auto`. Always centered. A `.5px` full-width ink line directly under it. About 110px of empty space above.
- **Left to right:** a pill-roofed glazed hall with annex, façade and crane building, a gridded block (upper half slid left, orange bracing, peach canopy), a long slab on short columns with an orange A-frame, a slim tower with peach fins (never offset), a small house with an orange gable, a split-level house with displaced upper plate and bowl canopy, a tree, a lantern and a cross-windowed pavilion, a stacked pagoda with staggered tiers, a sail.
- **Sun.** Orange disc, half hidden behind a pale plate.
- **Fault lines.** Two very faint dashed hairlines (`stroke-dasharray:3 5`, opacity about .3), leaning slightly, in gaps so they touch no plate.
- **Rules.** Flat fills only. Hairlines 1px, opacity .28 to .8, never heavy black bands. Orange and peach only on a few details. No clouds. No rectangles behind the tower or the sail. Keep the proportions of the original icons (slab about 30px tall on columns about 10px tall).

### Monthly quote
Twelve quotes (January first) live in the page script. The page picks the current month automatically and shows month and year as the label. Only December is filled: "The sun never knew how great it was until it hit the side of a building." — Louis I. Kahn. The other eleven are placeholders to be supplied.

## 10. Do and don't (from the architect's feedback)

- **Don't** put a dot, icon or mark next to the name. **Don't** set the name in caps or a pixel font.
- **Don't** use pills or filled buttons. **Don't** use arrows, numbers, badges or shadows on cards. **Don't** shift or offset images. **Don't** set text vertically.
- **Don't** add a ruler or strata line, or a line under the header.
- **Don't** stretch the street, add clouds, or put blocks behind icons.
- **Don't** use many black lines. If in doubt, make a line lighter or remove it.
- **Don't** use orange on the interface, page background or text.
- **Do** keep it whiter, quieter and slower than a normal portfolio template.

## 11. To design next (suggested order)

1. **Remaining nine project pop-ups**: same template, real text and images.
2. **About page**: portrait, short poetic intro, Education, Experience, Speciality, A fan of, Tools (the resume lives only here; see `content.md`).
3. **Sketch** (loose grid of drawings), **Note** (quiet reading list), **Contact** (small page).
4. **Responsive**: mobile menu, tablet grid, street scaling, touch-friendly pop-up.
5. **Details**: eleven remaining monthly quotes, favicon, minimal page transitions.

## 12. Technical notes

- Target: static site on GitHub Pages. Plain HTML, CSS, vanilla JS. No build step.
- Pop-ups and the Grid/List toggle are CSS-only and must keep working without JavaScript. JavaScript only adds the Esc key and the monthly quote.
- Accessibility: visible focus on toggles and links, enough contrast for muted text, real `alt` text on images, `aria-label` on the street SVG, `role="dialog"` on pop-ups, respect `prefers-reduced-motion`.
- Images: `<img loading="lazy">`, `object-fit:cover`. Home cards 4/3, pop-up slides 3/2. Original photos are in the architect's `images/` folder.
- The old site's project pages are separate files (for example `/a-zenith-factory-showroom/index.html`) with a two-column image carousel, text and details. They are replaced by the pop-up. Keep the same slugs as pop-up addresses.

## Appendix A — street SVG (master drawing)

```html
<svg viewBox="0 84 1044 222" style="display:block;width:max(60%,420px);max-width:100%;height:auto;margin:0 auto" role="img" aria-label="A street of flat pale-stone plates drawn from ten projects: a barrel-roofed glazed hall with a crane, a gridded block, a long slab on short columns beside an orange A-frame, a slim tower with peach fins, a small house, a split-level house, a tree, a pavilion, a stacked pagoda and a sail, under an orange sun half hidden behind a plate"><circle cx="446" cy="140" r="28" fill="#F27C2E"></circle><rect x="232" y="172" width="36" height="134" fill="#F6F5F1"></rect><rect x="396" y="150" width="44" height="156" fill="#F6F5F1"></rect><rect x="702" y="178" width="50" height="128" fill="#F6F5F1"></rect><rect x="862" y="170" width="44" height="136" fill="#F6F5F1"></rect><path d="M404 96L420 306" stroke="#1B1B1A" stroke-width="1" stroke-opacity="0.35" fill="none" stroke-dasharray="3 5"></path><path d="M894 96L897 306" stroke="#1B1B1A" stroke-width="1" stroke-opacity="0.3" fill="none" stroke-dasharray="3 5"></path><rect x="24" y="270" width="28" height="36" fill="#E2DFD6"></rect><rect x="36" y="258" width="78" height="9" rx="4.5" fill="#EDEBE5"></rect><path d="M30 268.5H112" stroke="#1B1B1A" stroke-width="1" stroke-opacity="0.6" fill="none"></path><rect x="55" y="270" width="59" height="36" fill="#F6F5F1"></rect><path d="M73.5 271V285M91.5 271V285M109.5 271V285" stroke="#1B1B1A" stroke-width="1" stroke-opacity="0.45" fill="none"></path><path d="M55 286.5H114" stroke="#1B1B1A" stroke-width="1" stroke-opacity="0.5" fill="none"></path><rect x="118" y="255" width="42" height="51" fill="#EDEBE5"></rect><rect x="135" y="250" width="8" height="5" fill="#E2DFD6"></rect><path d="M123 268.5H155M123 281.5H155" stroke="#1B1B1A" stroke-width="1" stroke-opacity="0.35" fill="none"></path><rect x="130" y="288" width="18" height="18" fill="#E2DFD6"></rect><rect x="162" y="252" width="37" height="15" fill="#E2DFD6"></rect><rect x="162" y="267" width="37" height="39" fill="#EDEBE5"></rect><path d="M162 267.5H199" stroke="#1B1B1A" stroke-width="1" stroke-opacity="0.6" fill="none"></path><rect x="199" y="270" width="57" height="36" fill="#F6F5F1"></rect><rect x="234" y="289" width="18" height="17" fill="#E2DFD6"></rect><path d="M217.5 271V285M235.5 271V285" stroke="#1B1B1A" stroke-width="1" stroke-opacity="0.45" fill="none"></path><path d="M199 286.5H256" stroke="#1B1B1A" stroke-width="1" stroke-opacity="0.5" fill="none"></path><path d="M222.5 160V270M229.5 160V270M222 188H230M222 216H230M222 244H230" stroke="#1B1B1A" stroke-width="1" stroke-opacity="0.7" fill="none"></path><rect x="176" y="158" width="92" height="3" fill="#F27C2E"></rect><rect x="176" y="155" width="10" height="3" fill="#1B1B1A"></rect><rect x="222" y="153" width="8" height="6" fill="#1B1B1A"></rect><path d="M260.5 161V218" stroke="#1B1B1A" stroke-width="1" stroke-opacity="0.7" fill="none"></path><rect x="252" y="218" width="14" height="9" fill="#FAD2AE"></rect><rect x="268" y="242" width="104" height="28" fill="#E2DFD6"></rect><rect x="274" y="274" width="104" height="32" fill="#EDEBE5"></rect><path d="M294 242V270M320 242V270M346 242V270M300 274V306M326 274V306M352 274V306M268 258.5H372M274 290.5H378" stroke="#1B1B1A" stroke-width="1" stroke-opacity="0.45" fill="none"></path><rect x="334" y="248" width="64" height="8" fill="#FAD2AE"></rect><path d="M284 298L328 254" stroke="#1B1B1A" stroke-width="#F27C2E" stroke-opacity="1.2" fill="none"></path><path d="M280.5 290H296.5V300H280.5Z" stroke="#F27C2E" stroke-width="1" stroke-opacity="1" fill="none"></path><rect x="414" y="264" width="148" height="2" fill="#1B1B1A"></rect><rect x="414" y="266" width="148" height="26" fill="#EDEBE5"></rect><path d="M414 273.5H562M414 279.5H562M414 285.5H562" stroke="#1B1B1A" stroke-width="1" stroke-opacity="0.3" fill="none"></path><rect x="429" y="292" width="133" height="2" fill="#1B1B1A"></rect><path d="M417.5 297V306M435.5 295V306M453.5 295V306M471.5 295V306M489.5 295V306M507.5 295V306M525.5 295V306M543.5 295V306M561.5 295V306" stroke="#1B1B1A" stroke-width="1" stroke-opacity="0.75" fill="none"></path><path d="M399 304L404 294C406 284 411 276 416 276C421 276 426 284 428 294L433 304M404 294H428" stroke="#F27C2E" stroke-width="1.2" stroke-opacity="1" fill="none"></path><rect x="579" y="188" width="52" height="118" fill="#EDEBE5"></rect><path d="M576 187.5H634" stroke="#1B1B1A" stroke-width="1" stroke-opacity="0.8" fill="none"></path><path d="M579 201.5H631M579 216.5H631M579 231.5H631M579 246.5H631M579 261.5H631M579 276.5H631M579 291.5H631" stroke="#1B1B1A" stroke-width="1" stroke-opacity="0.28" fill="none"></path><rect x="583" y="188" width="4" height="12" fill="#FAD2AE"></rect><rect x="595" y="188" width="4" height="12" fill="#FAD2AE"></rect><rect x="610" y="188" width="4" height="12" fill="#FAD2AE"></rect><rect x="620" y="188" width="4" height="12" fill="#FAD2AE"></rect><rect x="583" y="203" width="4" height="12" fill="#FAD2AE"></rect><rect x="595" y="203" width="4" height="12" fill="#FAD2AE"></rect><rect x="610" y="203" width="4" height="12" fill="#FAD2AE"></rect><rect x="620" y="203" width="4" height="12" fill="#FAD2AE"></rect><rect x="583" y="218" width="4" height="12" fill="#FAD2AE"></rect><rect x="595" y="218" width="4" height="12" fill="#FAD2AE"></rect><rect x="610" y="218" width="4" height="12" fill="#FAD2AE"></rect><rect x="620" y="218" width="4" height="12" fill="#FAD2AE"></rect><rect x="583" y="233" width="4" height="12" fill="#FAD2AE"></rect><rect x="595" y="233" width="4" height="12" fill="#FAD2AE"></rect><rect x="610" y="233" width="4" height="12" fill="#FAD2AE"></rect><rect x="620" y="233" width="4" height="12" fill="#FAD2AE"></rect><rect x="583" y="248" width="4" height="12" fill="#FAD2AE"></rect><rect x="595" y="248" width="4" height="12" fill="#FAD2AE"></rect><rect x="610" y="248" width="4" height="12" fill="#FAD2AE"></rect><rect x="620" y="248" width="4" height="12" fill="#FAD2AE"></rect><rect x="583" y="263" width="4" height="12" fill="#FAD2AE"></rect><rect x="595" y="263" width="4" height="12" fill="#FAD2AE"></rect><rect x="610" y="263" width="4" height="12" fill="#FAD2AE"></rect><rect x="620" y="263" width="4" height="12" fill="#FAD2AE"></rect><rect x="583" y="278" width="4" height="12" fill="#FAD2AE"></rect><rect x="595" y="278" width="4" height="12" fill="#FAD2AE"></rect><rect x="610" y="278" width="4" height="12" fill="#FAD2AE"></rect><rect x="620" y="278" width="4" height="12" fill="#FAD2AE"></rect><rect x="650" y="272" width="30" height="34" fill="#F6F5F1"></rect><path d="M646 272L665 252L684 272Z" fill="none" stroke="#F27C2E" stroke-width="1.4"></path><path d="M650 288.5H680" stroke="#1B1B1A" stroke-width="1" stroke-opacity="0.6" fill="none"></path><rect x="698" y="268" width="42" height="38" fill="#EDEBE5"></rect><rect x="706" y="230" width="46" height="36" fill="#E2DFD6"></rect><rect x="702" y="229" width="54" height="2" fill="#1B1B1A"></rect><rect x="724" y="238" width="3" height="22" fill="#FAD2AE"></rect><rect x="730" y="238" width="3" height="22" fill="#FAD2AE"></rect><rect x="736" y="238" width="3" height="22" fill="#FAD2AE"></rect><path d="M744 286H782L772 300H754Z" fill="#E2DFD6"></path><rect x="694" y="300" width="50" height="6" fill="#E2DFD6"></rect><path d="M778 252Q792 236 806 252Q792 262 778 252Z" fill="#1B1B1A"></path><rect x="790" y="258" width="3" height="48" fill="#1B1B1A"></rect><rect x="826" y="266" width="8" height="24" fill="#1B1B1A"></rect><rect x="829" y="290" width="2" height="16" fill="#1B1B1A"></rect><rect x="840" y="298" width="50" height="8" fill="#E2DFD6"></rect><rect x="846" y="270" width="38" height="28" fill="#F6F5F1"></rect><path d="M856.5 274.5H873.5V294.5H856.5Z" stroke="#1B1B1A" stroke-width="1" stroke-opacity="0.8" fill="none"></path><path d="M865 275V294M857 284.5H873" stroke="#1B1B1A" stroke-width="1" stroke-opacity="0.8" fill="none"></path><rect x="912" y="284" width="32" height="22" fill="#EDEBE5"></rect><rect x="918" y="262" width="20" height="22" fill="#E2DFD6"></rect><rect x="924" y="244" width="20" height="18" fill="#EDEBE5"></rect><rect x="922" y="226" width="8" height="18" fill="#E2DFD6"></rect><rect x="926" y="210" width="6" height="16" fill="#EDEBE5"></rect><path d="M928.5 194V210" stroke="#1B1B1A" stroke-width="1" stroke-opacity="1.6" fill="none"></path><path d="M906 284.5H950M914 262.5H942M920 244.5H946M918 226.5H934" stroke="#1B1B1A" stroke-width="1" stroke-opacity="0.9" fill="none"></path><rect x="924" y="296" width="8" height="10" fill="#1B1B1A"></rect><rect x="968" y="292" width="36" height="6" fill="#1B1B1A"></rect><path d="M984.5 262V292" stroke="#1B1B1A" stroke-width="1" stroke-opacity="0.9" fill="none"></path><rect x="986" y="264" width="16" height="26" fill="#FAD2AE"></rect></svg>
```

## Appendix B — CSS of the reference page (Home, cards, pop-up)

```css
body{margin:0}
.cloud{animation:drift 28s ease-in-out infinite alternate}.c1{animation-duration:36s;animation-direction:alternate-reverse}.c2{animation-duration:44s}@keyframes drift{from{transform:translateX(-42px)}to{transform:translateX(42px)}}.walker{animation:walk 80s linear infinite}@keyframes walk{from{transform:translateX(-18px)}to{transform:translateX(1044px)}}@media (prefers-reduced-motion:reduce){.cloud,.walker{animation:none}}
a{color:#1B1B1A;text-decoration:none}a:hover{color:#3F5B66}
.logo{display:block;font:400 30px/1 'Cormorant Garamond',serif;letter-spacing:.01em;white-space:nowrap;color:#1B1B1A}.logo:hover{color:#1B1B1A}
.nav a{padding:12px 16px;border-radius:999px}.nav a.on{background:#1B1B1A;color:#FFFFFF}.nav a.on:hover{color:#FFFFFF}
.lab{font:500 11px/1 Inter,sans-serif;letter-spacing:.18em;text-transform:uppercase;color:#6B6862}
.vr{position:absolute;opacity:0;width:1px;height:1px}
.tog{display:inline-flex;border:1px solid #1B1B1A;border-radius:999px;padding:3px}
.tog label{display:inline-block;cursor:pointer;padding:9px 16px;border-radius:999px;margin:0}
#vgrid:checked ~ div label[for=vgrid],#vlist:checked ~ div label[for=vlist]{background:#1B1B1A;color:#FFFFFF}}}
#vgrid:focus-visible ~ div label[for=vgrid],#vlist:focus-visible ~ div label[for=vlist]{outline:2px solid #3F5B66;outline-offset:2px}
.cards{display:grid;grid-template-columns:repeat(3,1fr);gap:56px 32px}
.card{display:block}
.pic{display:flex;align-items:flex-end;padding:14px;box-sizing:border-box;font:400 10px/1 Silkscreen,sans-serif;letter-spacing:.08em;text-transform:uppercase;color:#6B6862;clip-path:polygon(0 8px,8px 8px,8px 0,calc(100% - 8px) 0,calc(100% - 8px) 8px,100% 8px,100% calc(100% - 8px),calc(100% - 8px) calc(100% - 8px),calc(100% - 8px) 100%,8px 100%,8px calc(100% - 8px),0 calc(100% - 8px))}
.cap{margin-top:18px;padding-top:16px;border-top:1px solid #DAD8D2}
.cap .px{display:block;font:400 11px/1 Silkscreen,sans-serif;color:#3F5B66}
.cap .t{display:block;margin-top:0;font:700 21px/1.15 'Archivo Narrow',sans-serif;letter-spacing:.01em;text-transform:uppercase;color:#1B1B1A}
.cap .m,.cap .y{display:inline-block;margin-top:8px;font:400 13px/1.4 Inter,sans-serif;color:#6B6862}
.cap .y::before{content:"\00a0·\00a0"}
.card:hover .t{color:#3F5B66}
#vlist:checked ~ .cards{grid-template-columns:1fr;gap:0;border-bottom:1px solid #DAD8D2}
#vlist:checked ~ .cards .pic{display:none}
#vlist:checked ~ .cards .card{display:grid;grid-template-columns:1fr 220px 80px;gap:24px;align-items:baseline;padding:26px 0;border-top:1px solid #DAD8D2}
#vlist:checked ~ .cards .cap{display:contents}
#vlist:checked ~ .cards .cap .t,#vlist:checked ~ .cards .cap .m,#vlist:checked ~ .cards .cap .y{margin-top:0}
#vlist:checked ~ .cards .cap .y::before{content:none}
.cards{gap:64px 40px}
.pic{clip-path:none;position:relative;z-index:1;transition:transform .25s}
.plate{position:relative;margin:0 10px 10px 0}
.plate::before{content:"";position:absolute;inset:0;transform:translate(10px,10px);background:#EFEDE8}
.card:hover .pic{transform:translate(-4px,-4px)}
.cap{margin-top:26px;padding-top:0;border-top:0}
.cap .t{margin-top:0;font:300 22px/1.2 'Cormorant Garamond',serif;letter-spacing:0;text-transform:none}
.meta{display:flex;justify-content:space-between;align-items:baseline;gap:16px;margin:12px 10px 0 0}
.cap .m{margin:0;font:italic 400 16px/1.3 'Cormorant Garamond',serif;color:#6B6862}
.cap .y{margin:0;font:500 11px/1 Inter,sans-serif;letter-spacing:.18em;color:#6B6862}
.cap .y::before{content:none}
#vlist:checked ~ .cards .plate{display:none}
#vlist:checked ~ .cards .meta{display:contents}
#vlist:checked ~ .cards .cap .t{font:300 22px/1.2 'Cormorant Garamond',serif;margin-top:0}
#vlist:checked ~ .cards .cap .m{font:italic 400 15px/1.3 'Cormorant Garamond',serif}
.cols{display:grid;grid-template-columns:repeat(3,1fr);gap:56px 48px}
.cols div{border-top:1px solid #DAD8D2;padding-top:18px}
.cols p{margin:14px 0 0;font:400 15px/1.75 Inter,sans-serif;color:#33322F}
.cols .lab::before{content:"";display:inline-block;width:6px;height:6px;background:#3F5B66;margin-right:10px;vertical-align:1px}
.plate{margin:0 38px 12px 0}
.plate .yr{position:absolute;right:-34px;top:0;writing-mode:vertical-rl;transform:rotate(180deg);font:italic 400 15px/1 'Cormorant Garamond',serif;letter-spacing:.22em;color:#6B6862;transition:color .25s}
.card:hover .yr{color:#3F5B66}
.cap{margin-top:30px}
.cap .t{font:300 24px/1.22 'Cormorant Garamond',serif}
.meta{display:block;margin:8px 0 0 0}
.cap .m{display:block;padding-left:12px}
.cap .y{display:none}
#vlist:checked ~ .cards .cap .y{display:inline-block}
#vlist:checked ~ .cards .cap .m{padding-left:0}
@media (max-width:760px){.wrap{padding:0 24px !important}}
.cards{gap:48px 32px}
.card{position:relative;border:1px solid rgba(27,27,26,.55);padding:14px 14px 20px;transition:border-color .25s}
.card:hover{border-color:#1B1B1A}
.plate{position:static;margin:0}
.plate::before{display:none}
.card:hover .pic{transform:none}
.plate .yr{position:absolute;top:-10px;right:22px;left:auto;z-index:2;writing-mode:horizontal-tb;transform:none;background:#FFFFFF;padding:0 10px;font:italic 400 15px/18px 'Cormorant Garamond',serif;letter-spacing:.14em;color:#6B6862}
.cap{margin-top:20px}
.cap .t{padding:0 2px}
.cap .m{padding-left:2px}
#vlist:checked ~ .cards .card{border-left:0;border-right:0;border-bottom:0}
#vlist:checked ~ .cards .card:hover{border-color:#DAD8D2}
#vlist:checked ~ .cards .yr{display:none}
.nav a{padding:12px 4px;margin:0 16px;border-radius:0;position:relative}
.nav a::after{content:"";position:absolute;left:4px;right:4px;bottom:7px;height:1px;background:#1B1B1A;transform:scaleX(0);transform-origin:left center;transition:transform .3s}
.nav a:hover::after,.nav a.on::after{transform:scaleX(1)}
.nav a.on,.nav a.on:hover{background:transparent;color:#1B1B1A}
.nav a.on::before{content:"";position:absolute;left:-9px;top:50%;width:5px;height:5px;margin-top:-3px;background:#1B1B1A}
.tog{border:0;border-radius:0;padding:0}
.tog label{padding:12px 4px;margin:0 0 0 24px;border-radius:0;position:relative}
.tog label::after{content:"";position:absolute;left:4px;right:4px;bottom:7px;height:1px;background:#1B1B1A;transform:scaleX(0);transform-origin:left center;transition:transform .3s}
.tog label:hover::after{transform:scaleX(1)}
#vgrid:checked ~ div label[for=vgrid],#vlist:checked ~ div label[for=vlist]{background:transparent;color:#1B1B1A}
#vgrid:checked ~ div label[for=vgrid]::after,#vlist:checked ~ div label[for=vlist]::after{transform:scaleX(1)}
html:has(.modal:target){overflow:hidden}
.modal{position:fixed;inset:0;z-index:50;display:none}
.modal:target{display:block}
.modal .scrim{position:absolute;inset:0;background:rgba(27,27,26,.32)}
.modal .sheet{position:absolute;top:24px;bottom:24px;left:24px;right:24px;max-width:1240px;margin:0 auto;background:#FFFFFF;border:1px solid rgba(27,27,26,.55);overflow-y:auto;padding:0 56px 64px;box-sizing:border-box}
.modal:target .sheet{animation:rise .35s ease}
@keyframes rise{from{opacity:0;transform:translateY(14px)}to{opacity:1;transform:none}}
@media (prefers-reduced-motion:reduce){.modal:target .sheet{animation:none}}
.bar{position:sticky;top:0;z-index:3;background:#FFFFFF;display:flex;justify-content:space-between;align-items:center;padding:18px 0}
.xb,.lk{border-bottom:1px solid transparent}.xb{padding:10px 0}.xb:hover,.lk:hover{color:#1B1B1A;border-bottom-color:#1B1B1A}
.pt{margin:28px 0 0;font:300 46px/1.08 'Cormorant Garamond',serif}
.ps{margin:10px 0 0;font:italic 400 20px/1.3 'Cormorant Garamond',serif;color:#6B6862}
.pcols{display:grid;grid-template-columns:1fr 1fr;gap:48px;margin-top:48px}.pcols.one{grid-template-columns:1fr}.cl{margin-bottom:14px}
.sl .slide{display:none;margin:0}.frame{border:1px solid rgba(27,27,26,.55);padding:10px}
.snav{display:flex;justify-content:space-between;align-items:baseline;padding-top:12px}.lk{cursor:pointer;margin-left:20px;padding:8px 0}
#zv1:checked ~ .slides .s1{display:block}
#zv2:checked ~ .slides .s2{display:block}
#zv3:checked ~ .slides .s3{display:block}
#zv4:checked ~ .slides .s4{display:block}
#zv5:checked ~ .slides .s5{display:block}
#zv6:checked ~ .slides .s6{display:block}
#zv7:checked ~ .slides .s7{display:block}
#zp1:checked ~ .slides .s1{display:block}
#zp2:checked ~ .slides .s2{display:block}
#zp3:checked ~ .slides .s3{display:block}
#zp4:checked ~ .slides .s4{display:block}
#zp5:checked ~ .slides .s5{display:block}
#zp6:checked ~ .slides .s6{display:block}
#zp7:checked ~ .slides .s7{display:block}
.pinfo{display:grid;grid-template-columns:7fr 5fr;gap:80px;margin-top:72px;align-items:start}
.ptext p{margin:0 0 18px;font:400 15px/1.85 Inter,sans-serif;color:#33322F;max-width:62ch}
.dr{display:grid;grid-template-columns:130px 1fr;gap:16px;padding:13px 0;border-top:1px solid #DAD8D2}.dr:last-child{border-bottom:1px solid #DAD8D2}
.dr dd{margin:0;font:400 14px/1.5 Inter,sans-serif;color:#33322F}
.pnav{display:flex;justify-content:space-between;gap:40px;margin-top:80px;padding-top:28px;border-top:1px solid #DAD8D2}
.pn{display:flex;flex-direction:column;gap:10px;max-width:46%}.pn.r{text-align:right;align-items:flex-end}
.pnt{font:300 24px/1.2 'Cormorant Garamond',serif;color:#1B1B1A}.pn:hover .pnt{color:#3F5B66}
@media (max-width:760px){.modal .sheet{top:0;bottom:0;left:0;right:0;padding:0 22px 48px;border:0}.pcols,.pinfo{grid-template-columns:1fr;gap:36px}.pt{font-size:34px}.pn{max-width:48%}}
@media (max-width:1000px){.cards{grid-template-columns:repeat(2,1fr)}}
@media (max-width:760px){.cards{grid-template-columns:1fr}#vlist:checked ~ .cards .card{grid-template-columns:1fr;gap:6px 16px}.cols{grid-template-columns:1fr}.two{grid-template-columns:1fr !important}.nav{display:none !important}}
```
