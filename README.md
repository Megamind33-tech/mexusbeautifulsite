# Mexus — Global Suppliers & Distributors

A dark, premium, animated single-page website for Mexus (general suppliers and
distributors — import, export, wholesale), structurally inspired by
[ponder.ai](https://ponder.ai/): one repeated goal (**Request a Quote**), numbered
capability cards, a category grid, a step-by-step process, social proof, and an FAQ.

Pure static **HTML + CSS + vanilla JS** — no build step. Deploys as-is on GitHub
Pages, Vercel or Netlify.

```
index.html      — all sections, in order
css/style.css   — design system + animations
js/main.js      — scroll reveals, counters, nav, FAQ, form
```

## Design rules (keep these when editing)

- **One primary button style, one goal.** The gold "Request a Quote" button appears
  exactly 4 times (nav, hero, global band, form submit) and always leads to `#quote`.
  Don't add more buttons — use the `.link-arrow` text link for secondary actions.
- **No section repeats itself.** Each section answers one distinct question a buyer
  has, in order: *What do you do? → What do you sell? → How does it work? → Is it for
  me? → Why you? → Can I trust you? → Where do you ship? → Last doubts? → Let's go.*
- Dark theme tokens live in `:root` in `style.css`. Accent color: `--accent: #e6b35a`.
- All animations respect `prefers-reduced-motion`.

## Section map & editing prompts

Use these prompts when asking an AI (or a developer) to modify a section:

| Section (`id`) | Prompt to edit it |
|---|---|
| `nav` | "Sticky blurred nav with logo, 5 anchor links, one CTA. Keep it minimal." |
| `hero` | "Full-viewport hero: badge, word-by-word animated headline, one CTA + one text link, drifting gradient orbs, category marquee at the bottom." |
| `.stats` | "Four animated counters proving scale. Update `data-count`/`data-suffix` only." |
| `capabilities` | "Four numbered (01–04) cards: Sourcing, Tenders & Procurement, Warehousing & Logistics, Import & Export. Hover lift, staggered reveal." |
| `categories` | "Eight product-category tiles with inline SVG icons; the last tile is the accent 'we source anything' card." |
| `process` | "Four-step horizontal timeline from enquiry to delivery, connected by a hairline." |
| `clients` | "Five client-segment cards with gold left border: government, wholesale, construction, institutions, individuals." |
| `why` | "Three top-border value cards: one supplier / verified quality / reliable deadlines." |
| `testimonials` | "Three quote cards with role + client type attribution." |
| `global` | "Full-width CTA band with animated dashed shipping-route SVG lines and the mid-page quote button." |
| `faq` | "Accordion (native `<details>`) — six buyer objections; only one open at a time." |
| `quote` | "Two-column quote form: name, company, email, phone, category select, destination, details. Posts to FormSubmit." |
| `footer` | "Four-column footer: brand blurb, explore links, contact, office address." |

## Before you launch — replace these placeholders

- [ ] **Stats** (`.stats` section): `500+ clients`, `20+ countries`, `98% on-time`
      are illustrative — set your real numbers via the `data-count` attributes.
- [ ] **Testimonials**: the three quotes are realistic *placeholders*. Replace them
      with real client quotes (and names, with permission) before going live.
- [ ] **Phone number**: `+000 000 000 000` in the footer and form placeholder.
- [ ] **Office address**: "Head Office Address, City, Country" in the footer.
- [ ] **Form email**: the quote form posts to `chansamosty11@gmail.com` via
      [FormSubmit](https://formsubmit.co). The **first** submission triggers a
      confirmation email to that inbox — click the activation link once and all
      future submissions arrive normally. To change the address, edit the form
      `action` in `index.html`.
- [ ] **20+ countries** copy in the global band — match it to your stats.

## Run locally

Open `index.html` in a browser, or:

```bash
python3 -m http.server 8000
# → http://localhost:8000
```
