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
Key after BPM without moving the other columns. One provisional primary key is shown
with **?**, or **Unknown** when evidence is insufficient. Competing hypotheses never
add extra keys or filter matches; the current bass evidence cannot verify modulation.
Detailed evidence and analysis controls are kept
out of the library. Existing manual key metadata takes precedence and is never overwritten.

Use **Debug & experiments → Key detection** to prepare existing songs. Saved pitch maps are reused.
New separation invalidates automatic key results. Text search works with all three
filters, and **Reset filters** clears them. These bass-based estimates are not verified
musical keys; diagnostic alternatives and possible changes remain saved for investigation.

### Key detection debug panel

Choose a track within the panel to inspect saved primary/Unknown, uncertainty,
coverage, source hashes, summary version, competing scales and timed regions. Selecting
here does not load or play a track. **Refresh saved evidence** only rereads metadata;
**Analyze selected track** explicitly runs its analysis. Alternatives and regions
are diagnostic evidence, not confirmed key changes or confidence probabilities.

The bulk preview lists/counts tracks to analyze, already analyzed tracks, and songs
without bass stems. **Analyze missing keys** skips valid saved results, including
Unknown. Enable **Reanalyze already analyzed tracks** to include those results.
The current bass-backed worker reuses valid cached pitch maps and computes missing ones through the existing
bass engine; it never separates stemless tracks. Manual overrides remain intact.

If the desktop backend is older than the panel, analysis controls remain disabled.
Rebuild/restart the desktop app after its job and playback finish, then use **Refresh
saved evidence** to check compatibility again. Stored diagnostics remain available.

The batch processes tracks sequentially and shows its current track, completed,
skipped and failed counts. Per-song failures are logged and remaining songs continue.
An occupied engine or library change stops the run; refresh the preview and retry when
ready. **Stop after current track**, closing the workspace, switching tabs or resetting
the tab stops scheduling after the current result saves. Saved results remain available
in the library. Opening or previewing the panel never starts work automatically.

### Compare whole-recording key detectors

The Key detection dashboard compares libkeyfinder and Essentia on the complete
original recording, so stems are not required. **Analyze library** starts the full
batch; select a song in the comparison table for **Analyze selected song**. Bass is
an optional cached baseline. Results stay
in separate experimental files and do not replace library keys or manual overrides.
Overview cards show analyzed songs, usable references and matches over scored
reference/result pairs. With no results, detectors say **Not evaluated**; reference
coverage is separate. Large keys and text/symbol badges distinguish Match, Different,
Uncertain, Unavailable and Not run. Progress and Stop appear only during a run.
Sources and result evidence are under **Sources & selected-song details**. Detector
choices, refresh/download, custom batches and logs are under **Settings & diagnostics**.
Canonical backfill lives under **Advanced · canonical bass analysis**.

Install the optional local tools from the source checkout with
`node tools/mix-key-experiments-setup.ts`. They are isolated from the app's normal
engine. Missing tools show setup instructions; new native handlers require a safe
rebuild/restart. These research dependencies are not shipped with the app.

The comparison records backend/version, original-audio hash, configuration, result,
runtime and score meaning. Scores are not comparable across detectors and are never
averaged. Stop after current track keeps completed results and stops scheduling.
The shared worker slot prevents concurrent analysis jobs.

The panel reads saved results and references on opening, without analysis.
**Refresh detectors & results** rereads them; **Download evidence** exports them. References retain direct source links and version notes.
Published references are fallible; disputed, missing, unmatched-version and stale-audio
references are excluded from accuracy. Exact pitch class/mode accepts enharmonic and
Camelot equivalents. Unknown/ambiguous predictions count as abstentions. Agreement
between detectors is not proof of accuracy. A person can explicitly save a separately
verified reference without changing the library key.

The September 11 research inventory covers 24 recordings: 10 published references,
9 disputed, 3 needing version confirmation and 2 without published keys. No user audio
was uploaded. Synthetic C-major and silence checks passed for both detectors, but
full-library accuracy has not yet been measured. Essentia took about 45 seconds per
synthetic invocation here, including startup; full recordings may take longer.

### Command-line backfill for an existing library

During development, run `node tools/mix-key-backfill.ts` while `npm run dev:mix` is
open to preview missing bass/key analyses. Add `--run` to process the list, one song
at a time. Saved results—including Unknown—are skipped; `--reanalyze` includes them.
Completed results stay saved, so running it again resumes missing work. Errors are
reported per song. Ctrl+C stops after the current song finishes.

This temporary backfill uses existing bass stems; songs without them are skipped.
It does not separate tracks, generate waveform/beat analysis, or change import behavior.
There is no new bulk button in the library.
