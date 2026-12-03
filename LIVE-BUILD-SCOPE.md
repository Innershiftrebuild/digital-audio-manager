# BookedStage — the live model: login & profile build scope

_Rich's go, Dec 3, 2026: scope the larger build for the live service —
"specifically target and modify." This document is the target. Nothing here
is built yet. In the demo, login appears only as a button in the top-right
corner that doesn't click (added Dec 3, 2026) — it marks where the door
will be._

## What this build is

The first working slice of the full subscription service (SERVICE.md):
a musician can **sign up, log in, and create a profile** — and the profile
is the garage: the checklist is the first thing he fills in, the EPK is
what the profile shows, the rider hangs on it.

## The pieces

1. **A Web Service on Rich's Render account.** The demo is a Static Site
   (fixed pages, no memory). Accounts need a program that runs and
   remembers — on Render that's a Web Service, a separate service beside
   the demo, which keeps running untouched.
2. **The program itself, in this repo.** The DAM's engine is already
   Python (venue matching, equipment, riders, vault). The live app is a
   small Python web program that uses those modules — the demo's matcher
   becomes the logged-in member's matcher, with the member's own home
   base and radius (any radius — Rich's ruling, Dec 3: the service
   supports greater than 30 miles, up to tour scale).
3. **A database** — where accounts, profiles, checklists, and venue
   knowledge are stored. Decision for Rich at build time: start with the
   simple built-in store (a single file the program keeps) or Render's
   managed database (sturdier, one more moving part).
4. **Accounts done plainly.** Email + password (passwords stored hashed —
   scrambled so even the database never holds the real word), a session
   cookie so a member stays logged in on his own device. No social
   logins in slice one.
5. **The profile (the garage).** Fields: act name, home base (town +
   coordinates picked from the town), what the artist plays (originals /
   covers / mixed), the artist's own PRO (ASCAP/BMI/SESAC/GMR — pairs
   against venue PROs), the garage checklist (working with / familiar
   with — the demo's two groups, editable), the rider (free text —
   "Bottled water" is the standing example), payment preference (paid
   before the gig / after the gig / other arrangement — set so the
   booker knows up front; pairs against the room's practice, and the
   reviews' "pay as promised" field closes the loop), EPK fields (one-line
   description, songs, hear/watch links, booking email, photo).
6. **The founder flow.** Signup counts founding members against the cap
   of 50 (decided Dec 2, 2026). Payment is NOT part of this slice — the
   Stripe Payment Link attaches at Rich's step 3, after the founder
   offer. Until then, a founding signup is a created profile marked
   "founder — payment pending," and the $9/month-for-life rate is what
   the profile carries.

## Steps, in order

1. Rich creates the Web Service in his Render account (his taps, guided
   — same pattern as the Static Site). **Cost decision first:** Render's
   free web services fall asleep when idle and wake slowly; a paid tier
   stays awake. Price to be verified on Render's own pricing page at
   build time — not assumed here.
2. Muse builds the program in this repo (new folder, e.g. `app/`),
   tested locally against the existing DAM modules.
3. First deploy: signup → login → profile creation → garage checklist
   saves and reloads. Verified live, the way the demo was.
4. The matcher moves in: logged-in members search from their own home
   base and radius; venue PRO/pay/firsthand data shared with the demo.
5. Founder counter goes live on the service (and can then be mirrored
   on the demo and the BookedStage page).
6. Later slices (not this build): EPK sending to contacts, rider
   generation per gig, relationships, signatures/vault, Stripe hookup
   for the founding 50.

## What it needs from Rich

- The hosting-tier decision (free sleepy vs paid awake) when we reach
  step 1 — his call, his card if paid.
- His rulings as fields come up (same pattern as the demo: he corrects,
  the build follows).
- One fresh word to start step 2. The scoping itself is done by this
  document.

## Size

The Nov 30 plan estimated 30–50 build hours for a paying beta shell.
This login-and-profile slice is the first portion of that — the
foundation the rest stands on.
