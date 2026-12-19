---
title: The cleanup step would have deleted my own tunnel
summary: >-
  I built a skill that puts a local app on a public link so I can try it on my
  phone. Its first version left the tunnel commands to the agent, and the step
  meant to clean up would have deleted a tunnel I already ran. Everything that
  must not go wrong now runs in a script instead.
date: 2026-12-19 12:00:00 +0000
published: false
---

The idea was simple. I type one command, the agent starts the app in the
repository, puts it behind a random [OpenTunnel](https://github.com/anomalyco/opentunnel)
link, and I open that link on my phone. I say what bugs me in plain words, and
the agent reproduces it on the same link, finds the line, calls it a bug or a
design critique, and writes it up as an issue that one of the
[ai-sdlc](https://github.com/ivopogace/ai-sdlc) delivery loops can take. Then
the link closes.

## What the first version trusted

The first version was mostly instructions. The skill told the agent which
OpenTunnel commands to run, how to find the app's port, and to clean
everything up at the end. It read well, and the review still found two
serious problems.

The first was the port. The agent waited for the port it expected, even when
another app already answered there, so it could hand me a link to the wrong
app. The second was worse. OpenTunnel acts on a `default` profile unless told
otherwise, and the last step ran `down` and `delete --yes`. If I already ran a
tunnel of my own, the cleanup would have deleted it.

## What the live runs found

I moved the tunnel into a helper script, then ran the skill live with one
model on a throwaway sign-up app with one real bug, while another app held
port 3000. The grader reads the helper's journal, OpenTunnel's own status and
the running processes, never what the model says about itself.

| Run | What went wrong |
|---|---|
| 1 | The verdict was right, but the agent stopped the app with `pkill -f "node server.js"`, which would also kill any other app started the same way. |
| 2 | The start waited five minutes on an app that had crashed on the taken port, and a second `up` raced the first and removed its route. The link I got was dead. |
| 3 | All 17 checks passed, in 56 seconds. |

Each failure was a step I had left to the agent's care. The fix every time was
to take the step away from it.

## What the helper owns now

Every OpenTunnel call carries a profile of the repository's own, so my
tunnel is never touched and two repositories can preview at once. The app
runs in its own process group, and `stop` ends exactly that group. `start`
refuses a taken port and returns as soon as the app exits. A lock per
repository stops two commands from racing. `down` only reports the link
closed once the URL stops answering, and a watchdog closes the session after
four hours if the agent never gets there.

## The lesson

The agent is good at the part that needs judgment: reading a complaint,
reproducing it and finding the cause. It was unreliable at the part that only
needs care: stopping the right process, waiting on the right port, cleaning up
the right tunnel. The limits are real: three live runs with one model, no run
in OpenCode, no real phone, and no IPv6-only app. But every bug the review and the runs
found was in a step the agent did by hand, and the run after the script took
those steps over passed every check.
