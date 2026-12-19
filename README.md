# Kai Qin

I study Engineering Science at the Technical University of Munich (TUM). I DJ, play saxophone and write software for both.

### [Inpulse 200 for rekordbox](https://github.com/nkai7/rekordbox-inpulse-200) · C, CoreMIDI, Python

I built a macOS bridge so I could scratch, beatmatch and preview tracks in headphones with my Hercules DJControl Inpulse 200 in rekordbox.

After a fast scratch, the track kept moving when I lifted my hand. I traced the drift to queued MIDI events and grouped wheel movements into 4 ms intervals. In one forward scratch test, the time from release to the last position update in rekordbox fell from **219 ms to 21 ms**.

[How I measured it](https://github.com/nkai7/rekordbox-inpulse-200/blob/main/docs/engineering.md#measuring-release-response) · [Wheel handling code](https://github.com/nkai7/rekordbox-inpulse-200/blob/main/Helper/wheels.c)

### [Saxophone harmonics](https://github.com/nkai7/saxophone-harmonics) · Python, NumPy, pandas

The tallest peak in my saxophone recording was almost two octaves above the note I played. It was the fourth harmonic at **561.02 Hz**. The fundamental was **140.52 Hz**.

I adapted the peak tracker from my *Jugend forscht* research and tested it on my recording and on synthetic spectra where I could check the result by hand.

[See the spectrum](https://github.com/nkai7/saxophone-harmonics/blob/main/harmonics.svg) · [Explore the tests](https://github.com/nkai7/saxophone-harmonics/blob/main/tests/test_analyze.py)
