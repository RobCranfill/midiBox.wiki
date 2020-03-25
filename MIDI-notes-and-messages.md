# MIDI notes and messages

The overall approach is this: 
 * The DM6 is not changed at all.
 * Where needed, program the SR-16 to use the appropriate MIDI notes that the DM6 puts out. (This is only needed for one note: Tom 3.)
 * Program the MPKmini to use appropriate notes and Program Change messages for the SR-16.

## DM6
### Default pad/node assignments

The DM6 will be used in MIDI "GM" mode, where the pad/note assignments cannot be changed. Fine.

The following pad/note assignments were found via `aseqdump -p e-drum | grep note`.

    Pad      Note
    -------  ----
    snare     38
    rimshot   40
    tom 1     48
    tom 2     45
    tom 3     43
    kick      36
    HH open   46
    HH closed 42
    HH pedal  44
    crash     49
    ride      51

**The DM6 must be in MIDI "GM" mode**

To select the MIDI output format:
  1. Press PATTERN to enter Pattern Select Mode.
  2. Press VALUE +/- to select "P–N" (internal format, the default setting) or **"––N" (GM format)**.


## SR-16
### Default pad/node assignments (from p 44 SR-16 ref man)

    Drum Pad  Note
    --------- ----
    Kick      036
    Snare     038
    Tom1      048
    Tom2      045
    Tom3      041
    Ride      051
    Crash     049
    OpenHH    046
    ClosedHH  042
    Claps     039
    Perc1     065
    Perc2     067

The standard DM6 notes map correctly for the SR-16, except for
*  Tom #3 outputs MIDI note 43; the SR-16 default is 41.

NOTES: The ride cymbal volume from SR-16 is faint. (Is this true for all drumsets? Or just on Rock1 set?)




