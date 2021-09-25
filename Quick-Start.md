# How do I setup Lexicon?

Once added to your project, Lexicon will automatically initialise its core functionality when you load the game. There's no "master" initialisation function that you need to run. 

In addition to this, Scribble requires that you explicitly add fonts for use with Scribble. This is a four step process:

Add a normal GameMaker font resource through the IDE
Click the Regenerate button in font dialogue inside the GameMaker IDE
Open the fonts folder (can be done by right clicking on the font and pressing "Open in Explorer")
Add the font's .yy file as an Included File (via datafiles in the project directory, or by the "Included Files" menu)
Add some code that instructs Scribble to use the font