# Laux'rent — Luxury Concierge Platform

One brand, five lanes: **luxury estate rentals, exotic vehicle rentals, premium yacht
charters, luxury jet charters, and VIP nightlife services**. Guests pick the lanes
they need on the Experience screen, walk through each lane's flow to curate the
trip, and finish with one combined review, one confirmation reference, and one
downloadable trip summary. A personal concierge (Brian Gibbs) handles every request.

Built on the Bookit no-scroll flow system: one screen at a time, contact first,
itemized estimates, confirmation ref + downloadable summary. No card fields
anywhere on the site.

## Status

Tier 0 — front-end only. Requests persist to the browser's localStorage; there is
no backend yet (no sheet, no emails). Tier 1 wiring (one Sheet with lane tabs,
owner + guest emails) is the next step.

## Deploy

Static site — serve this folder as-is. No build step, no dependencies.

- `index.html` — the whole platform in one file (images inlined as data URIs).
- `assets/` — the five background videos (see below).

## Background videos

Each lane has its own video background, plus one for the home screen. The
Experience screen cycles through all five as a crossfade montage.

- `assets/laux-home-villa.mp4` — home screen (Mediterranean villa courtyard)
- `assets/laux-estates-kitchen.mp4` — Luxury Estate Rentals (dark luxury kitchen)
- `assets/laux-exotics-rolls.mp4` — Exotic Vehicle Rentals (Rolls Royce Dawn)
- `assets/laux-yachts.mp4` — Premium Yacht Charters (superyacht, aerial)
- `assets/laux-jets.mp4` — Luxury Jet Charters (private jet on the tarmac)

The videos are referenced from `index.html` by relative path (`assets/*.mp4`), so
the `assets/` folder must be deployed alongside `index.html`.
