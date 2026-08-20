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
| **key and bpm** | large, right under the name — the two things you need to play along |
| **artist and tag** | smaller, underneath. What the song is filed under |
| **now** | the section playing, in green |
| **next** | the section you have fired, in amber, until it starts |
| **the sections** | every scene of the song in order, current one lit |

The tempo in the **top corner** is what Live is actually running at, and it only shows up
when that is not the bpm under the song name. So seeing it means one of two things: you are
playing the song somewhere other than its label, or the song has no label to compare
against.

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

## Nothing on a phone can touch your set

The chart can only read. Firing clips, renaming, colouring and reordering all stay on the
machine running Live — the page has no way to send any of them, so handing the address out
is not handing anything else out.

Worth knowing anyway: it has no password and answers anyone who can reach it. That is fine
on a rehearsal room or venue wifi. On an open network, treat your set list as public.

## If it says something other than the song

| it says | what to do |
|---|---|
| **no chart** | the chart server is not running, or the phone is on different wifi |
| **no bridge** | the chart is running but the Session Bridge device is not loaded in Live |
| **waiting for Live** | the device is loading. It clears on its own |
| **stopped** | Live is not playing |
| **Nothing playing** | Live is rolling, but no clips are |

## What it does not do yet

Chord progressions, and how long the current section runs before you drop. Both are the
point of this eventually — they are not built.
