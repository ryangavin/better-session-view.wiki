# Mixing stems

In mix[flow], a separated song opens as a stack of lanes — one per stem — over a shared
timeline. This page is about that stack: which lanes you get, and how to look closer at
them.

## Getting songs into the library

Choose a library folder first. **Import** opens a picker for one or more audio files, and
you can also drag audio files anywhere onto the mix[flow] window. The dashed target tells
you when the drop will be accepted. Either way, mix[flow] copies the files into the
library; moving or deleting the originals later does not break it.

For a YouTube video, paste its URL into the second field in the library rail and press
**Fetch**. mix[flow] uses its own pinned copy of yt-dlp to fetch the best available
audio-only stream, then imports that file exactly like a local one. You do not need to
install yt-dlp, Python or Homebrew, and a YouTube import does not wait for the separation
engine to be installed.

Fetch imports one video, not a playlist, and refuses live streams. Use it only for audio
you have permission to download. Playlist, radio, timestamp and tracking parameters on a
video link are ignored; only its video id is handed to the downloader.

## The first separation sets itself up

mix[flow] separates and transcribes on your own machine, through a Python engine the app
installs the first time you press **Generate stems** or **Transcribe**. You don't install
anything and there's nothing to configure. The first job's progress spends its first few
minutes saying *downloading the engine* before it starts on the song.

The app also carries its own audio decoder. M4A, AAC and MP3 imports do not depend on an
FFmpeg or Homebrew installation, and the copy of FFmpeg in a Terminal is not the one
mix[flow] uses. A song that imports successfully has everything it needs to reach the
separation engine from a normal Finder launch.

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

Each lane carries its stem's colour as a stripe down the left of its head, and the
same colour faintly behind the waveform, so you find the bass lane by its colour
rather than by counting rows. A lane you can't hear — muted, or lost to somebody
else's solo — loses both and its name goes grey, so *what am I hearing* is answered
by the shape of the stack.

Each lane has a mute (**M**), a solo (**S**) and a fader. Unity is where the fader rests,
and the number to its right reads as trim either side of it — `0`, `+2`, `-4`.

Solo follows Live's rule: any soloed stem plays, and when nothing is soloed everything
unmuted does. The summary on the left of the band — *3/4 audible* — counts what you would
hear, and says *solo* when a solo is the reason.

**Reset** returns every stem to unity, unmuted and unsoloed. It is greyed out when there
is nothing to put back.

Clicking anywhere in a lane moves the playhead there. `Space` starts and stops.

## Turning the bass stem into MIDI and tablature

Click the **Bass** name to unfold its **Tablature** lane. Click it again and the lane
disappears completely, leaving Bass looking and behaving like every other stem. The lane
also folds away when you change songs.

Inside it, **Transcribe** listens to the separated bass stem, lays the detected MIDI
performance across the lane, and also writes pitched MIDI and text tablature files.

The instrument is a standard four-string bass in EADG:

```
E1 A1 D2 G2
```

There is no tuning setup. Press **Transcribe** and the notes are placed directly onto
those four strings.

If the tracker follows a bass harmonic instead of its fundamental, use the
**−8va / 0 / +8va** control to correct the entire result by one octave. The tablature
moves immediately, and the saved MIDI and text tab are rebuilt to match. This reuses the
detected notes; it does not run transcription again, and the choice survives reopening
the result.

The lane shows which stage is running and gives you **Cancel**. Separation and
transcription use the same local engine, so only one of them runs at a time. When it is
done, the summary distinguishes pitched notes from muted or uncertain attacks:

- a fret number is a detected pitch placed on one of the EADG strings;
- `x` is an attack the tracker heard but could not defend as a pitch;
- `?` is a detected pitch outside the playable range of a standard four-string bass.

Every event sits at its exact time on one of the string lines. Fret numbers are large,
plain monospaced figures with no badge or filled block around them. Their colors identify
pitch classes consistently across octaves: every C is red, for example. Duration remains
as a quiet one-pixel underline, and only bar lines cross the strings vertically.

The tablature shares the waveform's playhead, bar grid, zoom, paging and click-to-seek. At
whole-song width the duration of every note remains visible but fret numbers that would
print on top of each other thin out; zoom in and the numbers appear as there is room for
them.

**Reveal** opens the result folder containing `bass.mid`, `bass.tab.txt`, and the detailed
transcription record. MIDI contains pitched notes at their measured times. Tab includes
the `x` and `?` marks as well, so uncertainty is visible instead of silently guessed.

If the song has a trustworthy automatic grid, the text tab is written in four-bar blocks
at the nearest sixteenth. Otherwise it uses exact onset times rather than drawing tidy
tab against a grid it does not trust.

Slides, hammer-ons and pull-offs without a new attack can remain one note. Treat the
result as a fast working transcription to listen through, not as a score recovered from
ground truth.

## Zooming

The lanes open showing the whole song. That is the right view for finding a breakdown and
the wrong one for finding a downbeat — four minutes across a laptop screen is about a
quarter of a second per pixel, so a kick and the snare after it are the same column.

| | |
|---|---|
| **scroll** over the lanes | zoom in and out |
| **⇧-scroll** up/down | pan along the song: down goes back, up goes on |
| **⇧-scroll sideways** | pan in that direction |
| **hold the middle mouse button and drag** | up zooms in, down zooms out; left/right pulls the audio with your hand |
| the **`3:52`** button in the band | how much of the song is on screen; press it to go back to all of it |

Middle-drag can zoom and pan at the same time and continues outside the lanes until
you release the button. **⌘-scroll**, **Ctrl-scroll** and trackpad pinch also zoom.
In a short window, use the lane list's scrollbar to reach lower rows.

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

## The tempo, and where bar 1 is

**A song arrives gridded.** As soon as the stems are read, mix[flow] fits a tempo *and*
a downbeat to the song, and the header shows both: the tempo beside **Analyze**, and
next to that the share of the drumming that lands on a grid line — `91%`. That number is
the one worth watching. High, and the ticks in the warp lane sit on the bar lines all the
way to the end of the song. Low, and they won't.

**It listens to the kick, not to the whole kit.** Separating the song is what makes that
possible: the drums arrive on their own track, and filtering everything above 120 Hz off
them leaves the one event in a mix that is short, loud and dead regular. The rest of the
kit is still listened to for one question — whether a kick on beats 1 and 3 is a slow
song or a fast one, which the snare between them answers.

Fitting the downbeat matters as much as fitting the tempo. If a song starts a quarter of
a second into the file, every bar line is a quarter second late for the whole of it, and
no tempo in the world fixes that.

**Open Analyze → Beat grid to review or find the beats again.** It starts with your
saved grid. Choose an algorithm and press **Find beats** to preview a new result, listen
with a click, and compare Candidate with Saved. **Apply grid** keeps the result; opening
the page or changing the algorithm does not overwrite your grid. A failed run leaves it
alone. **Use saved grid** restores your starting point; **Straight grid** previews a
uniform map that you can apply. Apply before leaving this view to keep a candidate.

**Analyze → Stems & details** is also where you revisit the separation model and track
metadata. New imports start here because they need stems first. Once separated, Analyze
opens Beat grid by default; **Back to mix** returns without running another separation.
The tiny reseparation button above the lanes has been replaced by this header entry.

**Type a tempo in** to overrule it: click the number and type, or drag it. The lanes
re-rule as you go.

### Setting the grid by hand

The **Set grid by hand…** button in **Analyze → Beat grid** is for the songs a fit can't help with — a live take,
a song that speeds up, or one where the fit locked onto the snare instead of the kick.
An amber bar appears at the top of the lanes and stays there until you're done, because
in this mode a click in the warp lane places a grid point instead of moving the playhead.

1. **Pick how many bars you'll count** — 1, 2, 4 or 8, on the bar itself. Four is the
   one most people can count without thinking about it.
2. **Click the downbeat that starts bar 1.** Zoom in first — this is worth getting right
   to a few milliseconds.
3. **Click the downbeat that many bars later.** Count it out loud if it helps.
4. **Nudge**, with **◀** and **▶**. Each press moves bar 1 ten milliseconds, keeping the
   tempo. That's the fix when the ticks sit *beside* the bar lines all the way along
   rather than drifting off them.

You're not being asked to be accurate to the millisecond on the second click, and it
doesn't matter if you aren't. Those two clicks tell mix[flow] which beat and which
downbeat you meant — the part it can't work out on its own — and it then measures the
tempo itself, off every kick in the song. Click again at any point to re-take the second
click.

Drifting off means the tempo is wrong. Sitting beside them evenly means the downbeat is.

**The grid is remembered per song**, along with the mix and where you left the playhead —
so a song you've gridded by hand opens that way, and reopening Analyze will not
quietly replace your decision. **Edit beat markers…** returns to the mixer timeline,
where you can zoom in and drag individual beats.

### Debugging and trying waveform designs

The **bug button** beside the track title opens **Debug & experiments**.

- **Beat analysis** contains the existing grid inspection, listening, correction and export tools.
  Its **Grid evidence workbench** adds an RGB mix overview, stem levels and beat-to-hit
  offsets on the same timeline. Compare the candidate with the app's grid; **Save
  comparison** holds a copy while you try another run. Choose an onset tolerance and
  click a weak ten-second passage to inspect it. Agreement with detected hits is useful
  evidence, not proof of musical accuracy. Coverage and timing-distance columns expose
  problems that a single percentage can hide.
  Expand **Reference accuracy** to load an existing harness truth JSON for this track.
  It reports F1, continuity, missed/extra beats and timing/tempo/phase errors within the
  reference region, distinguishing manual annotations from known-tempo references.
  **Download evidence** saves the grids, detections and scores as JSON without audio.
  Comparisons and imported references last while this track's tab stays open; these
  diagnostics do not apply a grid or change any audio.
- **Musical alignment** is an audio proof of concept using the app's kept beat map.
  Choose a source bar range (end bar is exclusive), then Original timing, Recurring
  alignment every 4, 8 or another whole number of bars, or a Named section with a
  declared output bar count. Existing sections supply boundaries and a name; you still
  declare their output length. To use a revised analysis, press **Take** in Beat analysis first.
  Destination bar 1 starts at the selected source downbeat. Recurrences count from that
  start; a shorter final span keeps its musical length. Only required boundaries align,
  while timing between them keeps its proportions. Source audio outside the range is excluded.
  **Render all stems** creates real audio for original/fitted comparison, stem isolation,
  a destination click and repeat playback. Download each stem as a float32 WAV, or save
  the timing evidence as JSON. A fitted loop-restart counter helps watch repeated passes;
  manual seeks from the end to the beginning also count, so it does not prove gapless sound.
  WAVs never include the audition click. Configuration lasts
  for the open tab and does not change the app's grid, sections or main warp policy.
  This uses the existing varispeed export resampler: pitch changes with speed. The preview
  supports 4/4, ranges up to 120 seconds and speeds from 0.95 to 1.05; unsupported requests
  show an error. It does not smooth rate changes, correct unknown separation latency,
  or guarantee artifact-free audio or clean loop joins. Original timing copies samples
  unchanged. All stems share the same map and output length.
- **Waveform lab** compares three designs using the track’s actual decoded stems: a frequency-colored waveform, a stem-colored waveform, and a structure view showing the current sections and signal level.

Use **Compare all** to see the designs together, or select one for a larger view. **Blue / RGB / 3Band** changes the frequency view’s colors. **Choose a section** focuses all views on the same passage. The range buttons and Shift-scroll zoom; ordinary scrolling over the waveforms pans. **Whole track** returns to the overview. The stem activity strips below use the same colors as the stems.

Waveform lab's visual experiments show original audio before mixer settings and warp. They do not edit your track or export anything. Section names may still be analysis guesses, and the gold contour shows signal level rather than a judgment of musical energy. The track selector opens that track in the app too.

Switching tabs stops the previous experiment. **Reset tab** restarts the current one; closing and reopening remembers which tab you chose.

**Combined directions** sit at the top of Waveform lab:

- **Prism** combines a frequency-colored upper waveform, a neutral lower waveform, and small source threads through the center.
- **Threads** traces the sources as fine colored paths inside the waveform. Three quiet strips show low, mid and high frequency activity.
- **Emblems** uses a thin spectral rim and sparse symbols for sustained source entrances and exits.

Prism, Threads and Emblems include the current sections, grid ticks, and a smooth signal-level curve. Use **Read** or a layer button to dim the other information; press the same layer button again to restore the full picture. **Compare structured directions** in the View menu stacks the three on the same time range. The original designs are still available there too.

Symbols identify the separated sources: ◇ drums, ● bass, ○ vocals, + other, △ guitar, □ piano. They mark measured activity, which can include separation bleed. Dashed section brackets indicate automatic sections; solid brackets indicate a section set that includes edits.


**G · Aurora** takes a more psychedelic direction: broad rainbow ribbons swell with the
stems, fold into fine contours, and catch glints from the higher frequencies. It opens
by default. Source names sit inside the ribbons and sections sit quietly above them.
Ribbon thickness follows softened stem level; the shifting dyes, glow and wandering
center are artistic choices. Time still runs left to right, with the same zoom and
section controls. The composition is static, with no independent animation.

Three more artwork views explore different ways to organize the same track:

- **H · Disco Lasagna al Dente** gives every stem a clean horizontal stratum. Its color
  identifies the source, its thickness follows level, and the mix spectrum changes the
  light. Saturated bodies and bright centers emphasize energy. The **Layers** menu offers
  **Stems**, **Collapsed RGB**, **Compare both**, or **Pocket studies** (the default). Collapsed RGB
  draws the combined audio as one peak silhouette with a luminous RMS center: red for
  lows, green for mids, blue for highs, with upper frequencies emphasized for color
  contrast. Both views share zoom, pan and section focus. Stem thickness is scaled per
  source; the collapsed shape uses the combined track's peak scale.
  Pocket studies compares slim 48- and 24-pixel-high waveforms and tiny library previews
  at 160, 96 and 64 pixels wide by 32 pixels tall. Each preview has a colored V/D/B/G/P/O
  strip for available decoded stems; dashes mark absent stems. The tiny previews always
  show the whole song, while the slim strips follow zoom and pan. These are library
  design studies within the lab, not replacements for the current library display.
- **I · The Listening Garden** grows one cluster per musical bar. Each source is a
  different plant: level controls height, lows grow roots, mids grow leaves and branches,
  and highs flower.
- **J · Electric Delta** draws stems as stable electrical rivers. Level changes their
  current, downbeats travel as pulses, and section boundaries connect them through buses.

They all keep time moving left to right and work with the same whole-track, zoom, pan and
section controls. Their ornament is expressive; the dimensions described above come from
the decoded stems and current sections. None changes the track.
