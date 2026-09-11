# Launchkey controller prototype

Open the bug button → **Controllers** while in **Play**. A track must be present in the
library to use the existing debug workspace.

1. For keyboard screen labels, tick **Screen labels** before finding ports. This requests
   SysEx permission; ordinary controls and LEDs work without it.
2. Click **Find MIDI ports**. A single matching pair is selected for you. Otherwise choose
   the Launchkey **DAW Out** input and **DAW In** output.
3. Click **Connect Launchkey**. This enables the keyboard's native DAW mode and sets
   encoders to Plugin, pads to DAW and faders to Volume. It does not start playback.

The connected keyboard identifies itself to macOS as **Launchkey MK4 61**. This prototype
uses the documented native MK4 protocol; it is not MCU or HUI. Other generations are not
verified. Avoid having another DAW control the same DAW pair simultaneously.

| Control | Mapping |
|---|---|
| Faders 1–4 | Deck A–D gain |
| Faders 5–8 | Unused |
| Fader 9 | Master gain |
| Fader buttons 1–4 / 9 | Focus deck A–D / Master |
| Knobs 1–7 | Focused deck/master Send A, Send B, filter, low/mid/high EQ, trim |
| Knob 8 | Unused |
| Top pads 1–2 | Selected deck back/forward one beat |
| Bottom pads 1–4 | Quick loop, half loop, double loop, loop on/off |
| Other pads | Unused |
| Play / Stop | Global playback controls |

Focus chooses what the knobs control; it does not load a song. Master focus leaves pads
inactive. Loop/jump pads require a loaded deck and keep the normal beat-grid and loop
rules. The panel's Deck A–D and Master buttons offer the same focus selection.

Closing the debug panel leaves the controller connected. **Disconnect**, switching to
Prep, or leaving the app releases it. After unplugging/replugging, reconnect explicitly.
If you change to a Custom mode on the keyboard, those controls stop controlling mix[flow].
For the standard knob mapping, hold Shift and choose Plugin mode again.

The **Controller debug log** shows discovery, permission, detected ports, connection
results and incoming/outgoing MIDI messages. Use it to check whether a physical control
is sending anything. **Clear messages** clears this bounded log. If SysEx permission
fails, retry discovery with Screen labels unchecked. To enable labels later, disconnect,
tick Screen labels, find ports again and reconnect.

The panel has been visually checked in Electron and the adapter has automated coverage.
Physical control, LED and display behavior still needs the hardware trial; port identity
alone does not establish every control works.
