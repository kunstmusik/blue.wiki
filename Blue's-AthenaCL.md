_Author: Menno Knevel_

# AthenaCL in Blue

It took me quite some time to understand the construction of ideas behind AthenaCL, but once you understand, it is logical, although sometimes rigid in its use. This reason, together with the fact that it is NOT possible to set a seed value, has kept me from using AthenaCL.

Without being able to give a seed, every time events are generated they are generated using the clock time as its seed – and the clock never has the same time. When you decide you like a certain combination of events and wish to keep it, you better forget it, as the next time you wil be running the same AthenaCL commands, a new set of possibly very different events will be produced. In that sense, you can see AthenaCL as unreliable. The only option then is to Freeze the ExternalObject, hope you like the frozen pattern, or simply accept the fact that it will be the same but different every time... 

On one hand, the outcome of the events may be unreliable (but produced within the severe set of rules), on the other hand it is also surprisingly fun! And fun is an important incentive to “play and enjoy” with the sound material.  Soccer icon Johan Cruyff spoke the famous words: “Every advantage has its disadvantage.”

## How Blue handles AthenaCL

The flexibility of Blue, in that it is easy to make Objects shrink or stretch, and the moving around of this Object in the composition, the way it is designed to integrate external score programs such as AthenaCL, makes it even more fun and appealing to want to use it.

Stretching an ExternalObject also re-evaluates the start times of the events produced by AthenaCL. Stretching produces more room in between the notes, shrinking makes the pattern dense – sometimes so dense that notes become a sound texture that resembles grain modulation. Fading in and out such Objects can produce nice, moving-over-time textures.

The command in the ExternalObject for calling AthenaCL and giving back the score is “python athenaPipe.py $infile”. Steven Yi, creator of Blue, made a little program athenaPipe.py that models the contents of the AthenaCL commands sent from Blue so, that the score that comes back into Blue is ready for use. Be sure to put this program in your PYTHONPATH. 

A way to add comments (#blah) was added. This is very useful, because AthenaCL uses acronyms for commands ; it’s pretty compact and looks like an alien language. Comments are inevitable here, as well as keeping the manual of AthenaCL open…

## Basic Layout in Blue of an AthenaCL ExternalObject

1. set EventMode to CsoundExternal. EXAMPLE: emo ce = set EventMode Output to CsoundExternal
2. choose the TextureModule. EXAMPLE: tmo ha = set TextureModule Output to HarmonicAssembly. The TextureModule has great impact on how the timing and note pitches or chords are formed.
3. input notes. EXAMPLE: pin pathA C7, B3 means that a path (pitches of notes) with the name “pathA” will be created to hold the notes C7 and B3.  May also contain groups of notes. EXAMPLE: pin b D2, E1,y,y,B5,B6,y,n meaning create a path called b that holds 1 group of the 2 notes D2 and E1, then create another group that contains B5 and B6.

In AthenaCL this will translated to:

pi{}ti{} :: pin
name this PathInstance: b
enter a pitch set, sieve, spectrum, or set-class: D2,E1
      SC 3-2B as (D2,E1)? (y, n, or cancel): y
      add another set? (y, n, or cancel): y
enter a pitch set, sieve, spectrum, or set-class: B5, B6
      SC 4-6 as (B5,B6)? (y, n, or cancel): y
      add another set? (y, n, or cancel): n
PI b added to PathInstances.
Hence the y,y and y,n in this command – we are just following the layout of the AthenaCL program.
Numbers may be used also instead of note names.

A bigger weight can be given to a group of notes,
EXAMPLE: pidf 1,2 where the notes in the second group (B6,B7) will be 2 times more present than the notes of the first group (D2,E1)

4. create the texture that contains the path (notes).
EXAMPLE: tin a 1 3 creates a new texture called “a” and has 3 extra p-fields p4, p5, p5

It is easy to get an empty window because it is easy to make mistakes when inputting data. When you create 3 extra p-fields as in the example “tin a 1 3”, these p-fields expect to be named: x0, x1 and x2...

...###under construction###...                                                