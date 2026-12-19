# Kai Qin

I study Engineering Science at the Technical University of Munich (TUM). I DJ, play saxophone and write software for both.

### [A MIDI bridge for rekordbox](https://github.com/nkai7/rekordbox-inpulse-200) · C, CoreMIDI, Python

I built a macOS bridge to use my Hercules Inpulse 200 with rekordbox. When the track kept moving after I let go, I traced the drift to queued MIDI events and grouped wheel movements into 4 ms intervals. In one forward scratch test, the time from release to the last position update in rekordbox fell from **219 ms to 21 ms**.

[How I measured it](https://github.com/nkai7/rekordbox-inpulse-200/blob/main/docs/engineering.md#measuring-release-response) · [Wheel handling code](https://github.com/nkai7/rekordbox-inpulse-200/blob/main/Helper/wheels.c)

### [Saxophone harmonics](https://github.com/nkai7/saxophone-harmonics) · Python, NumPy, pandas

Why did the tallest peak in my recording suggest a pitch almost two octaves too high? I adapted the peak tracker from my *Jugend forscht* project to show how it finds the **140.52 Hz** fundamental when the fourth harmonic at **561.02 Hz** dominates.

[See the spectrum](https://github.com/nkai7/saxophone-harmonics/blob/main/harmonics.svg) · [Explore the tests](https://github.com/nkai7/saxophone-harmonics/blob/main/tests/test_analyze.py)
