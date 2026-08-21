# The chart

A page for everyone else in the band. It shows the song you are playing, what key it is in,
the tempo with a button either side to nudge it, and how far round every playing loop is.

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
| **the loops** | a wheel per playing track along the bottom |
| **the chords** | the progression as a piano roll, with the playhead running through it |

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

## The key

If every scene of a song says `Bm`, that is the key printed under the song name.

If the song **changes key partway through**, there is no single key to print — so the chart
shows the key of **the section you are actually in**. Fire the bridge that goes to D and it
says D.

That means a modulation you wrote into one scene name shows up on the bass player's phone
without you telling anyone. It also means a *typo* in one scene's key does the same, which
is usually how you find out about it. If a song shows no key at all, none of its scene
names say one — see [Naming](Naming).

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

## The chord chart

The piano roll along the bottom is the chord progression of whatever is playing. Time runs
left to right with the bar numbers underneath, notes run up the side against a keyboard, and
a white line sweeps through as the loop goes round — so what is coming is always to the
right of the line.

**Two buttons: CHORDS and BASS.** Chords draws every note of each chord; bass draws just the
root, with the same timing. Each phone remembers its own choice, so the bass player can sit
in BASS and everyone else in CHORDS. The chord you are in right now is named in the corner.

The roll shows the twelve notes rather than the actual octaves anybody played — it is a
chart to read, not a transcription, and keeping the rows in the same place is what lets you
recognise a progression's shape at a glance.

**Nothing in your set writes the progression down, so this is worked out from the notes.**
That makes it the one thing on the chart that can be wrong when nothing is broken — music
is ambiguous, and a bar of melody with no chord under it genuinely has no chord in it. It is
built to admit that: a bar it cannot name shows a dash, and a song it cannot read at all
shows no strip rather than a row of dashes.

What it reads:

- **every playing MIDI track except drums.** A kick and a snare are C1 and D1, and merged
  in they turn `Am F C G` into `Am6 F6 C Gmaj7`. A Drum Rack or an Impulse says what it is;
  anything else — a kit built inside an Instrument Rack, a third-party plugin — gets judged
  on its notes instead: a lot of them, on only a few different pitches, spread across a wide
  stretch of the keyboard, none of them held. All four at once, or it is treated as music
- **all of them together.** Your bass part supplies the root and your keys supply the
  quality; either alone is much harder to name, and the root is the only thing that
  separates `Am7` from `C6`
- **the longest loop** sets the outside edge, since that is the one whose period the
  changes actually have
- **the song's key** decides the spelling, so a song in `Bb` gets `Bb` rows and not `A#`

**How long the roll is** follows the music. The longest playing loop sets the outside edge,
and then the chart is trimmed to the shortest run of whole bars the chords repeat on — so a
four-bar turnaround inside an eight-bar clip draws four bars, not the same four twice. In
practice that lands on four, eight or sixteen, but it is not snapped to those: a six-bar
bridge draws six.

Four bars is as short as it will draw. A song sitting on one chord for its whole loop is a
four-bar chart rather than a one-bar one, since a single cell tells you nothing about where
you are. A clip that is genuinely shorter than four bars keeps its own length.

Two things will leave it blank, both correctly: a song whose parts are **audio clips**, since
audio has no notes to read, and a song where only drums are playing.

One staleness worth knowing: the notes are read when clips are **launched**. Edit the MIDI of
a clip that is already playing and the chart catches up the next time you fire it.

## What it does not do yet

**The section list.** The chart used to show every section of the song down the side. It was
too small to read and it was taking room the tempo and the wheels needed, so it is off for
now — the key and the tempo still follow whatever section you are in.

A progression your set actually **states**. The chart above is inferred, and inference is a
fallback — if there were somewhere in a set to write the changes down, they could never be
read wrong. There is not, yet.

And the wheels tell you where each loop is, but nothing yet tells you when the long one
comes round, which is really the question you are asking before a drop.
