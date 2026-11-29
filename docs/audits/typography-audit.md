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

Keep Libre Baskerville for headings and Inter for body text. The skill's font-pairing database confirms that a classic serif with Inter suits this brand. Replace all sizes with these tokens:

| Token | Use | Size (mobile → desktop) | Font / weight | Line height | Tracking |
|---|---|---|---|---|---|
| `--text-h1` | Page hero, one size site-wide | clamp(3rem, 7vw, 6.5rem) | Serif 400 | 1.0 | -0.04em |
| `--text-h2` | Section headings | clamp(2.25rem, 4vw, 4.5rem) | Serif 400 | 1.05 | -0.035em |
| `--text-h3` | Card and sub-section titles | clamp(1.5rem, 2.2vw, 2.25rem) | Serif 400 | 1.15 | -0.02em |
| `--text-h4` | Phone number, pull quote, numerals | clamp(1.25rem, 1.8vw, 1.75rem) | Serif 400 | 1.2 | -0.01em |
| `--text-lead` | Hero and intro paragraph | clamp(1.125rem, 1.3vw, 1.3rem) | Inter 400 | 1.6 | 0 |
| `--text-body` | All other paragraphs | 1.0625rem (17px) | Inter 400 | 1.65 | 0 |
| `--text-small` | Lists, contact details, cookie text, captions | 0.875rem (14px) | Inter 500 | 1.5 | 0 |
| `--text-label` | Eyebrows, nav, buttons, tags (uppercase) | 0.75rem (12px) | Inter 700 | 1.2 | 0.14em |

H5 isn't needed. Nothing on the site sits below h3 except labels, and `--text-label` covers those.

Decorative exceptions stay as-is, because they are art rather than text: the ghost numbers (`.capability-ghost-number`) and the giant quote mark.

### Rules

- **Weights:** Inter 400, 500 and 700 only. Change every 800 and 900 to 700. Load only `Inter:wght@400;500;700` and `Libre Baskerville:wght@400`; the 700 serif weight is unused.
- **One h1 size:** delete the per-hero size overrides and the mobile h1 overrides. The single clamp handles every width.
- **No raw sizes in components:** every `font-size` in `global.css` and in page `<style>` blocks should reference a token.
- **Minimum size:** nothing below 12px. The mobile `.brand-sub` override at 9.3px goes.

## Expected result

| Property | Before | After |
|---|---|---|
| font-size values | 74 | 8 + 2 decorative |
| line-height values | 31 | 6 |
| letter-spacing values | 18 | 5 |
| font weights in use | 4 (2 faked) | 3 (all loaded) |
