---
title: One silent SSE connection held up all others for 60 seconds
summary: >-
  With server-sent events (SSE), the server keeps a connection open to every
  page. If one page stops reading, it can hold up all the others. I measured
  that with one thread, with a pool of ten, and with a virtual thread for each
  connection.
date: 2026-12-30 00:00:00 +0000
---

| Who sends | Silent clients | Healthy pages waited |
|---|---|---|
| One thread | 1 | 60 seconds |
| A pool of 10 threads | 10 | 60 seconds |
| A virtual thread per connection | 1,000 | under 4 ms |

Take a live football score. A team scores, and the server sends a short message
to every open page. If one thread does all the sending and one page has
stopped reading, the fans after it in the list can see the goal a minute late.

## Open, send, complete

In Spring, each of these connections is an `SseEmitter` with three steps:

- **Open:** the controller returns a `new SseEmitter(0L)`, where 0 means no
  timeout. The request thread is free again, and the connection stays open.
- **Send:** `emitter.send(...)` writes one message to the page.
- **Complete:** `emitter.complete()` closes the connection, for example when the
  app stops.

Opening is quick. The other two can get stuck. If a phone stops reading, its
connection fills up and `send()` waits for space. In Spring Framework 7.1.1,
`complete()` needs the same lock as `send()`, so it waits too. In a loop over
all emitters, everyone after that phone waits with it.

## How I measured

I built a small test app with Spring Boot 4.2.1 and Java 25, all on one machine
and without real phones. Silent clients opened a connection and never read it.
I filled those connections on purpose, because short messages take very long to
do that. Then I timed how long ten healthy pages waited for their message.

The 60 seconds are not the emitter's timeout, which was off (the 0 above). They
come from Tomcat, which gives up on a single stuck write after its connection
timeout, 60 seconds by default. With that set to 10 seconds, the healthy pages
waited 10 seconds.

A pool only moves the problem: ten silent clients use up ten threads. A virtual
thread does not run code faster, but
[while it waits, it gives its operating system thread back](https://docs.oracle.com/en/java/javase/25/core/virtual-threads.html).
So every page can have its own.

## The code

Every football goal leaves a note for each open page, and the first note starts
a thread:

```java
synchronized void leaveNote(String news) {
    notes.add(news);
    if (!sending) {
        sending = true;
        Thread.startVirtualThread(this::sendAll);
    }
}
```

`sendAll` sends until no notes are left, and then the thread ends. A quiet page
has no thread at all, and a stuck one never has more than one.

When the app stops, each `complete()` gets its own thread too:

```java
for (SseEmitter emitter : open) {
    Thread.startVirtualThread(emitter::complete);
}
```

With one stuck client, a plain loop closed the healthy pages after 58 seconds,
and this one in under 50 ms. None of it needs `spring.threads.virtual.enabled`:
that setting is for the threads Spring Boot manages, and these I start myself.
