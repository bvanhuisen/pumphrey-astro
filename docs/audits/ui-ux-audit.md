# Pumphrey & Co. UI/UX Audit

Date: 2026-11-29
Method: UI UX Pro Max skill (UX, stack and typography searches), Playwright checks on all 8 pages at 375, 768, 1024 and 1440px, plus a code review of `src/`.

## Bottom line

The site holds together visually at every breakpoint: no horizontal scroll, all images have alt text, and the heading order is clean. The real problems are structural:

- There is no footer.
- The header disappears once you scroll.
- Images and video are far heavier than they need to be.
- Several mobile tap targets are under the 44px minimum.

## Passing

| Check | Result |
|---|---|
| Horizontal scroll | None, on all pages at all 4 widths |
| Image alt text | 0 missing |
| Heading order | One h1 per page, h2 and h3 nest correctly |
| Keyboard focus | `:focus-visible` styles exist |
| Viewport meta | Correct, zoom not disabled |

## Findings

### P1: Fix first

**1. No site footer on any page.**
Pages just stop after the last section. There is no closing nav, no address or hours on most pages, and no Privacy Policy link outside the cookie banner. That matters for user trust, for local SEO (name, address and phone), and for legal pages.
Fix: add a `SiteFooter.astro` to `BaseLayout` with nav links, phone, address, hours and the privacy link.

**2. The header is not sticky.**
`.site-header` is `position: absolute`. Mobile pages run from 4,600 to 6,700px tall, so after the first screen there is no menu and no call button until you scroll all the way back up. For a business that converts by phone, this is the biggest UX loss.
Fix: make the header sticky with a compact height after scroll, or add a fixed "Call Matt" bar on mobile only.

**3. The cookie banner covers about 22% of the mobile first screen.**
At 375px it hides the "View Services" button on every first visit.
Fix: shrink it to one line of text plus two buttons, or use a small corner card on desktop.

**4. The About page video is 40 MB.**
`pumphrey-shop-short.mp4` is 40 MB and autoplays. Safari on iPhone uses the MP4, not the 6 MB WebM, so a phone on cellular downloads 40 MB.
Fix: re-encode the MP4 to under 5 MB, and stop autoplay when the visitor has reduced motion turned on.

**5. Images are not optimized.**
- All 17 JPGs are 1920px wide but display at about 450px in cards.
- There is no `srcset`, no WebP or AVIF, and no `width`/`height` attributes, so the layout shifts as images load.
- The hero image is not prioritized.

Fix: switch to Astro's `<Image>` / `<Picture>` from `astro:assets`, which handles all of this. Give the hero `loading="eager" fetchpriority="high"`.

### P2: Mobile and tablet

**6. Tap targets under 44px:**

| Element | Size |
|---|---|
| Mobile MENU button | 68×42 |
| Cookie Decline/Accept | 40px tall |
| "View Full Page" links | 37px |
| Inline phone/email links | 20px |
| Privacy link | 16px |

Fix: set a `min-height: 44px` with padding on these, or extend the clickable area with padding.

**7. Capability tags look like buttons.**
The gold-bordered boxes on the service pages (e.g. "Boring & Honing", "Valve Work") are plain `<li>` items that do nothing when tapped. That is a false affordance (looks clickable, isn't). On mobile they stack into three full-width "buttons" per section.
Fix: restyle them as a simple divided list or small flat chips with no border box.

**8. Mobile menu gaps:**
- There is no Home link, so the logo is the only way back.
- The panel is translucent over the hero headline, which makes it visually noisy.
- "Call Matt" shows as a plain link, not a button.

Fix: make the panel solid, add Home, and style "Call Matt" as the accent button.

**9. At 1024px the site uses the hamburger menu.**
The full nav only appears above 1120px, but there is room for 5 links at 1024px (iPad landscape and small laptops).
Fix: lower the nav breakpoint to about 960px.

**10. The hero eyebrow wraps on mobile.**
"Campbell, California - Machine Shop First" breaks onto 2 lines at 375px. The leading rule only sits on line 1, so it reads as broken.
Fix: use shorter eyebrow copy on mobile, or drop the rule below 560px.

### P3: Consistency and polish

**11. Inconsistent closing CTA.**
Home ends with two buttons (Call, Contact Matt). The service pages end with the phone number as large text and no button.
Fix: use one closing CTA component everywhere.

**12. Two brand marks.**
The header uses a serif wordmark. The contact block uses `pumphrey-logo.png`, a red script logo on a grey pill, which has low contrast on the dark background and a different style.
Fix: pick one, or use the PNG only where the original logo is the point.

**13. No reduced-motion support anywhere.**
Smooth scroll, hover transitions and the autoplay video all ignore the user's reduced-motion setting.
Fix: add a `@media (prefers-reduced-motion: reduce)` block.

**14. The Services dropdown lacks `aria-expanded`.**
Screen readers can't tell whether the dropdown is open.
Fix: toggle `aria-expanded` on the trigger.

**15. Content risk.**
The shop hours are flagged in code as "need Matt confirmation before launch."

## Suggested order

1. Footer, sticky header or mobile call bar, cookie banner size (items 1 to 3)
2. Image pipeline and video re-encode (items 4 and 5)
3. Tap targets, capability tags, mobile menu, nav breakpoint (items 6 to 9)
4. CTA, logo and accessibility polish (items 10 to 15)
