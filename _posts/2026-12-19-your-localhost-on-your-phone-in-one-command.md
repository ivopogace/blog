---
title: Your localhost on your phone, in one command
summary: >-
  I built ai-sdlc-preview, a skill that puts the app my agent is building on a
  link I can open on my phone. I use it like a stranger would and say what bugs
  me, and every complaint comes back as an issue my agent can fix. It works
  from a cloud VM too, with nothing hosted.
date: 2026-12-19 12:00:00 +0000
published: false
---

My coding agent is fast at writing code. It checks its work with tests and a
headless browser, and that tells it whether the code works. It does not tell
me whether the app feels right in my hand, on a phone, used the way a stranger
would use it. Getting an app from localhost onto a phone usually means a
deploy, a staging server, or setting up a tunnel by hand.

It gets worse when the agent works in the cloud. In a cloud session of Claude
Code or Codex, the app runs in a VM I cannot open in a browser at all. The
code is there and the tests pass, but I never see the app until I host it
somewhere.

## One command

So I built a skill for it. I type `/ai-sdlc-preview` and, within a minute, I
have a link. The agent finds how the repository starts, from its README or its
scripts, for any stack and any port. It starts the app, puts it behind a random
[OpenTunnel](https://github.com/anomalyco/opentunnel) link, and checks that
link from outside before handing it to me.

```
/ai-sdlc-preview             find how this repository starts
/ai-sdlc-preview frontend    start the app in that folder
/ai-sdlc-preview 3000        it is already running on 3000
```

## Say what bugs you

Then I just use the app and talk, in plain words: "the sign-up button does
nothing". The agent reproduces it on the same link, finds the line that
causes it, and gives me a straight verdict: a bug, a design critique, or
"couldn't reproduce, here's what I tried". Each comes with one change that
fixes it properly.

When I say I'm done, the link dies for good, and every finding is waiting as
an issue with a check that fails today. That is what makes it more than a
tunnel. The issue goes straight into one of the
[ai-sdlc](https://github.com/ivopogace/ai-sdlc) delivery loops, which proves
the check red, makes it green and hands back a merge-ready pull request. After
the merge I preview again and watch the fix work on the same phone.

## Works from a cloud VM

The link goes out from wherever the agent runs, so the VM does not need to
be reachable. Its network only has to allow `opentunnel.xyz`. I read this very
post as a draft that way: a cloud session of Claude Code served the blog with
the draft in it, and the preview link let me read it from anywhere, with nothing hosted.

## The boring parts are a script

A public link from my laptop has to be handled carefully, so the agent does
not handle it by hand. A helper script runs the app in its own process group,
gives each repository its own tunnel so one I already run is never touched,
and only calls a session closed once the URL stops answering. If the agent
never gets to the end, a watchdog closes the link after four hours. The
README also spells out what the relay can see, and what that means for the
GDPR before you share a link with anyone else.

## Try it

It needs nothing installed. The tunnel's CLI is fetched on first use, outside
your project. In Claude Code:

```
/plugin install ai-sdlc-preview --marketplace ivopogace/ai-sdlc
```

In OpenCode, add the ai-sdlc repository to your plugins. It has been tested
with unit tests, a mutation check and three live runs with one model, the last
of which passed every check in 56 seconds. I have tried the cloud side in Claude Code, not yet in Codex. The agent's own checks use curl
and a headless browser at phone size; the skill has not yet been run in
OpenCode, and the live runs did not use a real phone. But the loop it closes, from "huh, that's
broken" on my phone to a proven fix and back to my phone, is the part of
agentic coding I was missing.
