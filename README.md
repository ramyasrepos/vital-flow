# Vital Flow System

A full-flow demo website for **blood banking and heart rate monitoring**, with UI and animations inspired by IKEA India's design language — reimagined with a medical green palette.

🟢 **Live demo:** Open `index.html` in any modern browser.

---

## Project Flow

The demo is a single-page application with seven pages wired into a pill-shaped navigation bar. Every page includes at least two animated marquee slides and a persistent 24/7 Live badge.

1. **Home** — Bold green `VITAL FLOW SYSTEM` logotype, hero collage with animated blood pack + live ECG heart rate monitor, IKEA-style category tiles, and a featured hospitals scroller.
2. **Login** — Three-tab portal (Donor / Admin / Hospital). Selecting the **Admin** tab reveals a mini live dashboard with donor counts, pending requests, and a 7-day donation bar chart.
3. **Blood Groups** — All 8 groups (A± B± AB± O±) as IKEA-style product cards with live stock bars + a full donor-to-recipient compatibility matrix.
4. **Hospitals** — Two auto-scrolling carousels (Featured Partners + New & Notable) covering 14 NABH-accredited hospitals across India.
5. **Donor History** — Hero with animated counters (148K+ donors, 412K units, 1.2M heart rate check-ins, 36K+ emergencies averted) and a live donor table with status pills.
6. **Near Me** — Searchable list + custom SVG map with a pulsing red primary pin and five secondary green pins over a Bengaluru-style road grid.
7. **Contact** — Gradient green hero, contact cards (address / email / phone), and a full dark footer with brand blurb, link columns, and certifications.

---

## Design System

| Token | Value | Purpose |
|---|---|---|
| Primary green | `#0E7A4F` | Brand / `VITAL FLOW SYSTEM` logotype |
| Blood red | `#C8102E` | Emergency accents, blood group headings |
| IKEA yellow | `#FFDA1A` | CTAs, highlights, ECG line |
| Canvas cream | `#F7F3EC` | Warm, non-clinical background |
| Ink | `#0F2019` | Body copy, dark surfaces |

**Typography** — Fraunces (editorial serif) for display + Manrope (rounded sans) for body.

---

## Tech Stack

- **Vanilla HTML, CSS, and JavaScript** — no build step, no dependencies
- **Google Fonts** — Fraunces + Manrope (loaded via `<link>`)
- **Inline SVG** for all illustrations (blood pack, ECG monitor, hospital buildings, map pins)
- **Pure CSS animations** — marquees, pulse rings, floating blood pack, ECG trace, page transitions

---

## Run It

```bash
# No build step needed. Just open the file:
open index.html          # macOS
start index.html         # Windows
xdg-open index.html      # Linux
```

Or serve it locally if you want clean URLs:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

---

## Browser Support

Works in all modern browsers (Chrome, Firefox, Safari, Edge). Uses `backdrop-filter` for the nav blur, `aspect-ratio` for card sizing, and CSS custom properties throughout.

---

## License

Demo project. Adapt freely.
