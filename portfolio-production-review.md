# Portfolio Production Review
**Site:** https://tmont-portfolio.vercel.app/
**Reviewed as:** senior frontend engineer + hiring manager
**Date:** 2026-07-20

## Summary

The site is live, every link resolves correctly, and the codebase is a single dependency-free HTML file — which means there is effectively no performance ceiling to worry about. The main issues found were staleness (the Court Time project section was describing a version of that app that no longer exists) and missing social/SEO metadata. Both are now fixed. One accessibility issue from a prior pass (text contrast) was already resolved before this review.

## Link Audit

| Link | Status | Notes |
|---|---|---|
| Court Time (live) | ✅ Works | **Content changed significantly** — see below |
| Court Time (GitHub) | ✅ Works | 167 commits (was 103 at last sync) |
| Tennis Coaching App (GitHub) | ✅ Works | Unchanged, 20 commits |
| Ladder League (GitHub) | ✅ Works | 43 commits (was 40) — real auth added |
| Crescere (GitHub) | ✅ Works | Unchanged, 57 commits |
| tmont001 GitHub profile | ✅ Works | Has a public LinkedIn link not yet in the portfolio (see approval item) |

**Important finding:** Court Time's live deployment has pivoted from an internal club tool (sign-in screen) to a public-facing SaaS marketing site with pricing, an early-access signup flow, and "founding club" positioning. The portfolio copy was written against the old version and has been corrected to reflect this — a hiring manager who clicks through would have noticed the mismatch immediately, so this was the highest-priority fix in this pass.

## Responsive Behavior

- Single breakpoint at 600px was doing double duty for both phone and tablet — added a 720px breakpoint so the hero text step-down happens more gradually.
- `.project-head` (title + links row) could wrap awkwardly on narrow phones since title and links fought for the same line — now stacks vertically under 600px.
- Chips and stack tags already wrap correctly (flex-wrap) — no changes needed there.

## Typography & Spacing

No major issues. Type scale (38px h1 → 22px project titles → 14px body → 12-13px meta) is a clean, consistent ratio. Line-height (1.6) and max-width (880px, ~75ch) keep body text readable. Spacing rhythm between sections (40-56px) is consistent throughout.

## Accessibility

Carried over from the prior pass (still holding):
- Text contrast: all text now passes WCAG AA (`--text-faint` was raised from 3.45:1 to 4.94:1)
- `<main>` landmark present
- Visible `:focus-visible` ring added
- Nav and project links have adequate tap-target padding

Nothing new failed in this pass. No images on the page, so no alt-text surface area.

## SEO & Open Graph — this is where the real gaps were

| Item | Before | After |
|---|---|---|
| `og:image` | Missing (link previews on LinkedIn/Slack/iMessage would show text only) | Added — 1200×630 branded image generated to match the site |
| `og:url` / canonical | Missing | Added, pointing at the live domain |
| Twitter card type | `summary` (small preview) | `summary_large_image` |
| JSON-LD structured data | None | Added `Person` schema (name, title, skills, GitHub) — helps Google understand this is a person/professional page |
| `robots.txt` / `sitemap.xml` | None | Added |
| `color-scheme` meta | Missing | Added (`dark`) — prevents a white flash in some browser chrome before your CSS paints |

This is the single highest-impact fix in this review. A recruiter pasting your portfolio link into Slack or LinkedIn was previously getting a bare text preview; now they get a designed card with your name, tagline, and stack.

## Performance (Lighthouse)

I could not run an actual Lighthouse pass — this sandbox's network is restricted to a small domain allowlist and can't reach the deployed site or Vercel's infrastructure directly. Here's the honest assessment instead:

**What the numbers should look like, structurally:**
- Zero JS, zero external requests, ~26KB of HTML/CSS with inline critical styles → first paint should be near-instant on any connection. There's nothing left to optimize in the payload itself.
- No web fonts (system font stack) — avoids the most common cause of layout shift and slow paint on portfolio sites.
- No images except the new OG image, which is only ever fetched by social-media crawlers, not by real visitors.

**Realistic risk areas:**
- The `backdrop-filter: blur(10px)` on the sticky nav is the one property that costs actual paint time on scroll on low-end devices. Not worth removing — it's a nice touch and the page is otherwise so light that it won't show up as a bottleneck — but worth knowing if you ever *do* run Lighthouse and see a compositing warning.

**Recommendation:** once you're able to, run `npx lighthouse https://tmont-portfolio.vercel.app --view` from your own machine (or Chrome DevTools → Lighthouse tab) to get real numbers. I'd expect 95-100 across the board given the above; if it comes back lower, the `backdrop-filter` is the first thing I'd look at.

## Visual Polish

- Added a subtle, `prefers-reduced-motion`-respecting fade-up entrance animation on hero/stack/each project card, staggered slightly — makes the page feel considered without being flashy.
- Everything else (dark theme, monospace accents for metadata, consistent status badges) was already well executed and needed no changes.

## Prioritized Recommendations

### High impact
1. **Fix stale Court Time copy** — ✅ Implemented. Reflects the live SaaS pivot and the request-path performance work.
2. **Add `og:image` + full OG/Twitter/canonical metadata** — ✅ Implemented.
3. **Update commit counts across all four projects to current state** — ✅ Implemented (Court Time 167, Ladder League 43).
4. **Add the security-hardening story to Ladder League** — ✅ Implemented. The organizer-auth + broken-access-control remediation is genuinely one of the strongest technical stories across all four repos and wasn't being told at all.

### Medium impact
5. **Add LinkedIn to contact links** — ⏸️ Needs your confirmation (see below).
6. **Tablet-specific responsive breakpoint** — ✅ Implemented.
7. **Motion-safe entrance animation** — ✅ Implemented.

### Low impact / optional
8. Custom domain instead of `tmont-portfolio.vercel.app` — cosmetic, your call.
9. Vercel Analytics — one script tag, tells you if the link is actually getting opened.
10. Print stylesheet — only relevant if people print portfolios anymore, which is rare in 2026. Skip unless you have a reason.

## Items Requiring Your Approval

**LinkedIn link.** Your GitHub profile publicly lists `linkedin.com/in/thomas-j-montanaro-m-s-t`. I didn't add it to the portfolio without checking — partly to confirm that's the URL you want surfaced (it reads like it may include a placeholder suffix), and partly because adding a second identity link is a content decision, not a bug fix. Let me know and I'll add it to the nav and footer contact rows.

**Redeploy needed.** All the above changes are saved to `portfolio-site/index.html` (plus new `og-image.png`, `robots.txt`, `sitemap.xml` in the same folder) but not yet live. Your project already has a `.vercel` link from the last deploy, so from that folder:

```
npx vercel --prod
```

should pick up the existing project and push these changes without any new setup.
