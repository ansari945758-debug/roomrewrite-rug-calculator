# RoomRewrite Rug Size Calculator

Free rug size calculator for small rooms: will your rug actually fit?

## What it does
- Living room, bedroom and dining room rug sizing (imperial ft/in and metric cm)
- Sofa layouts: front legs on, all legs on, floating; L-shaped sectional support
- Bed sizes twin to Cal King; dining tables rectangle and round (round rugs included)
- To-scale 2D top-down diagram with bare-floor borders labelled
- 3D preview toggle (drag to rotate) with automatic 2D fallback if WebGL is unavailable
- Size comparison overlay (recommended vs alternative, e.g. 8×10 vs 9×12)
- Walkway and door-swing warnings; runner suggestion for narrow rooms
- Existing-rug check with a fit score out of 100
- Rug-pad size, budget-based shopping list (Amazon search links, affiliate tag `roomrewrite-20`, with disclosure; no fake products, prices or reviews)
- Downloadable result image and copyable share link that restores measurements
- SEO/AEO content on the tool page: direct answer, methodology, FAQ, WebApplication + FAQPage schema

## How it works
Single static `index.html`, no backend, no accounts. Measurements stay in the visitor's browser. Calculation rules: a rug is Too small if it cannot cover the layout's minimum area, Too large under ~8 in of bare floor, Tight but workable at 8–18 in, Best fit at 18–30 in, Spacious beyond that. Dining adds ~24 in per side for chair pull-out; bedrooms extend ~18–24 in at the bed sides and 24–36 in past the foot. Planning rules only — always measure the real room and door swing.

## Test cases (strategy brief A–D)
- A: 12×15 ft living, 84 in sofa, front legs → **8 × 10 ft, Best fit** (24/30 in borders), alternative 9 × 12 Best fit, 10 × 14 Too large.
- B: 10×12 ft living, 80 in sofa, front legs → **8 × 10 ft, Tight but workable** (12/12 in), 6 × 9 Too small.
- C: 12×12 ft bedroom, queen bed → **8 × 10 ft, Tight but workable** (24/12 in), 9 × 12 Too large.
- D: 4 × 5 m living, 220 cm sofa → **300 × 400 cm, Best fit**, alternative 240 × 340 cm Spacious; everything displayed in cm.

## Deploy
Upload `index.html` to any static host (GitHub Pages works). Canonical URL in the file points to `https://www.roomrewrite.com/rug-size-calculator/` — update it if the live URL differs. Three.js loads from CDN for the 3D preview only; the calculator and 2D diagram work without it.

© RoomRewrite. All rights reserved. See LICENSE.

## Design + advanced update (2026-12-27, approved preview sync)
- Premium design family synced into `index.html`: warm cream / terracotta / wood, large serif headline, trust badges, one strong terracotta CTA, deep-green result hero with big recommended size, wood-frame 2D/3D diagram area, photo-style shopping cards with "Shop on Amazon" buttons (affiliate tag `roomrewrite-20`, pattern thumbnails only — no fake product photos/prices/reviews), rounded soft-shadow cards, large mobile buttons.
- Competitor-gap features added ("Your smart buying plan"): exact rug-pad size + pad type by floor, numeric door clearance (rug thickness + pad vs door gap), pet/kids material guidance (general, no fake claims), budget planner (rug + pad planning total vs optional max budget; planning ranges, not live prices), personalised tape-test measure guide, common-mistake checks (floating/too-small/wall-to-wall/chair/nominal-size variance), cleaning & care by rug size/household, and layering suggestion. New inputs (household, floor, thickness, door gap, max budget) are saved in the share link.
- Functionality unchanged: 2D/3D toggle, compare overlay, walkway/door warnings, existing-rug fit score, share-link restore, download image, affiliate disclosure.
- Tests re-run 2026-12-27: A 12×15/84in = 8×10 Best fit; B 10×12 = 8×10 Tight; C bedroom queen 12×12 = 8×10 Tight; D metric 4×5m/220cm = 300×400cm Best fit; JS syntax OK; DOM smoke (default, metric share restore, bedroom share) OK; placeholder/fake-review grep clean. Not deployed live.

## More from RoomRewrite
- Ballwool: https://ballwool.com/shops/ROOMREWRITE
- Gumroad: https://ansariverse6.gumroad.com

Support: roomrewrite@gmail.com





## How to Use

**Free demo:** open `index.html` from this repository in your browser (single file, no signup, no install).

1. Open `index.html` from this repository in your browser — no signup, no install.
2. Pick your room type (living room, bedroom or dining room) and enter your room and furniture measurements.
3. Choose a layout (front legs on, all legs on, or floating) and compare the recommended rug size in the 2D diagram and 3D preview.
4. Check the walkway, door-clearance and rug-pad notes, then download the result image or copy the share link.
5. Want the full RoomRewrite systems? Ballwool: https://ballwool.com/shops/ROOMREWRITE · Gumroad: https://ansariverse6.gumroad.com

**Support:** roomrewrite@gmail.com
