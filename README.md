# Kondi for Claude

Kondi (https://kondi.run) is a running coach. It builds a training plan for your
race or your season, reads the runs you do from Garmin Connect, COROS or Apple
Health, and changes the plan with you in conversation. This plugin brings that
coach into Claude: in chat on the web, desktop and mobile, in Cowork and in
Claude Code.

## What is in it

- **The kondi connector**, the remote MCP server at `https://kondi.run/mcp`. You
  sign in with your Kondi account the first time Claude uses it (OAuth; an
  e-mailed code, no password). Its tools read your training and change your
  plan; its cards draw the plan, a change to accept, your races and your
  settings inside the conversation.
- **The coach's playbooks** as skills: `athlete-onboarding`, `club-fit`, `coach-chat`, `plan-architect`, `profile-interview`, `progress-review`, `race-scout`, `session-review`.
  Claude loads one when your message matches it. They are the same playbooks
  the coach uses in the Kondi iPhone app and in ChatGPT, generated from one
  source, with the coach's ground rules beside each in
  `references/ground-rules.md`.

## What it runs, sends and fetches

Nothing runs on your computer: there are no scripts, hooks, commands or local
servers. Claude talks to one address, `https://kondi.run/mcp`, and only through
the connector's tools. What a tool call carries (your answers, a change you
asked for, a race you named) goes to Kondi and is stored there with your
training, as it is when you use the iPhone app. Your conversation itself stays
with Claude under your own account's terms; Kondi sees only the tool calls. The
cards fetch nothing from anywhere.

You never accept a plan change in words: the change waits on its card until
you press Accept, and the model cannot press it for you.

## Install

In claude.ai or the Claude desktop app, add Kondi from the directory. In
Claude Code:

```
/plugin install kondi --marketplace madsbf/kondi-plugin
```

## Getting an account

Kondi is invite-only while it is tested with a small group of runners. An
invitation's link or its `KND-XXXX-XXXX` code lets you sign in from Claude.

## Privacy and terms

- Privacy policy: https://kondi.run/privacy
- Terms: https://kondi.run/terms
- What the tools do: https://kondi.run/docs
