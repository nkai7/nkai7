# Kai Qin

I study Engineering Science at the Technical University of Munich (TUM). I DJ, play saxophone and write software for both.

### [Inpulse 200 for rekordbox](https://github.com/nkai7/rekordbox-inpulse-200) · C, CoreMIDI, Python

A macOS MIDI bridge for the Hercules DJControl Inpulse 200 and rekordbox 7. Supports vinyl scratching, beatmatching and separate headphone cueing.

When the track kept moving after I let go, I traced the drift to queued MIDI events. I grouped wheel movements into 4 ms intervals. In one forward scratch test, the time from release to the last position update in rekordbox fell from **219 ms to 21 ms**.

[How I measured it](https://github.com/nkai7/rekordbox-inpulse-200/blob/840e53eba631e126e7c6ab237f10635951997cee/docs/engineering.md#measuring-release-response) · [Wheel handling code](https://github.com/nkai7/rekordbox-inpulse-200/blob/840e53eba631e126e7c6ab237f10635951997cee/Helper/wheels.c) · [Latest commit · 19 Dec 2026](https://github.com/nkai7/rekordbox-inpulse-200/commit/840e53eba631e126e7c6ab237f10635951997cee)

### [Saxophone harmonics](https://github.com/nkai7/saxophone-harmonics) · Python, NumPy, pandas

A Python pitch tracker for a measured saxophone spectrum. Finds the 140.52 Hz fundamental even when the fourth harmonic is the strongest peak.

I adapted the tracker from my *Jugend forscht* project and tested it against my own recording and synthetic spectra with known answers.

[See the spectrum](https://github.com/nkai7/saxophone-harmonics/blob/bd0ef0c1ef673e28f7a54052f7ce56926616cdc1/harmonics.svg) · [Explore the tests](https://github.com/nkai7/saxophone-harmonics/blob/bd0ef0c1ef673e28f7a54052f7ce56926616cdc1/tests/test_analyze.py) · [Latest commit · 19 Dec 2026](https://github.com/nkai7/saxophone-harmonics/commit/bd0ef0c1ef673e28f7a54052f7ce56926616cdc1)
