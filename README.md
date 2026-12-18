# Atolla v1.0 — alternate firmware for the Qu-Bit Nautilus

Atolla adds a "hidden" mode to the Nautilus eurorack delay that tunes its delay lines to
the notes of a V/Oct sequence (via the Chroma CV jack). Whatever sequence you feed into the
module rings out through up to eight tuned lines as strummed, sustained notes, with inversions,
chord freeze, reverb and six swappable Chroma effects. The stock Nautilus delay is still
available, allowing users to seamlessly swap between both modes.

Think of Atolla as a cross between Mutable Instruments Rings and Qu-Bit Nautilus.

### Special thanks to cvasqxz

The creation of this alternate firmware relies heavily on the work done by
[cvasqxz](https://github.com/cvasqxz/nautilus). A special thanks to them for creating and
sharing the Nautilus firmware reconstruction.

**Unofficial firmware. This is NOT official Qu-Bit firmware and it is NOT supported by Qu-Bit
Electronix.** Please DO NOT contact Qu-Bit for help, questions or troubleshooting of this
firmware. Qu-Bit has allowed it to be shared on that condition. This is designed to only run
on a Qu-Bit Nautilus.

Installing this unofficial firmware is at your own risk. To go back to the stock firmware,
install the official release from Qu-Bit.

## INSTALLING

Nautilus installs firmware from its USB drive:

1. Download `Nautilus_Atolla_v1.0.zip` from the [Releases page](../../releases/latest) and unzip it.
   Copy `Nautilus_Atolla_v1.0.bin` onto the Nautilus USB drive. Make sure it is the only
   `.bin` file on the drive.
2. Safely eject the drive and plug it back into the Nautilus.
3. Power up your case. Note: you may see white LEDs for a few seconds before the module starts.

Use the USB drive method, not a "Flash to Daisy" web button or a DFU programmer. Atolla is
built to be loaded by Nautilus's own bootloader from the USB drive.

To go back to stock, remove the Atolla bin file from the USB and replace it with the official
Nautilus firmware from Qu-Bit's website.

## MODE SWITCHING

Hold **Delay Mode button + Feedback Mode button for 3 seconds** to switch between stock Nautilus and Atolla.
(the middle two buttons on the top of the module)
The module remembers the mode after power-off.
As a visual aid, the Freeze LED remains red when Atolla mode is activated (white while a chord is frozen).

## V/OCT PITCH CALIBRATION - IMPORTANT!

Atolla plays tuned chords, so it is recommended to calibrate the Chroma input after installing.
It takes less than a minute and you should only have to do this once.

1. Switch to Atolla mode (hold Delay Mode + Feedback Mode for 3 seconds).
2. Patch a sequencer or MIDI-CV interface into the Chroma jack.
3. Press Shift + Freeze. (The kelp LEDs will blink white slowly)
4. Send a constant note at exactly 1 V (C1), then press Freeze. (The kelp LEDs will now blink fast)
5. Send a note at exactly 3 V (C3), then press Freeze.

The kelp LEDs then light up for a second:
- Green: calibration saved.
- Red: rejected, because the two notes weren't two octaves apart. Nothing was changed; check
  the notes and start again from step 3.

To cancel partway through, press Shift + Freeze again.

On most sequencers and MIDI-CV interfaces, 1 V and 3 V are two C notes two octaves apart
(often C1 and C3, but it varies by device). Atolla should technically still work without calibration
but chords may be slightly out of tune.

## FUNCTIONALITY

LEFT SIDE:

| Control | What it does |
|---|---|
| Sensors | Controls the number of distinct notes that play from the chroma sequence: counter-clockwise = 2 notes, clockwise = all 8 |
| Dispersal | Controls the time between each note that plays: Clocked (default): Unison, 1/32, 1/16T, 1/16, 1/8T, 1/8, 1/8D, 1/4, 1/2, 1/1 |
| Delay Mode button + Shift | Activates an un-clocked variant of the Dispersal mode: counter-clockwise = 0 ms, clockwise = 1000 ms |
| Attenuverter 1 | Sets attack and dampening amount of all notes: First 0-25 % of knob = pluck from bright to muted. 25-100 % = attack from 5 ms to 8 s |
| Attenuverter 1 + Shift | Sets the input level (same as stock Nautilus) |
| Mix | Sets dry/wet amount (same as stock Nautilus) |
| L/R Audio inputs | The sound that excites the tuned lines (anything works: noise, drums, synths, field recordings) |

CENTER TOP:

| Control | What it does |
|---|---|
| Freeze input/button | Each trigger freezes or releases the chord for a sustained pad-like sound. Can be triggered manually or with a signal |
| Delay Mode button | Fade, Doppler (short note glide), Shimmer (medium note glide), De-shimmer (long note glide). More info below |
| Delay Mode button + Shift | Activates an un-clocked variant of the Dispersal mode: counter-clockwise = 0ms, clockwise = 1000 ms |
| Feedback Mode button | Stereo pattern: Normal, Stereo Ping Pong, Stereo Rotation, Random Stereo Placement |
| Feedback Mode button + Shift | Toggles on more variation in note voicings, resulting in more frequent voice swapping |
| Purge input jack | Expects to receive a trigger/gate signal: a rising edge tells Atolla to include whatever note is currently at the V/Oct Chroma input in the chord |
| Purge button | Short press: clear the lines and forget the stored notes. Hold 1 s: stop reading new notes from the input jack (chord hold); hold 1 s again to resume |
| Purge button + Shift | Resets Atolla's settings to their defaults: delay mode, stereo pattern, input level, reverb, transpose, detune and phaser feedback |

CENTER MIDDLE:

| Control | What it does |
|---|---|
| Resolution | Octave transposition of the chord: left side is lower, right side is higher |
| Resolution + Shift | Allows the user to transpose the notes by semitone: 0 at the center, +-12 semitones by turning to L/R side |
| Reversal | Controls chord inversions: panning from left to right lifts the lowest note up an octave; fully right, the whole chord is an octave up |

RIGHT SIDE:

| Control | What it does |
|---|---|
| Chroma CV input | V/Oct pitch input: informs what to tune each note of the chord to (feed it a sequence) |
| Clock input | Sets the tempo for the strum divisions (set by Dispersal) and the Rotate stereo pattern (one pulse = a quarter note; 120 BPM by default if none) |
| Chroma knob | Chooses the effect: Low pass, High pass, Bit Crush, Wow/Flutter (UNIQUE TO ATOLLA), Phaser (UNIQUE TO ATOLLA), Ensemble (UNIQUE TO ATOLLA) |
| Chroma knob + Shift | Sets the LED brightness (same as stock Nautilus) |
| Depth | Amount of the chosen effect |
| Depth + Shift: Phaser mode | Adjusts the feedback amount of the Phaser effect |
| Feedback | Sets the note decay time |
| Attenuverter 2 | Sets the Reverb amount (same reverb as stock Nautilus) |
| Attenuverter 2 + Shift | Sets the detune amount between delay lines sharing a note |

OTHER NOTES:

Any time the Purge CV jack receives a gate/trigger, the LED blinks red.

The delay lines (aka notes) hold the last 8 notes read from the Chroma jack/Purge jack.
A repeated note gets its own line, so repeats double a pitch and the detune spreads them into a chorus.

When a knob has a Shift job, the job only takes over once you deliberately turn the knob,
starting from where the knob is. A bump while holding Shift changes nothing.

While Shift is held, the left and right meters show CPU load (average and peak).

### DELAY MODES EXPLAINED:

- **Fade:** a new note restarts its line with a pluck, and the old note rings out underneath.
- **Doppler:** lines bend quickly to new notes (about 25 ms).
- **Shimmer:** lines glide to new notes (about 70 ms).
- **De-shimmer:** slow glides (about 200 ms).

### CHROMA EFFECTS EXPLAINED (Chroma knob, left to right; Depth sets the amount)

Lowpass, highpass, crush, wow & flutter, phaser, ensemble. wow & flutter, phaser, and ensemble
are new additions I created specifically for Atolla as the stock Nautilus effects did not
play as nicely with the sound of Atolla.

- **Wow & flutter:** a wobbly tape transport with warm tape saturation, from a faint shimmer
  to a seasick warble.
- **Phaser:** Depth fades it in, then sets the sweep from a 50-second cycle up to 40 Hz.
  Shift + Depth sets the feedback.
- **Ensemble:** a string-machine chorus that spreads the chord wide.

I'm working on a vowel filter effect which will be released at a later date. (time stamp: 12/18/26)

In Atolla, Chroma effects treat both the dry and the wet signal, so with Mix fully dry
they still work on your input. Now you have extra effects in your rack. Yay!

Mode, transpose, detune, phaser feedback, steady voicing and the V/Oct calibration are saved
across power cycles

## FYI:

Very high notes in your sequence ring as long as everything else at high Feedback.
If one sits on top of the chord, lower it in the sequence or bring Feedback down.

Slow strum divisions at slow tempos repeat: each line's view of your input reaches back
about 5.5 seconds, so past that the strum starts over.

## Credits and licences

Atolla mode by dante drives. Built on a community reconstruction of the Qu-Bit Nautilus v1.2.0
firmware by cvasqxz (github.com/cvasqxz/nautilus); the stock Nautilus code remains Qu-Bit
Electronix's, shared with their permission.
Also uses libDaisy and DaisySP (Electrosmith), coreJSON (Amazon) and a reverb ported from
Mutable Instruments' Rings (Emilie Gillet), all MIT-licensed. See
[THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt).

Provided as is, without warranty.
