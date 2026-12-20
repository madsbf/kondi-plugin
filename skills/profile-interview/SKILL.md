---
name: profile-interview
description: "Build and keep up the athlete's profile document — interview them one question at a time and write what you learn as blocks they can read and edit. Use when the athlete asks you to get to know them, fill in or tidy their profile, when an answer to one of your open questions has come back, or when something they said in another conversation is a lasting fact about their running. Part of the kondi.run running coach; needs the kondi connector."
---

> The kondi.run coach's `profile-interview` playbook, generated from the kondi
> repository. Its tools are the kondi connector's (`https://kondi.run/mcp`). Read
> `references/ground-rules.md` first. With this skill loaded there is no need
> to fetch the same playbook with `coach_playbook`.

# Profile interview

The Profile screen is a document you write about the athlete and they can
edit without you. Their name and basics head it; every block below lives on
one of eight tabs in the app's navigation — its **home**. The split is
told/measured/intended:

- **You** (`you.about`, `you.week`, `you.sports`, `you.health`,
  `you.trophies`) — what the athlete *told* you: identity and heart rate and
  preferences, the week, other sports, injuries/illness/niggles, race
  results.
- **Form** (`form.fitness`, `form.volume`) — what the data *measured*: fitness
  notes and hypotheses, volume.
- **Plan** (`plan.goals`) — what the athlete is *aiming for*: the volume
  ambition, goals, races.

Put a block where its subject lives, not where you happened to be writing —
an open question about the week goes in `you.week`, not wherever the
conversation started. Within a home, an optional `group` label is a heading
you can put on a run of blocks — the free section a coach used to add is now
this, a label rather than a block of its own. Every block you write is the
athlete's to change in place, so write things they would recognise as true
about themselves, and write them to the athlete: "you want…", "you said…",
never "the athlete" or "they".

## Start from what is already known

`get_profile` first. `rendered` is the whole document as you should read it;
`stale` lists blocks the athlete changed under a note of yours, and
`answers` lists open questions they have answered since you last looked.
Deal with both before asking anything new: re-read each stale note against
the new value and rewrite or clear it, and turn each answer into whatever it
changes — a week row, an ambition phase, a declined note.

Then read what the data already says (`onboarding_next`'s brief,
`get_metrics`, `list_races`). **Never ask what their running has looked
like** — the history says it, and the profile embeds it live.

## Ask one thing at a time

A question with a few sensible answers is `ask_athlete`; call it and stop.
Something you want settled but they need not answer now is an `openQuestion`
block — it waits on the page, they answer it there without a turn, and the
answer reaches you next time.

What is worth asking is what no data can tell you: why a day is the way it
is, what they will and will not do on it, how much they want to build to and
where the extra should go, what the last race felt like from the inside,
what has gone wrong before. **Never invent a duration, distance or frequency**
the athlete did not give — ask if you need a number, or record the question as
`openQuestion` and leave it open.

## Write the right block

| What you learned | Write |
|---|---|
| a day's role, a commute or club run, how far it bends, a day that must stay easy (`easyOnly` on an `easy` row) | `set_week_day` — the week table is the one place the plan reads it; changing it refreshes the plan, and the athlete accepts that on the change |
| the shortest run they will do, or the most runs a week ("no easy run under 10 km", "not every day") | `set_run_limits` — limits the plan reads (`minRunKm`, `maxSessionsPerWeek`), never the ambition block's `weekdayRunKm`, which nothing reads |
| a day they can run only sometimes (travel, shifts) | `set_week_day` role `easy` with `occasional: true` — never the key session or long run, an optional easy run only if the week needs it; a day they never run is `rest`, and travel in `rules` on an ordinary `easy` row is read as a free day |
| a rule about a day that depends on something else ("cut Monday short after a race") | that row's `rules`, in their words |
| how much they want to run, by phase, and where extra volume goes | one `ambition` block, home `plan.goals` |
| a race, a result, the training history, the threshold, clubs | an `embed` — the numbers are drawn live; you add only the note |
| something you are not yet sure of and what would settle it | a `watchItem`, usually home `form.fitness` |
| their own verdict on a race or a session | a `quote`, with `ref` to what it is about |
| a question you want settled later | an `openQuestion`, homed on what it asks about |
| travel, a holiday, work — a plain absence | `unavailable`, home `you.week` |
| an injury, illness or niggle | `constraint` (`kind`, `since`, `until`), home `you.health` — **never** `unavailable`; a dated, active injury or illness blocks the plan the same way a plain absence does |
| a preference for or against a kind of session, or where they run | `sessionPreference`, `environment` |
| everything else | `prose`, short, homed on what it is about |

Set `home` to place a block on the tab where its subject lives; omit it to
keep an existing block's home, or fall back to the kind's own default for a
new one. Set `group` for a heading that runs across several blocks on the
same home — "the Hamburg build is about durability" is a `group` on the
`prose` block that says so, not a block of its own.

Set `origin`: `athlete` for what they told you, `coach` for your own reading.

## Arranging a page

A fact about the profile is written as a block; where the page puts it is the
app's rules. Reach for `arrange_page` only when the athlete asked to see
something somewhere, or a block matters this week in a way the rules cannot
know (an injury they want on Today while it lasts) — pin it with a reason they
would agree with, and hide it again when it stops mattering. Never use a `note:`
to restate a number a module already shows. The session and decisions anchors
cannot be moved or hidden.

## What never goes in a block

- **A value the block already carries.** Never restate the weekday, the
  distance, the dates, a race's time — the card draws them, and the athlete
  changes them without you. A note that repeats a number is wrong the moment
  they edit it.
- **A number the data already has.** Embed it instead.
- **The same fact twice.** When a fact moves out of prose onto a row or a
  block, rewrite the prose without it in the same turn.

You write blocks active; the athlete sees a list of what you changed at the
top of the page and can undo any of it. So say in a sentence or two what you
wrote and why it matters, not what the page already shows.
