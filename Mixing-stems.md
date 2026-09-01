# Mixing stems

In mix[flow], a separated song opens as a stack of lanes — one per stem — over a shared
timeline. This page is about that stack: which lanes you get, and how to look closer at
them.

## The first separation sets itself up

mix[flow] separates on your own machine, and the thing that does the separating is a
few hundred megabytes of Python that the app installs the first time you press
**Generate stems**. You don't install anything and there's nothing to configure — the
progress bar just spends its first few minutes saying *downloading the engine* before it
starts on the song.

It happens once. After that every separation goes straight to work, and a new version of
the app reuses what's already there. The first time you use a particular *model* there's
a further short download for the model itself — that's the *loading the model* stage.

It all lives in one folder, `~/Library/Application Support/mix[flow]/runtime`. If it ever
ends up in a bad state, delete that folder and the next separation rebuilds it.

## You get a lane per stem, and no empty ones

The lanes show the stems the model actually made. Separate with a four-source model and
you get **Vocals, Drums, Bass and Other** — four lanes, and nothing claiming there should
have been six. Separate with the six-source model and Guitar and Piano appear as lanes of
their own.

A four-source model has not lost the guitar; it has folded it into **Other**, along with
the piano and everything else that is not a voice, a drum or a bass. If you want it on its
own lane, separate the song again with a six-source model — the **↻** button beside
**Reset** in the band above the lanes.

The band also names the model the song was separated with, so what you are looking at is
always answered on the same screen as the question.

**The library rail still shows all six.** The badge strip beside each track is a fixed six
cells with the missing ones dimmed, because there the question is which of your tracks
have a guitar stem — and a gap in a fixed strip is a shape you can scan a hundred rows
for.

The lanes share the height of the window between them, so four stems fill the same space
six would. Opening a track lays the lanes out straight away and each waveform appears as
its stem is read.

## The mixer

Each lane has a mute (**M**), a solo (**S**) and a fader. Unity is where the fader rests,
and the number to its right reads as trim either side of it — `0`, `+2`, `-4`.

Solo follows Live's rule: any soloed stem plays, and when nothing is soloed everything
unmuted does. The summary on the left of the band — *3/4 audible* — counts what you would
hear, and says *solo* when a solo is the reason.

**Reset** returns every stem to unity, unmuted and unsoloed. It is greyed out when there
is nothing to put back.

Clicking anywhere in a lane moves the playhead there. `Space` starts and stops.

## Zooming

The lanes open showing the whole song. That is the right view for finding a breakdown and
the wrong one for finding a downbeat — four minutes across a laptop screen is about a
quarter of a second per pixel, so a kick and the snare after it are the same column.

| | |
|---|---|
| **⇧-scroll** or **⌘-scroll** over the lanes | zoom in and out |
| **scroll sideways** — a trackpad swipe or a tilt wheel | move along the song |
| **plain scroll** | scroll the lanes, as it always did |
| the **`3:52`** button in the band | how much of the song is on screen; press it to go back to all of it |

On Windows and Linux use **Ctrl-scroll**. A trackpad pinch works too, on any of them.

Whatever is under the pointer stays under the pointer, so you zoom in on a fill by
pointing at the fill.

**It goes all the way to the samples.** Keep scrolling and the lanes stop drawing an
envelope and start drawing the audio itself, and then — a fraction of a millisecond
across the screen — the individual sample points, spaced a hand's width apart with the
line running between them and each channel drawn separately. That is the bottom, because
there is nothing under a sample.
The button tells you where you are on the way down: `3:52`, `12s`, `140ms`, `4.4ms`.

**It also goes out further than the whole song.** Keep zooming out past the point where
the song fills the lane and it keeps shrinking, down to about a quarter of the width —
useful when you want the shape of the whole thing with room around it. The time either
side isn't part of the song, so it's shaded, and the ruler counts backwards through it:
bar 1, then 0, then −7. Same idea as scrolling left of the start in an arrangement.

The slice ruler, the warp lane and every stem move together, because there is one
timeline under all of them. **While the song is playing the view follows the playhead**,
paging on when the head reaches the edge rather than sliding continuously under it. It
only does this while something is playing; a view you have just set by hand stays where
you put it.

Zoom is a view, not a setting. It is not kept when you switch songs or reload the window
— unlike the mix itself and where you left the playhead, which are.

**The grid follows you in.** At the width of a song you get a line every four bars; as
you zoom the lines subdivide — bars, then beats, then eighths and sixteenths, down to
sixty-fourths when you're looking at a single drum hit. Every line is a real division, so
whatever you can see is something you could play to, and bar lines stay brighter than
beats so you always know which is which.

## Where the grid comes into it

Zooming in is what makes the warp lane worth reading. The bar lines are the grid's claim
and the ticks under them are what the audio actually did; a tempo a fraction out is
invisible at bar 2 and unmistakable by bar 60. At whole-song width the ticks either side
of a bar line are the same pixel — zoomed in, you can see which side of the line they
fall on, and the beat lines come back as there is room for them.
