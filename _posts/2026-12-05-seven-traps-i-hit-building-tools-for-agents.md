---
title: Seven traps I hit building tools for agents
summary: >-
  Agents that start other agents, run in the background and wake each other
  break assumptions that hold for a single agent. These are the traps I ran
  into, and what I do about each now.
date: 2026-12-05 12:00:00 +0000
published: false
---

Most of these came from one plugin that lets agent sessions start helpers and
wake each other, and from the agent host it runs on. None of them is specific
to either.

1. **Waiting looks like done.** An agent that starts background work and stops
   to wait looks, from outside, exactly like an agent that has finished. Define
   done by what is still owed, a report or a result, not by whether anything is
   running.
2. **Depth hides it again.** Each level of waiting looks finished to the level
   above. A lead waiting on its own helper made the agent above it report
   "Finished" while the work was still going. Check one level down, not just
   the top.
3. **The host has its own idea of your agents.** My helpers kept their parent
   in my records, so the host treated each one as top-level, and every
   notification it sent for top-level sessions went out for each helper. If
   your agents do not fit the host's model, every feature it adds later treats
   them wrongly.
4. **Every wake is a model turn.** A helper's permission request or question cost
   the top agent a turn before the answer and another after. Tell an agent things in notes that wake
   nothing unless it has to act.
5. **Taking a tool away does not take the task away.** A helper denied the one
   tool for waiting still had to wait, and spent minutes looking for another
   way. A restriction needs guidance on what to do instead.
6. **Real models do not follow your script.** Scripted test models did exactly
   what they were told; a real one rewrote a simple shell command into one that
   failed. Run the real thing before trusting a test.
7. **A pass can be timing.** An unwanted notification was held once only
   because another agent happened to be running at that moment. One green run
   is not proof, and a race can show up in the next one.

Under all of them is the same mistake: assuming what holds for one agent in the
foreground still holds when agents run in parallel, in the background, and
several levels deep.

These come from a few weeks of work with one host and, for the real runs, one
model, usually one run per case.
