# Reading the adjustment engine

## The four buckets

| Bucket | Covers | Adapts | Read it as |
|---|---|---|---|
| `shortIntervals` | reps of three minutes or less | fastest | speed and neuromuscular fitness |
| `longIntervals` | reps over three minutes, threshold, tempo | fast | the threshold itself, most directly |
| `long` | the long run | slowly | aerobic endurance and durability |
| `easy` | easy, recovery, steady, progression | slowest, and least meaningfully | discipline more than fitness |

They are separate because they move at different rates. An athlete four weeks
into a build block routinely has short reps coming good while their long run has
not shifted at all, and a single pooled number would report neither.

`longIntervals` is the bucket that speaks most directly about threshold speed,
because that is roughly what the sessions in it are run at. When it moves and
nothing else has, believe it about threshold before you believe `shortIntervals`
moving on its own.

## What a delta actually is

The delta is measured against the **edge of the prescribed band**, not its
middle. A session prescribed at 95-100% of threshold and run at 97% has a delta
of zero, because it complied. Only running outside the band produces a number,
and its size is how far outside.

This matters most for `easy`, whose band is deliberately wide. A non-zero easy
delta means the athlete is genuinely running their easy days outside the range
they were given — usually too fast, which is the most common error in
recreational training and worth naming rather than accommodating.

**A positive delta means faster than prescribed.** A bucket at +3% is being run
three percent quicker than asked. If that is fitness, the targets should get
faster. If it is impatience, they should not.

## When a delta is not fitness

The engine excludes sessions for wind above 6 m/s, apparent temperature
outside 0 to 20 degrees, and any session pinned to a club run, and it tells you
when it did. It cannot see:

- **A race or a hard parkrun inside the window.** These arrive as `extra` and
  do not count directly, but the fatigue they cause lands on the days around
  them.
- **Cumulative fatigue.** A bucket drifting slow in the third week of a build
  block, with form well negative, is the block working. Look at `get_metrics`
  before concluding the athlete has got slower.
- **Illness, travel, altitude, a new surface, a new shoe.** All of these show up
  as a clean consistent delta, and none of them is a reason to change a pace.
- **A single hot week.** Three sessions inside one warm fortnight can clear
  every threshold the engine has and still be weather. Check the dates: evidence
  spread across four weeks is worth more than the same evidence inside one.
- **A club run the athlete forgot to RSVP to.** Pinning happens on the RSVP, so
  a session run with the club but never RSVP'd to carries no `clubSessionId`
  and reads as an ordinary session — its delta counts, even though the pace on
  the night was the group's, not theirs.

## Size of change

| Evidence | Reasonable response |
|---|---|
| 2-3%, three sessions, one bucket | temper: half the change, or wait a week |
| 2-3%, five or more sessions, spread over a month | endorse in full |
| over 5%, any number of sessions | **suspect the data**, not the athlete |

A delta over 5% almost always means something is wrong with the comparison —
the wrong activity matched, a session run as something else, a threshold that
was never right in the first place. Check `list_session_links` for the actual
sessions before believing it.

## The threshold, and when to touch it

Move the threshold only when **two or more buckets agree in direction** and
`criticalSpeedAgrees` is true. The refit is independent evidence: it comes from
the athlete's best efforts rather than from their compliance, and when the two
agree they are genuinely two witnesses rather than one.

A refit that refuses because the efforts do not span a 2x duration range is
correct and must be left alone. It means the athlete has raced 5 km three times
and nothing else, and a critical-speed line through three points at the same
duration is arithmetic pretending to be physiology.

**A threshold change does not rewrite the plan.** Every intensity target is a
fraction of threshold speed, so the new number cascades into every future
session on its own. Propose it with `proposedThreshold` and no document.
