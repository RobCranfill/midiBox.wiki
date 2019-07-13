Set up MIDI connections

	pi@midibox:~ $ aconnect -x

	pi@midibox:~ $ aconnect -lio
	client 0: 'System' [type=kernel]
	    0 'Timer           '
	    1 'Announce        '
	client 14: 'Midi Through' [type=kernel]
	    0 'Midi Through Port-0'
	client 20: 'MidiSport 1x1' [type=kernel]
	    0 'MidiSport 1x1 MIDI 1'
	client 24: 'e-drum' [type=kernel]
	    0 'e-drum MIDI 1   '

	pi@midibox:~ $ aconnect 24 20

	pi@midibox:~ $ aconnect -lio
	client 0: 'System' [type=kernel]
	    0 'Timer           '
	    1 'Announce        '
	client 14: 'Midi Through' [type=kernel]
	    0 'Midi Through Port-0'
	client 20: 'MidiSport 1x1' [type=kernel]
	    0 'MidiSport 1x1 MIDI 1'
	        Connected From: 24:0
	client 24: 'e-drum' [type=kernel]
	    0 'e-drum MIDI 1   '
	        Connecting To: 20:0


Useful stuff

View notes going around: (must grep out the 'Active Sensing' crap)

    aseqdump -p 24 | grep note

