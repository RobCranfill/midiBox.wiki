# MIDI notes and messages

The overall approach is this: 
 * The DM6 is not changed at all.
 * Program the SR-16 to use the appropriate MIDI notes that the DM6 puts out. (This is only one note, Tom 3.)
 * Program the MPKmini to use appropriate notes and Program Change messages for the SR-16.

## DM6
The DM6 is not changed at all.

	snare	D2
	HH	A#2
	crash	C#3
	tom 1	C3
	tom 2	A2
	tom 3	G2
	ride	D#3
	kick    ???

DM6 must be in MIDI mode:

To select the MIDI output format:
  1. Press PATTERN to enter Pattern Select Mode.
  2. Press VALUE +/- to select "P–N" (internal format, the default setting) or "––N" (GM format).


## SR-16
 (from p 44 SR-16 ref man)

    Drum Pad  Note  Piano
    --------- ----  -----
    Kick      036   C1
    Snare     038   D1
    Tom1      048   C2
    Tom2      045   A1
    Tom3      041   F1
    Ride      051  D#2
    Crash     049  C#2
    OpenHH    046  A#1
    ClosedHH  042  F#1
    Claps     039  D#1
    Perc1     065   F3
    Perc2     067   G3

The standard DM6 notes map correctly for the SR-16, except for
*  Tom #3 outputs MIDI note 43; the SR-16 default is 41.

NOTES: The ride cymbal volume from SR-16 is faint. (Is this true for all drumsets? Or just on Rock1 set?)




