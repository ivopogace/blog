---
title: OpenCode now starts sessions itself, so courier retires
summary: >-
  I deprecated opencode-courier, my plugin that let OpenCode sessions start and
  wake each other. OpenCode 2.6.0 does the core of that on its own, and a plugin
  that duplicates its host is a cost with no reason left to pay it.
date: 2026-12-17 21:00:00 +0000
published: false
---

[opencode-courier](https://github.com/ivopogace/opencode-courier) let a session
hand part of a job to a helper session, end its turn, and be woken when the
helper reported back, with no polling. I started it in early October. About ten weeks and 60
releases later, I marked it deprecated.

## What changed

OpenCode 2.6.0 ships its own tools for it: `subagent` for ordinary delegation,
and `opencode.session.create` and `opencode.session.prompt` for independent
sessions that message each other. A session can now start another, give it a
task, end its turn, and be woken by the other session's message. That was the
whole pitch of courier.

On the day I deprecated it, I first moved courier's pin to OpenCode 2.6.1, as I
did for every release. That bump fixed three breaks the new host caused, none
of them a bug in the plugin's code. It was routine work, and every OpenCode
release had asked for some of it.

## The test that settled it

Before writing the notice, I ran the round trip on plain OpenCode, with no
plugin and a local model. One prompt to the main session:

> Create a new independent session with opencode.session.create and give it
> this prompt: "Run `echo $((6 * 7))`. When you are done, send the number it
> printed back to the session that prompted you, with
> opencode.session.prompt." Then end your turn. When its message arrives, tell
> me the number.

It worked. That prompt is now in courier's README, as the way to do without it.

## What the host still leaves to you

Courier did more than the round trip, and the README says so. A started
session's permission request or question reached the person where they were,
a report carried a status and was asked for when a session ended without one,
and a whole tree of sessions could be listed, stopped and dropped as one.
OpenCode leaves those to the person.

They are real, but they sit around the round trip, not at its centre. Keeping
them meant following every OpenCode release for a feature the
host now has.

## What I took from it

A plugin's best outcome is that its host makes it unneeded. I [argued before]({{ '/posts/less-is-more-cutting-courier-to-8-tools/' | relative_url }})
that every courier feature is paid for on every request and every release, and
that argument does not stop at the last feature. The pin stays at 2.6.1, no
fixes are planned, and the last release keeps working there. I tested the
replacement with one prompt and one local model, not the trees of sessions
courier was built for, so whether the gaps above matter is for each user to
find out.
