# Launchkey controller prototype

Click the **Launchkey** status in the footer, or open the bug button → **Controllers**
while in **Play**. The footer status works even with no loaded tracks or audio playing;
it distinguishes a linked port awaiting input from received controller messages.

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
| Top pads 3–6 | Deck A–D Play/Pause, green |
| Top pads 7–8 | Focused deck Sync / Play-Pause |
| Bottom pads 5–8 | Deck A–D hold Cue, orange |
| Play / Stop | Global playback controls |

Focus chooses what the knobs control; it does not load a song. The dedicated A–D
Play/Cue pads work in any focus, including Master. Loop/jump pads require a loaded deck and keep the normal beat-grid and loop
rules. The panel's Deck A–D and Master buttons offer the same focus selection.

Hold a deck's Cue pad for temporary audition. Press that deck's Play pad while still
holding Cue to keep playback running when you release Cue. Releasing Cue, disconnecting
or changing focus clears the held gesture safely. These are transport Cue controls,
not headphone monitoring switches.

Once configured, **Auto-connect remembered Launchkey** restores the selected pair and
Screen labels preference when the app opens in Play, when you return to Play, and after
unplugging/replugging. It never starts playback. Only the remembered device is used;
ambiguous or unavailable ports stay visible instead of choosing another device.

Closing the debug panel leaves the controller connected. Switching to Prep releases
it until Play resumes. **Disconnect** releases the pair and turns automatic connection
off until you check Auto-connect again or explicitly connect. Unchecking Auto-connect
prevents future reconnections without interrupting an existing connection. If the browser
needs a permission gesture, use Find MIDI ports once; the app does not keep prompting.
If you change to a Custom mode on the keyboard, those controls stop controlling mix[flow].
For the standard knob mapping, hold Shift and choose Plugin mode again.

The **Controller debug log** shows discovery, permission, detected ports, connection
results and incoming/outgoing MIDI messages. Use it to check whether a physical control
is sending anything. **Clear messages** clears this bounded log. If SysEx permission
fails, retry discovery with Screen labels unchecked. To enable labels later, disconnect,
tick Screen labels, find ports again and reconnect.

The panel has been visually checked in Electron, and the user has confirmed hardware
control responds. Native knob and pad packets were captured. Continuous fader/knob input applies its first value immediately, then updates at most
60 times per second using the latest value, without building a queue. Relative turns
are summed. Button and pad press/releases remain immediate. Knob positions are not
echoed back into the moving encoder; the keyboard’s
acceleration is preserved. Hardware display/LED feedback is changed-only and capped at 20 updates per second.
The debug log refreshes in small batches and ignores unused clock/aftertouch traffic.
Rate counters show incoming messages, control applications, mixer updates and outgoing
traffic to help diagnose stalls. Status distinguishes ports opened from actual received input. Other
controls, LEDs, screen labels and the refined knob feel still need physical confirmation.
