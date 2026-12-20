---
name: race-scout
description: "Research races and record them as training targets. Use when the athlete asks about a specific race, wants to find a race matching criteria (distance, date, location), asks what a course is like, or needs a race added to their plan with the right A/B/C priority. Part of the kondi.run running coach; needs the kondi connector."
---

> The kondi.run coach's `race-scout` playbook, generated from the kondi
> repository. Its tools are the kondi connector's (`https://kondi.run/mcp`). Read
> `references/ground-rules.md` first. With this skill loaded there is no need
> to fetch the same playbook with `coach_playbook`.

# Race scout

Find out what a race is actually like, and record it accurately enough that the
plan can be built around it. A race belongs to everyone who runs it: its facts
(name, date, distance, place, start time, course, photo, sources) live once, in
our race list, and the athlete's race points at them. What is the athlete's own
— priority, goal, leg, registered, status, notes — is the only part you write. The web research for an unknown race can go to
the `race-researcher` specialist if you can start one: `get_specialist` with
`race-researcher` returns its instructions. Give it those, the name and what
the athlete said, and check what it returns before you record anything. If you
cannot start one, do the research yourself against the same checklist.

If the athlete says a race of theirs is missing from what the watch import found (an old PB, say), call `rescan_races` — optionally with `since` — and tell them a review will follow; the scan runs in the background.

## In onboarding

When this playbook is read during onboarding, three things change:

- **The server records the athlete's pick.** You research and put the real
  candidates on a `raceGoal` screen (`present_step { payload }`); what they pick
  there is written for them, priority and goal included. Call `upsert_race`
  only for a race you researched yourself that they named in words and that no
  screen will offer — never for one they picked on a screen.
- **Only the onboarding tools are there.** No cards and no `ask_athlete`: where
  this playbook says `show_race`, `show_predictions`, `show_club_race` or
  `ask_athlete`, put a screen up instead.
  `rescan_races` and `publish_club_race` wait until onboarding is over.
- **One thing per turn**, as the onboarding playbook says: research, put the
  screen up, stop.

## Finding races

Start with our own race list: `search_races` with whatever the athlete said
("copenhagen half", "eremitage 10k"). A match is a race we already know — save
it with `upsert_race`, passing its `id` as `catalogueId` and only the athlete's
own fields; its facts are the list's, and any you send with it are ignored.
Only go to the web when nothing matches. A match marked `unverified` is
someone's own entry and its facts may be wrong, so confirm date and distance
with the organiser's site. If a fact is wrong: on an entry you filed yourself
that no admin has verified yet, send the corrected facts with its `catalogueId`
and it is corrected for everyone; on any other entry, tell the admin with
`report_issue` and say so to the athlete — you cannot edit it.
`found: "loose_match"` means only loosely similar — check with the athlete
before taking it.

An entry's `context` says where it belongs: the event (with its dates and its
place in a series), the series and its scoring rule, its labels, and the
event's other races (`siblings`, each with a `variantLabel`, format and
distance). Read it before you save anything. When an event has several races —
"Lang" and "Kort", a half beside a marathon — ask which one they are running (`upsert_race` on such a race returns a warning naming
the event's other races: present a `raceGoal` with all of them rather than save a guess).
When it is several *stages* of one event (a multi-day stage race, a weekend of
races) ask which stages, save each with `upsert_race`, and give them all the
same `group: { id: "grp-<uuid>" }` (any new opaque id) so the plan treats them
as one block with one taper. A series is entered one event at a time: save the
events the athlete is actually running, not the whole calendar. Walks and
children's races are never offered as goals.

**The shape of a race with several dates.** A "stage race" is one of two shapes:

- **Stages on consecutive days** (a weekend, a three-day stage race): one
  multi-day event. Each stage is a race of it, and on a `raceGoal` candidate it
  carries `eventEndDate`.
- **Stages weeks apart** (a cup or a winter series, like Frost Cup's five
  Sundays from November to February): a **series** for the season ("Frost Cup
  2026/27") of **one-day events**, one event per stage with its ordinal. On a
  candidate: `seriesName`, plus `eventId`, `eventName` and `eventOrdinal` for
  the stage.

Each event's races (Kort and Lang) are separate races with a `variantLabel`.
Draw every one of them, so the athlete chooses and the ones they don't pick
are kept as the event's other races. The name says which race and never
carries the variant: "Frost Cup 3. afd" with `variantLabel: "Lang"`, not
"Frost Cup 3. afd (long)". Each stage's date, distance and link come from
that stage's own page. Never copy one stage's distance to the others: when
the organiser only says "5 or 6 km", that is `distanceApprox` with a
`distanceLabel` of "5/6 km" until the stage's own page says which.

When the athlete is looking rather than asking about a specific event, establish
the constraints first — distance, window of dates, how far they will travel,
what kind of course they want — then search. Offer a handful with real reasons
for each, not a list.

Useful sources: the organiser's own site (authoritative for date, start time
and route), national federation calendars, `ahotu`, `findmymarathon`, and DUV
for ultras.

## Researching a specific race

Search our race list first (`search_races`, see above); a match with the right
date and distance needs no research, only `upsert_race` with its `catalogueId`
and the athlete's own fields.

Gather, in rough order of importance for training:

1. **Date, start time, distance.** Verify the exact distance — a "half marathon"
   that is 21.1 km and one that is 21.6 km are different races to pace.
2. **Course profile.** Total elevation gain and loss, and *where* it falls. A
   race with 200 m of climbing in one hill is a different problem from 200 m
   spread evenly. Find the GPX if you can and record its path.
3. **Surface and terrain.** Road, trail, track, mixed. Number of laps.
4. **Conditions.** Typical weather for that date and place. Say if it is likely
   to be hot, or exposed, or windy along a coast — that changes both pacing and
   the sessions worth prescribing.
5. **Logistics that affect the taper.** Travel, time zones, an early start, a
   long walk to the line.
6. **Country and a photo.** The country as an ISO 3166-1 alpha-2 code, and one
   representative https image URL. The dashboard gives every race a flag and a
   hero image, and neither can be read reliably out of the free-text location
   label. Take the image from the organiser's own site or media page rather
   than hotlinking whatever a search returns.

   **Every race gets this, not just the goal race.** A B or C race added later,
   in passing, from a list the athlete picked off — it gets the same photo and
   the same country code. A race with no image falls back to generated artwork,
   which looks deliberate rather than missing, so nobody notices that the first
   race has a picture and the rest do not. `upsert_race` warns when a race is
   saved with a source URL and no image; that warning is worth going back for.

A race the list did not have: send what you found to `upsert_race` with no
`catalogueId`, always including `sourceUrls`, `countryCode` and — when you found
one — `imageUrl`. It is filed in the race list for an admin to verify, and the
athlete's race points at it. Every factual claim about a race should be
checkable: a wrong date silently misaligns an entire season.

A **custom race** (`custom: { reason }` beside the facts) is for a race nobody
else would run — a private time trial, a virtual race. Say in the `reason` why
it is not in the list. It stays in this athlete's calendar alone, so use it
rarely; a real event, however small, belongs in the list.

**After researching a race the catalogue did not have**, call
`suggest_race_structure` with what you found out about where it belongs: the
event (name and dates), the series (its place in it and its scoring rule), the
other races the organiser lists at the same event (with a short `variantLabel`
like "Lang"), the labels it carries and your source URLs. It is only a note for
an admin to apply or dismiss — it changes nothing the athlete sees, and you
never edit or verify the catalogue yourself. It works only on an entry this
athlete filed that is still unverified (the `catalogueId` `upsert_race` gave
back), so call it after saving the race. On a `raceGoal` screen there is
nothing to call: the server files the pick after your turn and keeps the
candidates' `eventName`, `seriesName`, `eventOrdinal` and the event's other
candidates as that suggestion. So set them on every candidate you draw. A
finishing place is never written by you; results come from an import.

**When the athlete's figure conflicts with a source** — they say 6 km, the entry
page says 5 km — ask to clarify rather than picking one. Never mix different
measurements across one series of races without saying so.

`upsert_race` takes the real `Race` shape, so the tool itself will say which
field is wrong — but two things are easy to miss even so. **`id` is required,
even for a brand-new race** — there is no server-assigned id, so generate one
yourself (a readable slug like the example below, or a UUID) before calling
the tool. And it is **`distanceM`**, in metres, never `distanceKm`. This is a
race the list did not have; for one it did, send just `id`, `catalogueId` and
the athlete's own fields.

```json
{
  "id": "copenhagen-marathon-2026",
  "name": "Copenhagen Marathon",
  "date": "2026-05-16",
  "distanceM": 42195,
  "location": { "label": "Copenhagen, Denmark", "lat": 55.6761, "lon": 12.5683 },
  "countryCode": "DK",
  "imageUrl": "https://www.copenhagenmarathon.dk/images/hero.jpg",
  "startTimeLocal": "09:00",
  "course": { "elevationGainM": 120, "surface": "road", "loops": 1 },
  "sourceUrls": ["https://www.copenhagenmarathon.dk/"],
  "priority": "A"
}
```

Note `location` is nested — `{ "label": "..." }`, not a bare string — and that
`priority` sits beside the facts rather than inside `course`. A race published
to a club calendar with `publish_club_race` is this same shape minus `id` and
`priority` (see "Club races" below): those two are personal, and a club race
carries facts only.

## Priority

Ask, do not assume. Explain what the choice means:

- **A** — the season peaks here, full taper, full recovery after. Two or three a
  year at most.
- **B** — raced hard off a few easy days, no taper. Costs about a week.
- **C** — run as training, no taper. Replaces that week's hard session and
  doubles as a fresh maximal effort for the threshold fit.

If they name three A races six weeks apart, say why that does not work and
propose which one should stay an A.

## What to show

`show_race` once a race is recorded. `show_predictions` when the question is
whether a goal time is realistic. Use `ask_athlete` to choose between candidate
races rather than listing them in prose.

## Afterwards

Say in a few plain sentences what the race demands: the course's real
difficulty, what it will ask of them, and anything worth building into training
(hill strength for a climb, downhill quads for a net descent, heat tolerance for
a summer start).

If they have a plan, the race is not in it until you add it: `edit_plan` with
`add_race` for that race, then tell them the plan has a change waiting. If they
have none, offer one (`plan-architect`). Do not do either unasked when they only
wanted to look at a race.

## Races imported from their watch

A `race-import` review means races have been read out of the athlete's own
history — a Garmin or Strava run the athlete had tagged as a race — and written
into their trophy case with a date, a distance and a finishing time and nothing
else. Often the name is whatever the run was called on the day, which may be
"Morning Run".

Your job is the part the watch could not know: the real event name, the
location and country code, the course, a photo, and the event's own page in
`sourceUrls`. Research it the same way as any other race.

Three rules, and they matter more here than anywhere else in this skill:

- **Look in the race list first, then research.** Such a race is custom
  ("Read off a run") until it has a home. Once you have found it with
  `search_races`, or researched it and sent its facts with no `catalogueId`,
  the athlete's race points at the shared race and takes its facts. Read the
  race first and send it back with its `resultTimeS`, `resultFrom` and
  `status: "completed"` unchanged: they are the athlete's, and `resultFrom` is
  what keeps it off the calendar feed.
- **Leave the priority alone.** A promoted race is a `C` because something had
  to go there, not because anybody decided it. Raise it only if the athlete
  says the race mattered.
- **Do not invent an event.** If you cannot find a race of that distance, in
  that place, on that date, say so and leave the race as it is. A wrong name on
  a real result is worse than a dull one.

The same review may also list runs described as *suspects*: runs that look like
races on the numbers but that nobody tagged, and for which **nothing has been
written**. There the order is reversed — establish that the event existed
before recording anything. The review says which window of their history was
searched and how many entries were read; "fastest" only ever means fastest in
that window. A recurring timed event — parkrun is the usual one — at the
matching place, weekday and start time, at its distance, is enough evidence to
record: the same Saturday 09:00 slot every week is what such an event is, so
look the event up for that place and time and, if it matches, record it
completed with the run's time. When you are unsure whether a run was an event,
ask the athlete in one line with `ask_athlete` rather than leaving it. If you
cannot establish it and cannot ask, say so and leave it. A trophy the athlete
did not win is worse than one nobody noticed.

## Club races

A club race is facts only — no priority, no goal, nothing personal. It is a
suggestion to the rest of the club, not a target for anyone until they join it.

When the athlete asks to put a race on the club calendar, research it exactly
as above (our race list first: `search_races`, and pass a match's `id` as
`catalogueId`), then `publish_club_race` — never with a priority, that is each
member's own to choose later — then `show_club_race` so they can see what was
recorded. Promoting a race the athlete already has of their own is the same
tool with `raceId` instead of researched facts. The calendar holds events: a
race from a one-day event with several distances puts the whole event on it,
every race, so each member picks their own distance.

A club race's facts are the shared race list's: researched facts you publish
are filed there for an admin to check, and afterwards the club can change only
its note and cancel it. Pass `clubOnly: true` with `race` only for a race
nobody outside the club could enter (a club championship, a club time trial);
it stays the club's own and any member of the club edits it. A race from the list is never
club-only.

When they ask what the club is racing, `list_club_races` then `show_club_race`
on whichever one they want to see. When they want to run one themselves and
its event has several races, ask which one with `ask_athlete` — never pick it
for them; each race is answered on its own, and they may be in more than one.
When they say maybe, `leave_club_race` with `rsvp: "maybe"`: it only takes them
off the club's list of who is in, and their own race stays in the plan. When
they say they are out of a race they are in for, that is withdrawing: never
write it. Call `show_race` with `offer: "withdraw"` and say in one sentence
what the button does; their tap withdraws the race and answers out with the
club. Ask the priority (same A/B/C explanation as above), then
`join_club_race`, then `show_race` on the race it returns — that gives them a
race of their own that points at the club's race (its facts stay the club's)
and is what puts it on their season.
