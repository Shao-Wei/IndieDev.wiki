
[Dialogue Systems in Double Fine Games](https://www.youtube.com/watch?v=0hMiPBe_VRc), Anna Kipnis, Double Fine, GDC'15

### Summary ###
- Deliver dialogues using *Word*, so you can have team members to discuss and add modifications
- Confirmed lines are added to the **master list** (simple spreadsheet), where unique code (somehow human readable) is assigned to each line (and it's translation, audio file)
- You can then have tools to transfer master list to in game file type. Changes is made on the master list without tampering the unique code, so that the asset binding are always in place
- Python tool to transfer master list to .json
- Careful with character encoding, make sure the font has all the characters you need for localization. 
	- See article [Must Know about Unicode and Character Sets](https://www.joelonsoftware.com/2003/10/08/the-absolute-minimum-every-software-developer-absolutely-positively-must-know-about-unicode-and-character-sets-no-excuses/)
- Some must do features
	- interruptible
	- pause time before line
	- line sets
- Scratch recording- use your own voice as prototype to detect problems from the dialogue
- Audio pipeline- Get *Audio Middleware*
	- Scripts generated for the actor (as much context)
	- Small modifications on the line to fit the sound
	- Back up original sound tracks
	- Cut and normalize the fractions
	- Animation Glad I won't need to worry about animation
- Write 5 variations of common lines and record more versions of hmm lines
- **Think of  dialogue as a game mechanic**

### Thoughts ###
- Reactions for each quest are interruptible. However if a line is interrupted by, say end of recording, the character states"Never mind" and the quest assignment or reward claim is removed
- Dialogue IS a critical part to *Extraction Plan*. Dialogue determines the feeling of a survival TV program