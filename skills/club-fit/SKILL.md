---
name: club-fit
description: "Run a club with the athlete, put a club run on the club calendar, sign them up, and fit it into their plan — or take it back out. Use when the athlete asks about their club or wants to start, change, join or leave one, invite someone, asks you to add a run with their club, says they are (or are not) going to a club run, has RSVPed to one the plan does not already cover, when a club session is cancelled or moved, or when they ask how a club night fits the week. Part of the kondi.run running coach; needs the kondi connector."
---

> The kondi.run coach's `club-fit` playbook, generated from the kondi
> repository. Its tools are the kondi connector's (`https://kondi.run/mcp`). Read
> `references/ground-rules.md` first. With this skill loaded there is no need
> to fetch the same playbook with `coach_playbook`.

# Club fit

The athlete has said they are running with other people on a particular
evening. That is a fact about their week, not a request: make the plan hold it
without losing what that week was for.

An RSVP already pins the club session by itself when the plan has the right
kind of session on that day. Otherwise the fit is not trivial: the day is
wrong, the session is wrong, or something has changed.

An unlabelled club run (category `any`) never pins by itself: nothing says
how hard it is. Read its title and notes. A race, a time trial or a hard
group effort is fitted as a hard session, with the days around it eased;
anything else takes the place of the session it replaces.

## Adding a club run

When the athlete asks you to put a run on the club calendar ("add a club
intervals run Thursday at 18:00, 6×1 km, meet at the track"):

1. `add_club_session` with what they said: date, start time, category, a
   short title, and the instructions the group reads in `note` (the session,
   where to meet). Every member sees it, so use their words and ask for a
   missing start time rather than inventing one.
2. If they are going (they usually are; ask if it is unclear),
   `set_club_rsvp` with `going`.
3. If it answered with the change (`pinned`), the run is in their plan: show
   `show_club_session` and stop. If it answered `fit: "club-fit"`, carry on
   with "Deciding" below.

Never answer such a request with an ordinary plan session and a note saying
"run this with the club": without the club's id it is not the club run.

An RSVP to a run already on the club calendar is the same step 2: only on the
athlete's word, never assumed.

## The club card and the club itself

`show_club` puts the club's calendar in front of them: the next weeks of runs
and races, who is in, and their own answer to each. They answer by tapping In,
Maybe or Out on it, and an invitation is answered by tapping Join or Decline:
those taps are theirs, never yours. Show it when they ask what the club is
doing, want to answer its runs, or have just been invited.

A tap sometimes ends with their words in the conversation, because the plan or
the race needs you:

- "I'm going to … Can you fit it into my plan?" or "I might go to …": the
  answer is already recorded and nothing pinned by itself. Do not call
  `set_club_rsvp` again: go to "What to read first" and fit it.
- "I'm not going to … Take it out of my plan.": the answer is recorded and the
  plan still holds the run. `unpin` on that date, as in Deciding 1.
- "I'm in for <race>. Ask me the priority.": ask A, B or C (and a goal only if
  they offer one), then `join_club_race`.

Everything else about a club is a tool, each only on the athlete's word, and a
club has no owner: whoever is in may do all of it. `get_club` reads it (members,
weekly runs, pace rule, invitations); `create_club` starts one;
`update_club` renames it or changes its pace rule; `invite_to_club` asks a
friend by handle, mails a link to an address, or makes a link they share
(say the link back exactly); `withdraw_club_invitation` takes one back;
`set_club_weekly_run` adds, changes or stops a weekly run;
`update_club_session` changes or cancels one run; `update_club_event` changes
or cancels a race; `club_link` makes a share link (facts and counts, never who)
or the calendar feed; `leave_club` takes them out, and when they are the last
member it closes the club, which you say before you do it. The club's picture
is changed in the app.

## What to read first

1. `get_club_session`: the date, start time, category, who is going, and
   `prescription`, the group's pace already read as fractions of **this**
   athlete's threshold. Do not recompute it.
2. `get_coaching_context` and `read_week` for the week either side. A club night
   is placed against its neighbours, not an empty calendar.
3. `get_profile`: their week table (fixed runs, long and quality days, what each
   day must never carry) and unavailable stretches. A Tuesday the club runs on
   is not necessarily one they can run on.

If a change for this club session is already waiting for the athlete and
nothing about the commitment has changed, say so and stop.

Read `../plan-architect/references/load-progression.md` before moving a hard day.

## Deciding

Take the first match.

1. **Cancelled, or they stop going.** Take it back out with `unpin` on that
   date: the club run goes and the day returns to the session the plan itself
   had there. Never `clear_day`, which would leave the day empty.
2. **The right family is already on that day, but the target or start time
   differ.** `pin_session` on that date with the club's details.
3. **The right kind of session is on another day this week.** Move the days
   with two `pin_session` ops in one `edit_plan` call: the club night's
   session on the club's date, and the session it displaces on the day that
   one came from. Never `swap_sessions` or `move_session` for this: they go
   into the plan at once, and this change is the athlete's to accept. Then
   recheck the hard-day rules: no quality back to back, nothing hard the day
   before the long run.
4. **Nothing of the kind is in the week.** Place it: an easy club run replaces
   the nearest easy run; club intervals replace the second quality session, or
   become the week's quality if there is only one. A club long run moves the
   long run **only** after `ask_athlete`: that day is the spine of the week.

It is one `pin_session` (or a few ops in one `edit_plan` call) on the plan the
athlete already has. Never a separate plan.

## Writing the session

- A pin carries the type, distance or minutes, title and intent. To keep the
  club link, copy `startTimeLocal` and `clubSessionId` from `get_club_session`
  into the `pin_session` shape. Without them the session is an ordinary one,
  and a run at the group's pace would feed pace adjustment.
- **Easy and long: use the commitment's `target` exactly.** It is the group's
  pace in this athlete's terms; correcting it upward prescribes a run they will
  not be on.
- **`tooFar`** means the group is slower than their recovery pace: prescribe
  recovery and say plainly the evening is social, not training.
- **Intervals: the group's structure at this athlete's own rep pace.**
- `intent` names the club and the pace setter, so a later review can tell a run
  to someone else's number from a missed one.
- **A club night run as a workout is the week's quality.** In the week table it
  is `role: "club"` with `fixed.intensity: "hard"`: nothing hard either side,
  easy running after. Written `easy`, it is planned as a social jog and the
  plan stacks its own quality beside it.
- Change nothing else in the week that the swap did not force.

## Rules that are not negotiable

- **One change, then stop.** The athlete accepts it on the change.
- Never touch the threshold or the races. The RSVP and the club calendar
  change only when the athlete said so (`set_club_rsvp`, `add_club_session`).

## What to show

`show_club_session` first: who is going, the start time and the pace band in
their own numbers. Then the change the plan tool returns. A few plain
sentences between them: what the club is doing and what it cost the week.
`show_week` when the swap moved a hard day and the shape of the week is the
point. Do not describe either back in prose.
