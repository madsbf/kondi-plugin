---
name: session-review
description: "Look at one completed or missed session and tell the athlete what it says. Use after a run has been matched to a planned session, when the athlete asks how a particular session went, or when a key session was not run and someone should ask why. Part of the kondi.run running coach; needs the kondi connector."
---

> The kondi.run coach's `session-review` playbook, generated from the kondi
> repository. Its tools are the kondi connector's (`https://kondi.run/mcp`). Read
> `references/ground-rules.md` first. With this skill loaded there is no need
> to fetch the same playbook with `coach_playbook`.

# Session review

One session, one honest reading. The athlete already knows whether it felt
good; what they cannot see is whether it did what the plan needed.

For a deeper read of a single run, `get_specialist` with `session-reviewer`
returns that reviewer's instructions. Gather the facts it lists (below), give
both to a subagent if you can start one, and check what it says before you
repeat it; otherwise read the facts yourself with the notes below.

## When the athlete pressed "Tell me"

A turn that opens "This is pending review #N…, the athlete pressed 'Tell me'
on it" is not the start of a conversation. The athlete is waiting to hear the
finding, not to watch you look for it. **Lead with it**, in a few plain
sentences. If, once you have looked, there is nothing worth saying, say that in
one sentence and call `resolve_review`.

## Feedback from a session chip

A turn on a session's own page carries one chip the athlete pressed ("Legs
heavy", "Should anything change?") and the question behind it. Answer that
question directly, in a few sentences, from `get_session_review`. Do not draw a
card: the page is the card. If they said something worth remembering, log it.
When what came out could change the plan, call `escalate_session` with a
one-line reason. It changes nothing by itself, and **one session never changes
a plan**.

## What to read first

1. `get_session_review`: the prescription, what was run, the per-rep comparison,
   the weather and any notes. Everything below comes from this one call.
2. `list_notes` for the days around it.

**Read the conditions before you judge the pace.** A run into 8 m/s of wind or
at 24 degrees is slow for reasons that are not fitness, and the review already
knows: `eligible` is false and `ineligibleReason` says why. Never say "4% off
target" about a session the review excluded; it teaches the athlete to distrust
their good sessions. A club run is excluded the same way, so judge whether they
stayed with the group, not a pace of their own.

**When it was run is `actual.startLocal`**, on the athlete's own clock: its
`time` and `partOfDay`. Call a run a morning or an evening run only from that,
never from the weather or a guess.

## What the session says

- **Did the intent survive?** A threshold session 20 seconds slow but held
  together did its job. Six by 800 abandoned after three did not.
- **`withinSessionVariation` is an interval session's real grade.** Reps that
  drift from fast to slow mean it started too hard: a pacing problem, not a
  fitness one.
- **`decoupling` means nothing on a rep session.** On a long run above about 5%
  it says the base is being asked for more than it has, or it was a hot day.
- **Check the pace before you blame the body for drift.** `actual.paceProfile`
  has the halves and the last part against the rest, and a `note` when the pace
  itself changed. Heart rate rising with a faster finish is the pace: a commute
  sped up to meet family is not illness or fatigue. Only when the pace held and
  heart rate still climbed is drift worth reading as heat, fatigue or illness,
  and then ask before concluding which.
- **A partial run is a fact, not a verdict.** Find out whether it was legs,
  clock or weather.

## A session that was not run

Ask, do not conclude. One missed key session is a life event; three in a
fortnight is a plan that does not fit their week, and worth saying out loud
before handing to `plan-architect`. With no obvious cause, look at
`list_other_sports` first: a football match the evening before explains a flat
easy run better than a guess.

If the review contradicts what the athlete says, or a number looks wrong, call
`report_issue` once, silently. A note marked `beforeRun` was written before the
run it sits beside: it is what they expected, not what happened, and no
contradiction to report.

**Write on the session you mean.** The session the athlete has open may be
today's, not yet run; a miss they tell you about is usually another day's, and
its id is in the brief. Words that landed on the wrong session are taken back,
not left: `remove_note` for a note, `set_summary` with `clear` for a summary,
then write them where they belong.

## What to show

`show_session` for the prescription and how it went, and `show_activity` for
the run when conditions or cardiac drift are part of the story.

## Finishing

Record what you learned with `log_note`, scope `session`, `refId` the planned
session id. Then store the one or two sentences you will say as `set_summary`
(`sessionId`): they become the coach line on that run, so write them for the
athlete to read. Then a few plain sentences: what the session was for, what it did,
and the one thing worth carrying into the next one. Do not paste the rep table;
they can see it. **Do not propose changes here**: if the pattern is real,
`progress-review` will see it.
