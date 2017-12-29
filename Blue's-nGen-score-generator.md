--------------under construction-----------

_Author: Menno Knevel_

# nGen in Blue

## Motivation

Incorporated in Blue is JMask, a Java equivalent of CMask. It covers most of CMask's options and, as a GUI, provides a good overview. Great stuff - love it! nGen on the other hand has some characteristics that makes me want to have the choice between JMask and nGen, according to the results i'm looking for. Modeled after Score 11 from Aleck Brinkman, it's the same thing but different from JMask/CMask.

nGen strenghts:
* nice rhythms structures can be produced
* by nature, working with [chords](http://members.home.nl/mag.knevel/nGen/fused.ogg) are easy
* p-fields can be made interdependent: one p-field can have an impact on another
* working with note names is possible - not obligatory
* has a seed option, so random events can be controlled random events


In short - compared to JMask/CMask, it's a more musical system. The fact that nGen is also capable of creating Midi note events (where p4 = amplitude and p5 = pitch), prooves this. But it also able to easy generate hundreds of events for granulated sounds, using samples or other sources. In this regard, in my opinion, JMask would be the better choice; it gives a good overview of the granulations' movements in time due to it's GUI. And JMask provides for masks, or borders, so it is easy to model and control the generated events inside these borders.

So it's the same but different, dependent on what you want to achieve.

## End result

i have tried to push the BSB widgets of Blue to the max. It would have been nice to get an overview of all 12 p-fields from 1 to 12 going from top to bottom, but the values from the Vertical Slider goes from bottom to top :P . And you still have to have mastered already the textual nGen in order to be able to make the right choice from the DropDown Menu. What ís an improvement, in my opinion, is that the idea behind and structure of nGen is far better now. It makes it less a _black box_ and makes me want to try out stuff on-the-fly and more intuitively. Don't expect to always get a nice screen filled with hundreds of events when you push the TEST button of the ObjectBuilder - probably a user error due to incorrect choices or data text format. So, don't close the manual of nGen yet...

Where JMask and its GUI is a more drawing matter, the nGen score generator is 'choosing options and entering text'.

![beta](http://members.home.nl/mag.knevel/nGen/nGen_beta.png)

This is the original version of nGen:

![betatext](http://members.home.nl/mag.knevel/nGen/nGentext_beta.png)

As you can see, it's not a GUI like JMask that guides you through the process in that, when you click on an option, only those screens associated with this chosen option pops up. The nGen score generator does however make transparent how the syntax of nGen is organized; Dynamic Data Functions, Commands, Input Filter, Output filter - the structure and idea behind nGen is exposed to the user in an organized way. p-fields are read from left to right, like the textual version. nGen calculates completely each p-field before going to the next one. Some tricks can be applied, for example blah blah

## What not?

The nGen score generator is an ObjectBuilder Object. nGen is called by "ngen $infile $outfile" in the command line. Blue spits out the nGen code to nGen itself and receives the score data only! Everything else is stripped. This leads to that there are some differences between using nGen as a standalone program or its use from within Blue.

1. Comments, but also ftables are stripped (unlike the textual nGen). This means the ftables should be copied to the Tables Tab of Blue beforehand.
2. use of macro's, expressions and the File Preprocessing of the textual nGen are not possible.
3. a few textual functions and commands cannot be included, like 'rd' (= global random dev). This is replaced by 'dv' (= p-field rand dev) command and the global 'rs' (= global random seed), which makes it sufficient for most needs.
4. "only" 2 DDFs for one p-field are included in one ObjectBuilder Object, due to limited space on the computer screen.  
![mountainA](http://members.home.nl/mag.knevel/nGen/MountainA1.png)
The nGen score generator has 2 DDF windows, so it is possible to move from one set of values to a second set of values (DDF A --> DDF B). When you need to be able to make more "moves" just copy the ObjectBuilder, stick it to the previous one and you can go on "moving" another 2 times...
![mountainB](http://members.home.nl/mag.knevel/nGen/MountainB1.png)
As a sounding [example](http://members.home.nl/mag.knevel/nGen/mountain.ogg) for such use, the first ObjectBuilder Object is used (2 moves) that builds up the sonic tension with an opening lowpass filter, then closes again with a
![crossing](http://members.home.nl/mag.knevel/nGen/crossing.png)
This is done by crossing the 2 Objects.

The nGen ObjectBuilder and an example can be downloaded with this Blue file.

nGen - http://mikelkuehn.com/index.php/ng Author: Mikel Kuehn

_Blue version 2.7.3, januari 2018_