# BookedStage — the DAM demo

A single page (`index.html` plus one local hero illustration,
`daisy-night.webp` — no external dependencies; open it in any browser,
phone included) that demonstrates the DAM's venue matching for one specific
working performer.

## The musician it is built for

Built for the musician who has finished recording and now seeks the gig.
The DAM begins where the DAW ends. This demo runs from a home base of
Lancaster, PA, working radius 30 miles. The page opens at exactly
that radius, with the artist category set to Originals.

## What it does

- A radius slider (5–50 miles) and an artist content-category selector
  (Originals / Covers / Mixed).
- The list is sorted by distance, nearest first. Distances are straight-line
  (haversine) miles from Lancaster center (40.0379, -76.3055), computed from
  each room's town or street coordinates.
- Filtering mirrors the real engine's pairing rule
  (`DAMVenueMatcher.content_fits` in `venue_matching.py`, v2.1): an originals
  artist never matches a covers-only room, a covers artist never matches an
  originals-only room, and a mixed artist fits any room.
- Rooms whose content policy is not yet published still show, labeled
  "Policy not yet published — fit not confirmed" — they are never presented
  as a confirmed fit.

## Preview sections

Below the performer profile, the page carries three static preview sections —
tastes of the full-service components recorded in `../SERVICE.md`, shown with
the demo performer's own material:

- **The Garage** — a checklist in two groups, "Working with" and "Familiar
  with": the kit he carries (acoustic guitar, soft gig bag, capo, tuner,
  spare strings, fingerless gloves, tip jar, bottled water; PA system and
  microphone & stand unticked) and the work he knows (playing unplugged,
  outdoor busking, open mic nights, originals and covers, playing for tips).
- **The EPK** — a sample act profile card for Busker One: his line, his
  songs, and his hear / watch / book links. Simple on purpose — the EPK is
  the act, not the equipment.
- **The Rider** — what the act needs from the room. His whole list:
  "Bottled water."

In the full service, each of these lives in the member's own profile; here
they are fixed previews only — nothing on the page is editable or stored.

## The listing rule

Every room on the page is a real room, verified on Dec 2, 2026. Two carry a
firsthand mark — Tellus360 (Lancaster) and Fig & Barrel Pub (York) — because a
working busker is recorded as having played them (their open mics — open mic
sets, not paid gigs; no paid booking is claimed for any room on the page —
where originals and covers share the night; that firsthand record is also the
basis for their "mixed" content policy). Every other room is labeled
"Candidate — unverified," per the settled BookedStage rule: candidates stand
marked unverified, and a room earns trust only from a named firsthand vouch by
a musician recorded as having played it.

Pay is shown where a room has published it or a musician knows it firsthand.
Three rooms carry "Pays — amount not published" on Rich's firsthand knowledge
(Dec 3, 2026): Tellus360, Annie Bailey's Irish Public House, and American Bar
& Grill pay performers — mainly touring musicians and local bands; the
amounts are unknown to him and no amount is claimed. Everywhere else the card
reads "Not published." Dog policies are likewise unpublished for every room
in this demo — the card reads "Not published — ask the room." Nothing on the
page invents a pay figure, a content policy, or a dog policy.

Every card also carries a **PRO affiliation** line (added Dec 3, 2026): the
venue's performing-rights organization — ASCAP, BMI, SESAC, or GMR. It is a
first-class field for the same reason pay is: for a musician playing
originals, a room licensed with his own PRO is where his songs earn their
performance royalties. Tellus360's reads ASCAP, on Rich's knowledge; every
other room's is unpublished. In the full DAM, PRO pairs against the artist
the way content policy does — an ASCAP writer's originals belong in
ASCAP rooms.

## The rooms (16)

Firsthand: Tellus360 (Lancaster, 0.1 mi), Fig & Barrel Pub (York, 23.0 mi).
Candidates: Annie Bailey's Irish Public House (Lancaster, 0.1 mi),
Zoetropolis Cinema Stillhouse (Lancaster, 0.2 mi), West Art
(Lancaster, 0.9 mi), American Bar & Grill (Lancaster, 1.2 mi), Phantom Power (Millersville, 4.0 mi), Bulls Head Public
House (Lititz, 8.2 mi), Columbia Kettle Works (Columbia, 10.5 mi), Bube's
Brewery (Mount Joy, 11.6 mi), McCleary's Public House (Marietta, 13.3 mi),
Moo-Duck Brewery (Elizabethtown, 17.9 mi), Holy Hound Taproom (York, 23.1 mi),
Tröegs Independent Brewing (Hershey, 25.0 mi), The Englewood (Hummelstown,
25.5 mi), XL Live (Harrisburg, 33.3 mi — outside the 30-mile working radius,
in the list so the slider has something to exclude).
