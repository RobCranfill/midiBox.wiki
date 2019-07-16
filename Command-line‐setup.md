# Set up MIDI connections
You can see if everything's hooked up with

	pi@midibox:~ $ 	aconnect -io
	client 0: 'System' [type=kernel]
	    0 'Timer           '
	    1 'Announce        '
	client 14: 'Midi Through' [type=kernel]
	    0 'Midi Through Port-0'
	client 16: 'MPKmini2' [type=kernel]
	    0 'MPKmini2 MIDI 1 '
	client 20: 'e-drum' [type=kernel]
	    0 'e-drum MIDI 1   '
	client 28: 'MidiSport 1x1' [type=kernel]
	    0 'MidiSport 1x1 MIDI 1'

with the important things being that we have clients named **MPKmini2**, **e-drum**, and **MidiSport 1x1**.


# Scripts
`connect.sh`

	#!/bin/bash
	# connect the DM6 and the MPKmini to the SR18
	aconnect -x
	aconnect e-drum 'MidiSport 1x1'
	aconnect MPKmini2 'MidiSport 1x1'
	aconnect -l


# Useful stuff

View notes going around; uses `grep` to filter out the 'Active Sensing' messages:

    aseqdump -p e-drum | grep note

