###January 11 meeting with Dhru and Noah
Issues to be resolved:

- Multi line text (Dhru)
- Lists - list of statements for each type of proof (Joe)
- Mathematical Text (Noah)

Next meeting on Thursday Jan 14 at 5.30 PM

###January 14 meeting
Progress made, outputting a MathJax symbol in the Blockly workspace by testing incorporation of the foreignObject tag.
This incorporation will theoretically solve both problems of Multi-line text and Mathematical text.

Some modification to core Blockly files may be necessary for this implementation.

Issues to be resolved:
- Implementation of the foreignObject tag within the block constructor.
- Combining MathJax and Multi line text within foreignObject.
- Lists of statements for each type of proof.

Next meeting on Thursday Jan 21 at 5:30 PM
(No meeting on January 18th due to the Holiday)

###January 21 meeting
Implemented a new blockly element, FieldHTML, that creates a new SVG foreignObject as a block. 

Some modification to core Blockly files may be necessary for this implementation to allow custom HTML value.

Issues to be resolved:
- Add custom inline HTML for the new block, to support any HTML
- Load HTML into a hidden part of the webpage to automatically figure out the width and height of the element for the FieldHTML block
- Possible method for MathJax implementation: Load math symbol text as hidden text, as specified above, then let MathJax convert the text into aesthetically pleasing AsciiMath, and then copy that text into the blocks when needed.
