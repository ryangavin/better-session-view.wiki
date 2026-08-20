# Visuals

A VJ rig that reads your set. It runs beside Better Session View rather than inside it —
its own window, its own machine if you want one — and draws generated visuals that follow
the song, the section and the tracks you are playing.

There is no second transport and no second launcher. **A Live track is a layer and a Live
scene is a column**, so firing a scene fires a column of visuals because it *is* firing one.

## Getting it running

`npm run dev` starts it alongside everything else. Then open:

| | |
|---|---|
| `http://localhost:17900` | the renderer — this is what goes to the projector |
| `f` | fullscreen it |
| `e` | the console, over the picture |
| `i` | the status panel |
| `k` | line the projector up |

It does **not** need Ableton to be running. That matters more than it sounds — see below.

## Looks are the unit

Everything you can put on screen is a **look**. Some draw their own picture (bars, rings,
a tunnel); others work on whatever is underneath them (a kaleidoscope, a ripple). That is
the only difference between them, and it is a property of the look rather than two
separate kinds of thing.

Stack looks and you get a **composition** — a base with things on top of it. That is what
the renderer is showing at any moment, and it is what a song resolves to.

## Design first, bind later

The console opens on **design**, and that is the order the work goes in.

Build a library of looks you like *with nothing playing*. The designer runs on its own
clock — set a tempo, hit play, drive the meter by hand — so you can sit anywhere and make
things. Only once you have a library worth binding do you point the set at it.

| | |
|---|---|
| **design** | make looks, stack them, watch them move |
| **coverage** | the whole set at once: what you have not decided about yet |
| **bind** | one moment, with the change you are about to make shown next to what it replaces |

A look that works on what is under it needs something under it to be visible at all, so
the designer puts a base beneath one automatically. That stack in the corner is a real
composition, drawn by the same renderer that will draw it on the wall.

## Nothing lands until you have seen it

In **bind**, an edit does not take effect when you make it. Two pictures sit side by side —
what is on screen now, and what your change would make — running on one clock so the only
difference between them is your edit. Land it or throw it away.

The other half of that screen asks **how far the change should reach**: this clip only,
this track everywhere, this section in every song, or this song. It tells you how many
songs and clips you are about to touch, which is usually more than you expected.

## Where the settings live

In `visuals/scheme.json`, next to the app. It is plain text, so a night of tuning is
something you can read back, diff and keep. Delete it and the built-in show takes over —
the rig always draws something.

## When it goes wrong

**Nothing on screen.** Check the status panel with `i`. It says whether the server is up,
whether the bridge is connected, and whether it has a clock.

**It says "no bridge".** The Max device is not running, or Live is not open. The designer
still works without it; the set-driven parts do not.

**`npm run dev` quits immediately.** Something is already on one of its ports — usually a
visuals server left running from earlier.
