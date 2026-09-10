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
prove a modulation. The lab alone does not save a library key; use the explicit library action below.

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

## Save a key in the library

Select a separated song and press **Analyze key** beneath the Artist, Album and Key
filter lists. This uses the bass pitch map; a saved map is reused, and a missing map
requires an explicit bass-analysis pass. **Reanalyze key** checks the current evidence
again. Browsing never starts analysis. Separate a bass stem first if none exists.

The song row shows its saved summary. **Key evidence and regions** shows coverage,
qualitative confidence, alternative scale matches and timed regions. A single bass-root
guess is marked as an estimate; relative major/minor can remain paired. Sparse evidence
stays **Unknown**, and differing supported regions appear as **Multiple / possible
changes**. A scale match or strong bass root is not proof of a song's key. Existing
manual key metadata takes precedence and is never overwritten by reanalysis.

Choose Artist, then Album, then Key to narrow songs; text search works with those filters.
Ambiguous songs appear under each suggested key and **Ambiguous**. Songs with possible
changes appear under their regional candidates and **Multiple / possible changes**.
Unanalyzed and insufficient results remain available under **Unknown**. **Reset filters**
clears all selections. New separation invalidates the automatic result, so analyze again
after replacing stems.

### Debug backfill for an existing library

During development, run `node tools/mix-key-backfill.ts` while `npm run dev:mix` is
open to preview missing bass/key analyses. Add `--run` to process the list, one song
at a time. Saved results—including Unknown—are skipped; `--reanalyze` includes them.
Completed results stay saved, so running it again resumes missing work. Errors are
reported per song. Ctrl+C stops after the current song finishes.

This temporary backfill uses existing bass stems; songs without them are skipped.
It does not separate tracks, generate waveform/beat analysis, or change import behavior.
There is no new bulk button in the library.
