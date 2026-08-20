# The chart

A page for everyone else in the band. It shows the song you are playing, what it is in, and
its sections — with the one you are in lit up and the one you have fired outlined.

It is meant for a phone on a music stand. Nobody needs Better Session View open, or Live, or
anything installed: they type an address once and add it to their home screen.

The problem it solves is the one that shows up when you drop a new song into a jam. You know
it is in Bm and that the second half is a build; the rest of the band is hearing it for the
first time and has nothing to read.

## Getting it on their phones

Start it on the machine running Live:

```sh
npm run dev:chart
```

It prints every address a phone can reach it on:

```
chart: bridge ws://127.0.0.1:17800/ws
chart: http://192.168.1.118:18000
```

Read one out. Everyone types it into a browser on the same wifi, and that is the whole
setup. `npm run dev` starts it alongside everything else if you are already running that.

The first time, tell people to **add it to their home screen** — it opens without browser
chrome and keeps the screen awake while it is on, which is the difference between a chart
and a phone that has gone dark by the second chorus.

## What is on it

| | |
|---|---|
| **the song** | its name, as your scene names spell it |
| **the key** | large, right under the name |
| **artist and tag** | smaller, underneath. What the song is filed under |
| **the tempo** | the big number in the middle, with a button either side |
| **the sections** | every scene of the song down the right, current one lit, fired one pulsing amber |
| **the loops** | a wheel per playing track along the bottom |

## The tempo, and the two buttons

The big number is what **Live is actually running at** — not what the song's name says.
The **−** and **+** either side move it by one BPM.

They are big because they are meant to be hit mid-song without looking at them. Nothing is
optimistic: the number changes when Live says it changed, so if you press and it does not
move, it really did not move.

If the song's name claims a different bpm from what you are playing, that claim shows up in
amber underneath as **named 100**. Most of the time it will not be there, and that is the
useful part — it appearing means you have drifted off the label, or you are deliberately
playing the song somewhere else tonight.

Anyone with the chart open can nudge the tempo. That is the point, but it is worth saying
out loud to the band once.

## The loop wheels

One wheel per track that has a clip playing, in the same order as your tracks in Live, in
that track's colour. The ring fills as the loop plays and the number in the middle is
**which bar of how many** — `3 / 8` is bar three of an eight-bar loop, so five to go.

That is the thing to glance at before a drop. A track on a one-bar loop comes round
constantly; the one on sixteen is the one carrying the section, and its number tells you how
long you have.

Wheels only move while Live is playing. Stop the transport and they hold where they are.

A clip that is not looping fills once and counts down in seconds instead. A clip being
recorded into shows how long it is so far. Group tracks are left out, since they play
whatever is inside them.

The sections are your [roles](Roles). A scene named `[CHORUS] @128-Bm NIGHTFALL` shows up as
CHORUS; a scene with no role shows the song name, and one you have never named shows its
position. So the more consistently a song is roled, the more useful this is — and roling a
song is worth doing for [the grid](Reading-the-grid) anyway.

Section colours are your scene colours, so the band reads the same colour code you do.

## Where a key or a bpm appears

**Facts appear once, as high up as they are true.**

If every scene of a song says `Bm`, the key is printed under the song name and the sections
say nothing about it. If the song **changes key partway through**, there is no single key to
put under the title — so it moves, and every section states its own. The section that
changes is then the one that looks different.

bpm behaves exactly the same way. A song that speeds up shows its bpm per section rather
than under the title.

That means a modulation you wrote into one scene name shows up on the bass player's phone
without you telling anyone. It also means a *typo* in one scene's key does the same, which
is usually how you find out about it.

## What a phone can and cannot do

The **tempo buttons are the only thing** on the chart that changes your set, and they can
only move it one BPM at a time. There is no way for the page to fire a clip, rename
anything, recolour anything or reorder your songs — those never leave the machine running
Live, so handing the address out is not handing any of that out.

Worth knowing: it has no password and answers anyone who can reach it, so it belongs on a
rehearsal room or venue wifi rather than an open one. The worst someone could do is nudge
your tempo, and you would see it happening on every other phone in the room.

If you would rather nobody could reach it at all, start it with
`BSV_CHART_HOST=127.0.0.1 npm run dev:chart` and it stays on your own machine.

## If it says something other than the song

| it says | what to do |
|---|---|
| **no chart** | the chart server is not running, or the phone is on different wifi |
| **no bridge** | the chart is running but the Session Bridge device is not loaded in Live |
| **waiting for Live** | the device is loading. It clears on its own |
| **stopped** | Live is not playing |
| **Nothing playing** | Live is rolling, but no clips are |

## What it does not do yet

Chord progressions — there is nowhere in a set to write them down yet. And the wheels tell
you where each loop is, but nothing yet tells you when the long one comes round, which is
really the question you are asking before a drop.
