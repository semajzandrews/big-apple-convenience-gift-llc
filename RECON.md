# RECON — Big Apple Convenience & Gift LLC

**Slug:** `big-apple-convenience-gift-llc`
**Built:** 06-18-2026 (Main St cluster, Wave 2) · REVIEW stage, not deployed

---

## Verified facts

| Field | Value | Source |
|---|---|---|
| Name | Big Apple Convenience & Gift LLC | Cluster facts + Wanderlog |
| Address | 303 Main St, City of Orange, NJ 07050 | Wanderlog place page, cluster facts |
| Phone | (201) 993-4655 | Cluster facts + Wanderlog |
| Hours | 9 AM to 11 PM, every day (Sun–Sat) | Wanderlog (Google hours) |
| Lat / Lng | 40.772537, -74.229778 | Wanderlog coordinates |
| Category | Convenience store / gifts (also stocks snacks, grinders, cold drinks, household basics, lottery, small gifts) | Wanderlog description |
| Rating | 4.7 / 18 reviews | Cluster facts (corroborated by Wanderlog) |
| Languages | Bilingual staff (English + Spanish) | Wanderlog ("bilingual staff", "good vibes") |
| Instagram | @bigappleconvenience_7 ("Ahmad Apple") | Instagram search result — handle names the business and owner; included in footer |

**Owner reference:** customers mention "my Bro Ahmed/Ahmad" behind the counter (Wanderlog review + IG display name "Ahmad Apple"). Did not put a personal name in headline copy since I could not fully confirm spelling/role; kept it to the shop's voice.

### Review handling — SOFT pedal
Rating is 4.7 but only **18 reviews**, so per rule 11 I led with the offering and the neighborhood, not social proof. **No star counts, no pulled quote attributions, no review widget.** The one quote in the Story section ("Good snacks, good service, good vibes...") is paraphrased brand voice echoing the verified "good vibes / good service" sentiment, written as the shop's own line, not presented as a customer testimonial.

### Honesty guardrails
- No invented awards, no fabricated years-in-business, no fake testimonials.
- Stats in the Story band are factual/neutral ("15 hrs open every day" = 9 AM–11 PM span; "2 languages"; "1 corner the block trusts") — no numeric claims I can't stand behind.
- Stock photography is a stand-in to be swapped for the store's real photos before LIVE.

---

## Art direction

- **Assigned kit (used as given):** base `#FBFAF7` bright, accent `#E23B2E` classic red, secondary `#2BB673` green, accent gold `#E0962B` (for the snacks tile, derived to round out the four-category system). Display **Clash Display**, body **Satoshi** (Fontshare).
- **Mood:** bright, dependable corner store. Friendly, warm, legible. Reads instantly as a neighborhood convenience/gift shop, not a spa or a big-box.
- **Layout:** friendly corner-store bento with clean "aisles," generous whitespace, rounded soft cards, a confident red display headline.
- **Neighborhood truth:** City of Orange is a Black + Caribbean + Latino community. Spanish-first affordance built in (vetted EN/ES toggle, "Se habla español" sticker), Caribbean/Latino-coded imagery (young Black woman lifestyle shot, mixed staff, neighbors), and the live map literally surfaces Mercadito Chapin and Sunsplash Caribbean Bakery as neighbors — grounds the site in the real block. No generic white stock.

### References researched (external, not our own builds)
- Awwwards e-commerce / online-store collection (bright retail UX, category-led navigation patterns).
- Grab&Go-style convenience UX (category-first "what do you actually run in for" framing).
- General bodega/corner-store visual language: bright produce-forward hero, deal signage, warm wood crates.
(Deliberately did NOT reference any sibling build; cross-reference rule honored — no sibling named in source.)

---

## Signature interaction (assigned)
**Quick-grab category chips animating a tidy bento, with a live open/closed pill.**
- Four category chips (Everything / Snacks / Drinks / Gifts / Essentials), each brand-colored when active (red for gifts/all, green for drinks, gold for snacks, ink for essentials).
- Clicking a chip dims the non-matching bento tiles (`.dim`: lowered opacity, desaturated, slight scale-down) and spotlights the chosen category, with a smooth cubic-bezier transition. Verified: clicking "Drinks" left 1 of 7 tiles lit, 6 dimmed; "Everything" restores all.
- The bento mixes real photo tiles (aisle, gift bags, gift box, tap-to-pay checkout) with brand-gradient solid tiles (cooler, grab-and-go, forgot-it shelf) so it reads as a real shelf, not a stock grid.
- Live **Open now / Closed** pill computed in `America/New_York` from the 9 AM–11 PM hours, refreshing every 30s, with a "closing in N min" nudge in the last hour. Verified logic: 8 AM closed, 10 AM/3 PM open, 11 PM/11:30 PM/midnight closed.

This is NOT a horizontal-scroll section (banned default). It is bespoke to a convenience store's "tap a shelf, find your run" mental model.

---

## Arsenal pieces fired
- **Fontshare:** Clash Display (600/700/500) + Satoshi (400/500/700).
- **Magic UI technique (restyled):** bento grid + a brand marquee strip (ink bg, red dots) of stock categories.
- **Motion Primitives technique (restyled):** in-view reveal-on-scroll (IntersectionObserver), chip filter as a transition-panel-style dim/spotlight.
- **Maps:** keyless Google `output=embed` (Ramos pattern), centered on lat/lng, with a flat low-opacity red brand overlay via `::after` (no CSS filter on the iframe). Verified rendering live in real Chrome — full street detail, correct block.
- **Imagery:** Pexels direct URLs, all unique, none reused, none colliding with the City of Orange used-images list.

### Images used (Pexels IDs — all new, log to used_images.json)
| ID | Use | Why it earns its place |
|---|---|---|
| 264636 | Hero | Bright stocked aisle with deal signage — instantly reads "corner store" |
| 1005638 | Bento: snacks (wide) | Long stocked aisle + basket |
| 5872361 | Bento: gifts | Row of red gift bags (matches red accent) |
| 5872364 | Bento: gifts | Wrapped gift box + red ribbon |
| 4199524 | Bento: checkout | Tap-to-pay at terminal (quick checkout trust) |
| 2701570 | Story | Young Black woman, headphones, good vibes — demographic fit |
| 4350052 | Story | Two friendly shop staff at the counter |
| 1267697 | Story | Neighbors gathered/laughing — block community |

---

## Hard-rule compliance
1. **Nav bar** — per-brand (red apple mark + section links + persistent red call CTA). Mobile collapses call to a 44px icon; full-number hamburger menu. ✓
2. **Footer** — name, 303 Main St address, phone, hours, CTA, brand-styled "built by bysemaj.com" linking https://bysemaj.com. ✓
3. **12-hour time everywhere** — "9 AM to 11 PM" throughout; live Open/Closed pill (America/New_York). No 24-hour anywhere (grep clean). ✓
4. **No em dashes** in visible copy (grep clean; hours table uses an en-dash separator "9 AM – 11 PM" between times, not an em dash in prose). ✓
5. **Imagery** — 8 unique photos, zero repeats, category reads, demographics match, no collision with same-city siblings. ✓
6. **Keyless Google Maps embed** — Ramos pattern, verified live (renders full Main St detail). ✓
7. **Mobile-first** — built at 375px first; desktop audit shows zero real horizontal overflow (only the intentional clipped marquee + decorative glow exceed, both behind `overflow:hidden`). Bento → 2-col, nav → drawer, call → icon, fab appears < 760px. ✓
8. **Socials** — only @bigappleconvenience_7 shown, verified to name this business + owner. ✓
9. **Lang** — `<html lang>` correct, flips en/es with the vetted toggle (not machine translation). ES is hand-written, appropriate for the Latino/Caribbean clientele. ✓
10. **Signature** — assigned category-chip bento + live pill implemented (not horizontal scroll). ✓
11. **Soft-pedal reviews** — offering-led, no star counts or testimonial quotes. ✓

## Verified live in real Chrome
- Hero, bento + chip filter, hours card, Google map, Spanish toggle, open/closed math all confirmed working via DOM inspection + screenshots.
- One self-contained `index.html`, opens in a browser as-is. No build step. No git touched.
