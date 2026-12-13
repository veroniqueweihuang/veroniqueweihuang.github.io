# Ready-to-paste prompts

Always attach: `design-brief.md`, `reference.html`, `street.svg`, `content.md`, and the `images/` folder. Start every session with the master prompt, then add one of the tasks below.

## Master prompt

> You are building pages for an architect's portfolio website. Follow the attached design brief and reference page exactly. Reuse the design tokens, type scale, components and rules. Output plain HTML, CSS and a little vanilla JavaScript that works on GitHub Pages. No frameworks, no build step. Do not add colours, fonts, shadows, icons or effects that are not in the brief. Respect the "do and don't" list. If something is not covered, choose the quietest option and tell me what you chose. Keep the CSS in the same naming style as the reference page.

## Task: finish the nine project pop-ups
> Using the A-Zenith pop-up in `reference.html` as the template, build the pop-up for each of the other eight projects. Use the text and details I give you per project. Keep it CSS-only (`:target`, radio sliders). Keep slugs as listed in `content.md`. Previous/Next project links must wrap around all nine.

## Task: About page
> Design the About page in the same system. Layout: a portrait on the left (framed like the card images, ratio 4/5), a short poetic intro on the right (serif), then five hairline-separated columns: Education, Experience, Speciality, A fan of, Tools. Use the text in `content.md`. Header, nav (About active) and footer exactly as on Home. No street banner.

## Task: Project page as full page (fallback)
> If the pop-up cannot be used (for example on very old browsers or for printing), design the same content as a full page at the project's slug, using the same typography, frame, sliders and Previous/Next navigation.

## Task: Sketch page
> Design a Sketch page: a quiet, loose grid of drawings with hairline frames (like the cards, no year or type text), 3 columns on desktop. Clicking an image opens it large in the same kind of overlay as the project pop-up. Header, nav (Sketch active) and footer as on Home.

## Task: Note page
> Design a Note page as a quiet reading list: each entry is a date label (tracked capitals), a serif title, and one line of italic serif. Hairline rules between entries. No images. Header, nav (Note active) and footer as on Home.

## Task: Contact page
> Design a small Contact page: the heading "Let's connect" in light serif (large), one sentence, a message field with a hairline bottom border, and a text button "Send ↗" styled like the other text buttons (hairline underline, no filled button). Header, nav (Contact active) and footer as on Home.

## Task: Mobile and tablet
> Design the responsive behaviour: a mobile menu for the nav (a quiet text "Menu" label that opens a full-screen white overlay with the five links in large light serif), 2-column cards on tablet, 1 column on phones, the street scaled to at least 420px and centered, and the pop-up full-screen on phones.

## Task: Put it together as the real site
> Combine all pages into a static site for GitHub Pages: shared `style.css` and a small `site.js` (monthly quote and Esc key), each page as its own folder with `index.html`, the home page with all nine pop-ups, images in `images/<project-slug>/`. Keep the existing project slugs. Add a favicon and basic meta tags.

## Quality check (ask the AI to run this before answering)
> Check your result against the brief: pure white background; no pills, arrows, numbers, shadows or vertical text; one hairline underline style for all text buttons; cards have a hairline frame with the year in the top edge; the pop-up opens from the card, closes with ×, the scrim and Esc; the street is centered at 60% width with a half-pixel ground line; the quote changes by month; nothing heavier than 1px lines. List anything that deviates.
