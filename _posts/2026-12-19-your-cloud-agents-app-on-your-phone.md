---
title: Your cloud agent's app, on your phone, in one command
summary: >-
  A coding agent in a cloud VM builds an app nobody can open. ai-sdlc-preview
  puts it on a link you can open on a phone in about a minute, with nothing
  hosted, and turns every complaint you make into an issue the agent can fix.
date: 2026-12-19 15:00:00 +0000
---

A lot of agentic coding now happens in a cloud session of Claude Code or
Codex. The agent writes the code, the tests pass, and the app runs in a VM
that no browser can reach. To see what was built, you deploy it somewhere
first. Even on a laptop the gap is there: tests tell the agent the code works,
not whether the app feels right in your hand.

## One command

`/ai-sdlc-preview` closes that gap. The agent finds how the repository starts,
from its README or its scripts, for any stack and any port. It starts the app,
puts it behind a random [OpenTunnel](https://github.com/anomalyco/opentunnel)
link and checks the link from outside. About a minute later you have a URL to
open on your phone.

The tunnel connects out from wherever the agent runs, so the VM never has to
be reachable. Its network only has to allow `opentunnel.xyz`. The draft of
this post was reviewed exactly that way: a cloud session served the blog, and
the preview link opened it, with nothing deployed.

## Say what bugs you

Then you use the app like a stranger would, and say what is wrong in plain
words: "sign-up refuses my email". The agent reproduces it on the same link,
finds the line that causes it and gives a straight verdict: a bug, a design
critique, or "couldn't reproduce, here's what I tried". Each comes with the
one change that fixes it and, for a bug, a check that fails today.

Here is the skill's own test app, a sign-up page with one real bug, opened on
its public link at iPhone size from a cloud session:

![A sign-up form on an OpenTunnel link at phone size: the valid address jane+shop@example.com is entered, and after submitting, the page says "That email address is invalid."]({{ '/assets/images/your-cloud-agents-app-on-your-phone/signup-on-phone.png' | relative_url }})

`jane+shop@example.com` is a perfectly valid address; many people use a `+`
to sort their mail. The app refuses it anyway. The finding the agent writes
for it looks like this, shortened:

```
## Sign-up refuses valid emails that contain a +
Verdict: bug
Cause: server.js:9, the pattern /^[a-z0-9.]+@.../ has no +,
       so jane+shop@example.com is called invalid
Check: a sign-up with jane+shop@example.com on localhost succeeds
```

When you say you are done, the link dies for good and every finding is
waiting as an issue. That is what makes it more than a tunnel. Hand an issue
to one of the [ai-sdlc](https://github.com/ivopogace/ai-sdlc) delivery loops
and it proves the check fails, fixes the code, proves the check passes and
hands back a merge-ready pull request. Then preview again and watch the fix
work on the same phone.

## Safe by default

A public link needs care, so the agent never opens or closes it by hand. A
script does: the app runs in its own process group, each repository gets its
own tunnel so nothing else on the machine is touched, and a session only
counts as closed once the URL stops answering. If the agent never gets that
far, a watchdog closes the link after four hours. This is what `down` printed
when that test session ended:

```
"closed": true, "service": "stopped", "leftovers": [],
"dead": true, "appStopped": true
```

The README spells out what the relay can see, and what that means under the
GDPR, before you share a link with anyone.

## Try it

Nothing to install first: the tunnel's CLI is fetched on first use, outside
your project. In Claude Code:

```
/plugin install ai-sdlc-preview --marketplace ivopogace/ai-sdlc
```

In OpenCode, add this to the `plugins` list in
`~/.config/opencode/opencode.json`, which loads only the preview skill:

```json
{
  "package": "ai-sdlc@git+https://github.com/ivopogace/ai-sdlc.git",
  "options": { "loops": ["preview"] }
}
```

It is new. It has unit tests, a mutation check and three live runs with one
model, the last of which passed every check in 56 seconds. The cloud side has
run in Claude Code, not yet in Codex, and it has not yet run in OpenCode. A
link from a cloud session also lives only while that session is awake: when
the VM goes idle, the link goes with it. But
the loop it closes, from "huh, that's broken" on a phone to a proven fix and
back to the phone, is the piece of agentic coding I was missing.

## If it helped

If the preview skill saved you a deploy, a star on
[ivopogace/ai-sdlc](https://github.com/ivopogace/ai-sdlc) helps other people
find it. Bugs and ideas are welcome as issues there.
