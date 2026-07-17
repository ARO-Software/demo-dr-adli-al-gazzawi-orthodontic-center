# مركز د. عدلي الغزاوي لتقويم الأسنان والفكين — Dr. Adli Al-Gazzawi Orthodontic Center

Demo website built by **ARO Solutions**.

| | |
|---|---|
| **Business** | Dr. Adli Al-Gazzawi Orthodontic Center — مركز د. عدلي الغزاوي لتقويم الأسنان والفكين |
| **Sub-brand** | Art & Science Orthodontics — «فنّ وعِلم» |
| **Category** | Orthodontic center (تقويم الأسنان والفكين) |
| **pitch_type** | site |
| **Locale** | `ar` — Arabic-first, full RTL |
| **Location** | خلدا – دابوق، عمّان، الأردن |
| **Phone** | +962 7 7956 2067 |
| **Build date** | 2026-07-17 |
| **Demo URL** | https://aro-software.github.io/demo-dr-adli-al-gazzawi-orthodontic-center/ |

## Files

```
index.html     single page — hero · about · treatments · gallery · hours+map · contact
styles.css     design tokens + layout
main.js        sticky-header condense + IntersectionObserver scroll reveal (no trackers)
assets/        photo-1.jpg (reception) · photo-2.jpg (waiting lounge) · photo-3.jpg (operatory)
```

Static, single-page, no backend, no build step. Deploy: commit to `main`, Pages from `main` / root.

## Art direction

An architectural translation of the center's real space: **warm limestone walls under a green
ceiling** — the hero and contact sections are the green "ceiling", the body is travertine.

The palette is **sampled from their own reception photo**, not invented: their signature green is a
yellow-green/olive (`#8AA64E`), deliberately *not* the mint that every dental template defaults to,
deepened to `#24381B`–`#3D6128` for authority, with the orange crown (`#D2551F`) kept as a rare accent.

**Type carries the brand idea.** Amiri (calligraphic naskh) for display = «فنّ» — justified by the
Arabic calligraphy actually hanging in their waiting room; IBM Plex Sans Arabic (measured, technical)
for body/UI = «عِلم». The Latin `ART & SCIENCE ORTHODONTICS` lockup is kept Latin as a brand accent,
mirroring their real wall sign.

**Signature — الحنية / the arch.** An SVG archwire with discrete bracket ticks that draws itself on
load, reading three ways at once: an orthodontic archwire with brackets, an Amman limestone arch with
voussoirs, and the curve of a smile. Echoed quietly in the arch-topped image frames.

The logotype is generated in inline SVG (tooth + orange crown + two cradling hands) — no photo of
their wall sign was stretched or cropped.

## Photography — privacy

Only the three approved interior photos are used, all shipped locally in `assets/` (no hotlinking,
no stock). **Two other Google photos were rejected for patient privacy** — both showed patients in
the chair, including an identifiable child in profile. They must never be reintroduced.

## Verified

- No horizontal scroll at 375px (`docScrollWidth == clientWidth`); designed mobile-first.
- `<html lang="ar" dir="rtl">`, RTL-correct via logical properties; no tracking on connected Arabic.
- All text meets WCAG AA (≥4.5:1) — contrast solved numerically, not by eye.
- All tap targets ≥44px.
- Every WhatsApp CTA → `https://wa.me/962779562067` with an Arabic prefill.
- Map iframe lazy-loaded + titled; "الاتجاهات" → the business's Google Maps CID.
- Scroll reveals are gated behind a `.js` class, so a failed script can never leave a section blank.
- `prefers-reduced-motion` fully respected; animation is transform/opacity only.
- No trackers, no analytics, no cookie banners, no localStorage.
