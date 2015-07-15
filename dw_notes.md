TODO:

Ideas:
 - when students drag a block into text:
 	- if the block is a statement -> give a horizontal cursor (between lines)
 	- if the block is a part of a statment (like math blocks) give a | cursor, but only in valid places in code
 	- in coffee script condition, give meaningful indentations a background color
 		- like make the spaces grey, so it is clear that when you drag/drop in a block with scope (like for) you are also dropping in a space after it
 	- maybe do something similar color-wise when dragging in incomplete blocks 
 		- like when draggin in an if block, make the empty space where the test goes green (or whatever color the blocks are)



Logging:

	Blocks:
	 	- on block drop
	 	- on run
		- palette change
		- text changes in blocks mode
			(using cursor in blocks)
		- highlight/deleting of blocks
		- text changes (?)
			- like change text inputs into blocks

	Text:
	 	- on keypress (after some delay)
		- on run

	Hybrid:
	 	- on block drop
		- on keypress (after some delay)
	 	- on run
 		- palette change
 		- palette close

Log event options:
	pickblock
	change
	statechange & toggledone (I think this is for start/end of blocks <-> text transition)
	linehover
	change-palette

Logging Tables:
 	ProgramEvents:
 		studentID
 		project (from_dropdown)
 		timestamp
 		mode (blocks, text, hybrid)
 		log_event (textInput, mouseInput, run, close)
 		program_body
 		greyed_out_blocks
 		projectHTML
 		projectCSS

 	PaletteChanges:
 		studentID
 		project (from_dropdown)
 		timestamp
 		mode (blocks, text, hybrid)
 		palette_selected
