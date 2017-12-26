--------------under construction-----------

_Author: Menno Knevel_

# nGen in Blue

## Motivation

Incorporated in Blue is JMask, a Java equivalent of CMask. It covers most of CMask's options and, as a GUI, provides a good overview. Great stuff - love it! nGen on the other hand has some characteristics that makes me want to have the choice between JMask and nGen, according to the results i'm looking for. Modelled after Score 11 from Aleck Brinkman, it's the same thing but different from JMask/CMask.

nGen strenghts:
* nice rhythms structurs can be produced
* by nature, working with chords are easy
* p-fields can be made interdependend: one p-field can have an impact on another
* working with note names is possible - not obligatory
* has a seed option, so random events can be controlled random events


In short - compared to JMask/CMask, it's a more musical system. The fact thatnGen is also capable of creating Midi note events (where p4 = amplitude and p5 = pitch), prooves this. But it also able to easy generate hundreds of events for granulated sounds, using samples or other sources. In this regard, in my opinion, JMask would be the better choice; it gives a good overview of the granualtions' movements in time due to it's GUI. And JMask provides for masks, or borders, so it is easy to model and control the generated events inside these borders.

So it's the same but different, dependend on what you want to achieve.

## Endresult

i have tried to make use the BSB widgets of Blue to the max. It would have been nice to get an overview of all 12 p-fields from 1 to 12 going from top to bottom, but the Vertical Slider goes from bottom to top :P . And you still have to already know nGen so you can make the right choice from the DropDown Menu. What is an improvement, in my opinion, is that the idea and the structure of nGen is far better. This makes it less a black box and makes me want to try out stuff on-the-fly and more intuitively. Where JMask and its GUI is a more drawing matter, the nGen score generator is 'choosing options and entering text'...

----photo of nGen score generator----
----photo of nGen text---------


## What not?

The nGen score generator is an ObjectBuilder Object. The way to call nGen is "ngen $infile $outfile". Blue spits out the nGen code and receives the score data only! Differences with the textual nGen are:
1. Comments but also ftables are stripped (unlike the textual nGen). These ftables should be copied to the Tables Tab of Blue beforehand.
2. use of macro's, expressions and File Preprocessing options are not possible
3. some textual functions and command cannot be include, like 'rd' (= global random dev). This is replaced by 'dv' (= p-field rand dev) and the global 'rs' (= global random seed) is is sufficient for my needs.
4...

The nGen ObjectBuilder and an example can be downloaded with this Blue file.