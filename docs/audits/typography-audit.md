# Pumphrey & Co. Typography Audit

Date: 2026-11-29
Source: `src/styles/global.css` (2,033 lines) and the inline styles in `privacy-policy.astro`. There is no typography spec file. All type is set per selector in the CSS.

## Bottom line

The site uses **74 distinct font sizes**. It needs about 8. Every section got its own hand-tuned `clamp()` value instead of using a shared scale. The two fonts are fine. The sizes, weights and spacing are not.

## What's there now

| Property | Unique values | Uses |
|---|---|---|
| font-size | **74** | 102 |
| line-height | **31** | 72 |
| letter-spacing | **18** | 43 |
| font-weight | 4 (400, 700, 800, 900) | 32 |
| font-family | 2 (Libre Baskerville, Inter) | 14 |

### Specific problems

**1. There are 7 different hero h1 sizes.**
Each page's hero has its own size: `.hero`, `.service-hero`, `.about-hero`, `.gallery-hero`, `.careers-hero` and `.legal-content`, plus mobile overrides. As a result, the same role renders at 115px on Home, 108px on the service pages, 89px on Careers, 83px on About and 61px on Privacy, all at the same 1440px width.

**2. There are about 15 different h2 sizes.**
The section headings each have their own clamp, for example `.manifesto-grid`, `.inner-intro`, `.capability-service`, `.careers-section-copy`, `.careers-letter-lead`, `.about-opening`, `.about-profile-copy`, `.gallery-intro` and `.gallery-split`. Max sizes range from 3.4rem to 6.25rem.

**3. There are about 14 body text sizes.**
Paragraph sizes vary between 1rem and 1.24rem: 1.02, 1.05, 1.06, 1.07, 1.08, plus 9 near-identical clamps. Nobody can see these differences.

**4. There are 11 label sizes.**
Uppercase small text (eyebrows, nav, buttons, captions, tags) uses 0.58, 0.6, 0.62, 0.66, 0.68, 0.7, 0.72, 0.74, 0.78, 0.82 and 0.84rem.

**5. Some text is too small to read.**
These are below the 12px minimum:

| Selector | Size |
|---|---|
| `.brand-sub` (mobile) | 9.3px |
| `.gallery-sequence figcaption` (mobile) | 9.6px |
| `.featured-image span` | 9.9px |
| Eyebrows, nav, buttons | 11.5px |

**6. Bold weights are faked.**
The CSS uses weight 800 in 27 places and 900 in 1, but Google Fonts only loads Inter 400 to 700. The browser fakes the extra weight (synthetic bold), which renders smudgy and differs by browser.

**7. Spacing values are scattered.**
There are 31 line-heights (0.72 to 1.75) and 18 letter-spacings. The tracking on uppercase labels alone uses 9 values (0.08em to 0.22em).

## Recommended system

This system follows the project's typography rules:
- 2 families
- a 1.25 modular scale from a 16px root
- 4 heading tiers plus Body, Small and Caption
- fluid `clamp()` headings
- a 65ch reading measure

### Families

| Role | Family | Weights loaded |
|---|---|---|
| Headings and display | Libre Baskerville | 400 |
| Body and UI | Inter | 400, 500, 700 |

Google Fonts URL: `family=Libre+Baskerville&family=Inter:wght@400;500;700`. Every 800 and 900 becomes 700.

### Scale

The 1.25 steps from a 16px root are 16, 20, 25, 31.25, 39.06, 48.83, 61.04 and 76.29px. Every heading's minimum and maximum sits on one of these steps. Small (14px) and Caption (12px) are the fixed support sizes.

```css
:root {
  --font-display: 'Libre Baskerville', Georgia, serif;
  --font-body: Inter, Arial, Helvetica, sans-serif;

  /* Headings: fluid, min and max on the 1.25 scale */
  --text-display: clamp(3.052rem, 6vw + 1rem, 4.768rem);   /* 48.8 → 76.3px */
  --text-h1:      clamp(2.441rem, 4vw + 1rem, 3.815rem);   /* 39.1 → 61.0px */
  --text-h2:      clamp(1.953rem, 2.5vw + 1rem, 3.052rem); /* 31.3 → 48.8px */
  --text-h3:      clamp(1.25rem, 1vw + 1rem, 1.563rem);    /* 20.0 → 25.0px */

  /* Text: fixed */
  --text-body:    1rem;      /* 16px */
  --text-small:   0.875rem;  /* 14px */
  --text-caption: 0.75rem;   /* 12px */

  --leading-display: 1.1;
  --leading-h1: 1.1;
  --leading-h2: 1.15;
  --leading-h3: 1.2;
  --leading-body: 1.6;
  --leading-small: 1.5;
  --leading-caption: 1.4;

  --tracking-heading: -0.02em;
  --tracking-h3: -0.01em;
  --tracking-label: 0.08em;  /* uppercase captions, nav, buttons */

  --measure: 65ch;
}
```

### Tier map

| Tier | Size | Line height | Tracking | Current selectors that collapse into it |
|---|---|---|---|---|
| **Display** | 48.8 → 76.3px | 1.1 | -0.02em | Hero h1 on every page: `.hero`, `.service-hero`, `.about-hero`, `.gallery-hero`, `.careers-hero`, `.legal-content` (7 sizes → 1) |
| **H1** | 39.1 → 61.0px | 1.1 | -0.02em | Section headlines: `.manifesto-grid`, `.section-heading`, `.inner-intro`, `.collector-grid`, `.restoration-closing-info`, `.careers-section-copy`, `.careers-letter-lead`, `.about-opening`, `.about-profile-copy`, `.gallery-intro`, `.gallery-split` |
| **H2** | 31.3 → 48.8px | 1.15 | -0.02em | Sub-sections: `.capability-service h2`, `.capability-copy h2`, pull quotes (`blockquote`, `.service-pullquote`) |
| **H3** | 20 → 25px | 1.2 | -0.01em | Card titles: `.service-copy h3`, `.about-method-list h3`, legal h2, the large phone number (`.contact-card a`, `.restoration-phone-action`), `.brand-main` |
| **Body** | 16px | 1.6 | 0 | All paragraphs, hero intro copy included (about 14 sizes → 1) |
| **Small** | 14px | 1.5 | 0 | Lists, contact details, cookie text, `.capability-index a`, `.capability-spec-list li`, `.collector-list li` |
| **Caption** | 12px | 1.4 | +0.08em uppercase | Eyebrows, nav, buttons, text links, figcaptions, tags, `.brand-sub` (11 sizes → 1; also fixes the 9 to 11.5px text) |

Decorative exceptions are not text and sit outside the scale, marked `aria-hidden`: `.capability-ghost-number`, `.quote-mark`, `.section-number`.

### Measure

`p, li { max-width: var(--measure); }` goes on all reading containers.

Current state at 1440px:
- No paragraph runs over 75 characters per line.
- The home service cards and About method cards run about 35 to 38 characters, below the 45 minimum. Widen the card text column, or accept it as card copy rather than reading copy.

### Rules

- Each `font-size` and `line-height` references a token. Raw values are not allowed in `global.css` or in page `<style>` blocks.
- Delete every mobile `font-size` override in the `@media (max-width: 720px)` block. The clamps handle every width.
- No text below 12px.

## Expected result

| Property | Before | After |
|---|---|---|
| font-size values | 74 | 7 + 3 decorative |
| line-height values | 31 | 7 |
| letter-spacing values | 18 | 4 (0, -0.01, -0.02, +0.08em) |
| font weights in use | 4 (2 faked) | Serif 400; Inter 400, 500, 700 |
| Breakpoint font overrides | 21 | 0 |
