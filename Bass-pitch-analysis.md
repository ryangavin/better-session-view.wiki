# Bass pitch analysis

In mix[flow], open the bug button beside Settings and choose **Bass pitch**. This is an
interactive workbench for checking a separated bass recording against its pitch analysis.

Choose a track with a bass stem and press **Analyze bass**. A new analysis keeps the
continuous pitch estimates beside the existing MIDI and tab. Older note-only analyses
need one new pass; after that the map is cached. The existing tab and its octave correction
remain available. Missing evidence is never replaced with example notes.

The rows share one time axis:

- **Bass mono** shows the waveform used by the pitch tracker.
- **Pitch / MIDI** shows voiced estimates in green, rejected estimates in pink, derived
  notes in amber, and an imported reference in white. Slides and cents are retained.
- **Periodicity** shows model support, which is not a probability that a note is correct.
- **Key candidates** shows possible major/minor regions inferred from the bass map.

Click the pitch row to read the exact time, frequency, note/cents, periodicity and signal
level. Change the visible MIDI range to inspect low or high material; the map is not
restricted to four-string bass tab.

Scroll to pan and Shift-scroll to zoom. Shift-drag the time ruler to select a passage,
then **Frame selection** to zoom it, or enter passage times in **From/To**.
**Play comparison** plays that passage, or the visible range when nothing is selected.
Choose the separated bass or original full song and compare it with triangle synthesis
of the derived MIDI notes. Source and MIDI have separate levels and mutes. **Loop**
repeats the passage; **Stop** ends it. Click pitch to seek while playing. Leaving the tab
stops its audition. The synthesized notes are the model's interpretation, not a reference
performance; continuous slides are visible in the map but not rendered as MIDI bends.

To play an Ableton instrument directly, press **Create mix[flow] Bass port**. On macOS,
**mix[flow] Bass** appears in Live's MIDI inputs. Enable **Track** for that input in Live's
MIDI settings, select it on a MIDI track with an instrument, and set Monitor to **In**
(or Auto and arm the track). Press **Play comparison** in the lab. **Close mix[flow] Bass
port** removes the port; leaving the lab also closes it. No IAC setup is needed.

External MIDI is optional and initially **Off**. Press **Find MIDI outputs**, then select
a device and channel explicitly to send notes during playback. Use a dedicated synth
channel. Changing device, channel or timing offset stops playback; Stop and Mute MIDI
cancel pending notes and release held notes. MIDI level changes new note velocities.
Switch **Triangle synth** off to hear only your external synth alongside the recording.
The timing offset compensates for external hardware latency. Unavailable MIDI access,
and missing devices are reported. No clock, transport,
program changes or SysEx are sent. Physical hardware has not yet been verified.

Replacing selected stem passages with synthesized fundamentals remains a future direction;
this experiment currently supports listening and inspection.

The rejected-estimate and derived-note switches help compare model evidence with its
interpretation. **Tuning cents** affects key suggestions only. Choose the key-analysis
window to inspect whether a possible change persists over a longer phrase. Click a key
region to select it for listening.

Key labels are suggestions. Relative major and minor may remain paired; sparse or unclear
material remains **Unknown**. A different label in the next window does not by itself
prove a modulation. The lab alone does not save a library key; use the debug backfill below.

For independent checking, **Import reference JSON** accepts time/frequency annotations
with the exact bass file's SHA-256, a `kind` (`human`, `synthetic`, or `resynthesized`) and
a `provenance` description. Each `frames` entry has `time` in seconds and `hz`; zero is
explicitly unvoiced and null is unannotated. Wrong-source files are rejected. The lab
scores the visible range and **Next disagreement** selects a passage to inspect.

The current tracker cannot reliably cover notes below C1, including low B0. Generated
test signals exercise pitch motion, missing fundamentals, silence and noise, but accuracy
on separated real bass has not been established against independent annotations. The
workbench makes that checking possible; its graphs alone do not prove accuracy.

Return to [[Mixing stems|Mixing-stems]].

## Library keys

The library shows saved key summaries in a dedicated **Key** column and provides a Key filter
next to Artist and Album. Click the Key heading to sort; Unknown stays last in either
direction. Drag the heading or use Alt+Left/Right to reorder it. Existing layouts gain
Key after BPM without moving the other columns. A single estimated key is preferred; uncertain songs show at
most two candidates, and insufficient evidence stays **Unknown**. A song with two
candidates appears under either key. Detailed evidence and analysis controls are kept
out of the library. Existing manual key metadata takes precedence and is never overwritten.

Use the debug backfill below to prepare existing songs. Saved pitch maps are reused.
New separation invalidates automatic key results. Text search works with all three
filters, and **Reset filters** clears them. These bass-based estimates are not verified
musical keys; diagnostic alternatives and possible changes remain saved for investigation.

### Debug backfill for an existing library

During development, run `node tools/mix-key-backfill.ts` while `npm run dev:mix` is
open to preview missing bass/key analyses. Add `--run` to process the list, one song
at a time. Saved results—including Unknown—are skipped; `--reanalyze` includes them.
Completed results stay saved, so running it again resumes missing work. Errors are
reported per song. Ctrl+C stops after the current song finishes.

This temporary backfill uses existing bass stems; songs without them are skipped.
It does not separate tracks, generate waveform/beat analysis, or change import behavior.
There is no new bulk button in the library.
