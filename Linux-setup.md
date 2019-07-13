#Set up MIDI connections

connect.sh

	#!/bin/bash
	# connect the DM6 and the MPKmini to the SR18
	aconnect -x
	aconnect e-drum 'MidiSport 1x1'
	aconnect MPKmini2 'MidiSport 1x1'
	aconnect -l


#Useful stuff

View notes going around: (use grep to filter out the 'Active Sensing' messages)

    aseqdump -p e-drum | grep note

