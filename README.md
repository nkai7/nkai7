# Kai Qin

I study Engineering Science at the Technical University of Munich (TUM). I DJ, play saxophone and write software for both.

### [Inpulse 200 for rekordbox](https://github.com/nkai7/rekordbox-inpulse-200) · C, CoreMIDI, Python

A macOS MIDI bridge for the Hercules DJControl Inpulse 200 and rekordbox 7. Supports vinyl scratching, beatmatching and separate headphone cueing.

After a scratch, the track kept moving even though my hand had stopped. I traced the drift to queued MIDI events and grouped wheel movements into 4 ms intervals. In one forward scratch test, the time from release to the last position update in rekordbox fell from 219 ms to 21 ms.

[How I measured it](https://github.com/nkai7/rekordbox-inpulse-200/blob/840e53eba631e126e7c6ab237f10635951997cee/docs/engineering.md#measuring-release-response) · [Wheel handling code](https://github.com/nkai7/rekordbox-inpulse-200/blob/840e53eba631e126e7c6ab237f10635951997cee/Helper/wheels.c) · [Latest commit · 19 Dec 2026](https://github.com/nkai7/rekordbox-inpulse-200/commit/840e53eba631e126e7c6ab237f10635951997cee)

### [Saxophone harmonics](https://github.com/nkai7/saxophone-harmonics) · Python, NumPy, pandas

A Python pitch tracker for a measured saxophone spectrum. Finds the 140.52 Hz fundamental even when the fourth harmonic is the strongest peak.

I adapted the peak tracker from my Jugend forscht research to show why the tallest peak can put the pitch almost two octaves too high. I tested it on my own saxophone recording and on synthetic spectra where I could check the result by hand.

[See the spectrum](https://github.com/nkai7/saxophone-harmonics/blob/bd0ef0c1ef673e28f7a54052f7ce56926616cdc1/harmonics.svg) · [Explore the tests](https://github.com/nkai7/saxophone-harmonics/blob/bd0ef0c1ef673e28f7a54052f7ce56926616cdc1/tests/test_analyze.py) · [Latest commit · 19 Dec 2026](https://github.com/nkai7/saxophone-harmonics/commit/bd0ef0c1ef673e28f7a54052f7ce56926616cdc1)
