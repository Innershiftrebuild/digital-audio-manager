# BookedStage — the full subscription service (Rich's scope, Dec 3, 2026)

The demo (demo/) is only the distance search — the storefront window.
The subscription service behind it holds the working musician's whole kit.
Rich named the components on Dec 3, 2026:

1. **Garage** — where your tools are stored. The home base of the service:
   the musician's gear and working materials live here.
2. **EPK** — the Electronic Press Kit: the packet that sells the act to a
   room (who you are, what you sound like, photos, songs, where you've
   played, how to book you). Rich's press kit (built Dec 2, 2026, sent to
   Music For Everyone and to Waters Retail Group) is his EPK in document
   form; in the service it lives as a profile the DAM can send.
3. **Equipment** — the equipment registry: what you own, what a room
   provides, what a gig needs. (Module exists: equipment.py.)
4. **Riders** — the rider generator: the act's requirements for a booking,
   produced per gig. (Module exists: rider generator.)
5. **Payment preference** — when the musician is paid: before the gig,
   after the gig, or other arrangement. Set in the profile so the booker
   knows before anyone shakes hands. It pairs against the room's practice
   the way content policy pairs — and the reviews' "pay as promised"
   field closes the loop afterward. (Named by Rich, Dec 3, 2026.)
6. **Relationships** — who you know at each room: the booking person, the
   host, who vouched, your history there. (The demo's firsthand marks are
   the seed of this.)
7. **Signatures and email contact info** — signed confirmations/agreements
   kept on file (the vault; module exists: vault.py), and the email
   contacts the service sends EPKs, riders, and booking submissions to —
   "the right contacts," as the BookedStage page copy promises.

Venue matching (the demo) is the one component already standing in public.
The rest comes out with the full subscription service — accounts, storage,
and sending — per Rich's order: demo first, founder offer second, the pay
button last.

## File delivery — by link, never by heavy attachment (Rich, Dec 9, 2026)

"We can't just be dropping huge files into stranger's emails." Recordings
and EPK materials travel as links, not attachments — several links to the
music where it already lives (SoundCloud, for instance). Where a room
requires files, the avenue is a Google Drive or Dropbox request/link — the
musician shares a link, the room pulls what it needs. A link is the
default; a heavy attachment into a stranger's inbox is never the method.
