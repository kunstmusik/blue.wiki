_Author: Menno Knevel_

# AthenaCL in Blue

It took me quite some time to understand the construction of ideas behind [AthenaCL](http://www.flexatone.org/athena.html), but once you understand the basics, it is logical, although sometimes rigid in its use. A type error is done in the blink of the eye and hard to detect as there is no feedback at all. This reason, together with the fact that it is NOT possible to set a seed value, has kept me from using AthenaCL extensively.

Without being able to give a seed, every time events are generated, they are generated using the clock time as its seed – and the clock always changes. When you decide you like a certain combination of events and wish to keep it, you better forget it, as the next time you will be running the same AthenaCL commands, a new set of possibly very different events will be produced. In that sense, you can see AthenaCL as unpredictable and even unreliable. The only option then is to Freeze the ExternalObject, and hope you like this frozen texture, or simply accept the fact that it will be the same but different every time... 

On one hand, the outcome of the events may be unreliable (but produced within the set of rules), on the other hand it is also surprisingly fun! And, as you know, fun is an important incentive to “play and enjoy” with the sound material.  Soccer icon Johan Cruyff spoke the famous words: “Every advantage has its disadvantage.”

## How Blue handles AthenaCL

The flexibility of Blue, in that it is easy to make Objects shrink or stretch, and the moving around of this Object anywhere in the composition, the way it is designed to integrate external score programs such as AthenaCL - all this makes it even more fun and appealing to want to use it.

Stretching an ExternalObject also re-evaluates the start times of the events produced by AthenaCL. Stretching produces more room in between the notes, shrinking makes the pattern dense – sometimes so dense that notes become a sound texture that resembles grain modulation. Fading in and out such Objects can produce nice, moving-over-time textures.

The command for calling AthenaCL, using the ExternalObject and giving back the score is “python athenaPipe.py $infile”. Steven Yi, creator of Blue, has made a little program athenaPipe.py that forges the contents of the AthenaCL commands sent from Blue so, that the score that comes back into Blue is ready for use. Be sure to put this program in your PYTHONPATH, so your system will find it. If not, put in the whole path. On Linux systems, the path will most likely be /usr/local/lib/python2.7/dist-packages or the like.
![score](http://members.home.nl/mag.knevel/Blue's AthenaCL/score.png)

A way to add comments (#blah) was added to AthenaPipe.py. This is very useful, because Blue uses the acronyms for commands of AthenaCl ; it’s a pretty compact language and looks alien. Comments are important here for later reference, as well as keeping the manual of AthenaCL open to check out all the options…

## Basic Layout in Blue of an AthenaCL ExternalObject

In short, what we will be doing here is creating - in Csound terms - p1, p2, p3 and p4 (notes):
1. set EventMode to CsoundExternal. EXAMPLE: emo ce = set EventMode Output to CsoundExternal
2. choose the TextureModule. EXAMPLE: tmo ha = set TextureModule Output to HarmonicAssembly. The TextureModule has great impact on how the timing and note pitches or chords are formed.
3. input notes. EXAMPLE: pin pathA C7, B3 means that a new path instance (pitches of notes) with the name “pathA” will be created to hold the notes C7 and B3.
4. create the texture that contains this path (notes).
EXAMPLE: tin a 1 1 creates a new texture called “a” and has 1 extra p-field p4

Inputting notes may also contain groups of notes. EXAMPLE: pin b D2, E1,y,y,B5,B6,y,n meaning: create a path instance called "b" that holds 1 group of the notes D2 and E1, then create another group that contains B5 and B6.

In AthenaCL this will be translated to:

![PIN](http://members.home.nl/mag.knevel/Blue's AthenaCL/pin.png)

Hence the y,y and y,n in this command – we are just following the layout of the AthenaCL program.
(Note that also numbers may be used instead of note names.)

A bigger weight can be given to a group of notes, if you want to hear more of those notes than the notes in another group.
EXAMPLE: pidf 1,2 where the notes in the second group (B6,B7) will be 2 times more present than the notes of the first group (D2,E1)

## More score for more p-fields please!

In the previous example, a rudimentary score was created; the start times were entirely  determined by the TextureModule, "ha" in this case. Other TextureModules will result in different timings or chords, but also in how pitches are being changed according to the rules of that particular TextureModule. The TextureModules themselves have some presets, that make them how they react to the timing of the events and the modifying of the notes (like transposition or octave scaling). These presets, or "selectors" can be modified at will. But it's better to start with the presets, as there is already so much going on....easy does it!

Here are some examples of what small changes to some parameters can provoke:
....to do...
  
Caveats: 
* When you create 3 extra p-fields as in the example “tin a 1 3”, these p-fields expect to be named: x0, x1 and x2...
* when editing the externalObject, be sure that you do not leave your cursor blinking on an extra, empty line. When an extra empty line is created, AthenaPipe.py will see that as an extra, but empty p-field. Result is: no result,an empty window with no events...


...###under construction###... sounding examples needed...soon                                                