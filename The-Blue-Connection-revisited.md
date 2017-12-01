--**under construction**--
author: Menno Knevel

# Lighter and Faster

There is a way to connect two computers, run Blue on one computer and a DAW on another, and let Blue do the controlling of that DAW. This can be done by the Jack Transport mechanism, as i describe here: https://github.com/kunstmusik/blue/wiki/The-Blue-Connection

But there is a better way to achieve this, using the OSC protocol. This protocol is better, because
* it is very fast
* it is very precise, in that you can now control the DAW from Blue within the resolution of 1 sample
* does not clutter the network as Jack Transport does, so
* the secondary computer, that is being controlled by Blue, responds faster

A Sound SoundObject can be downloaded from BlueShare, called OSC control.

![OSC Sound SoundObject](http://members.home.nl/mag.knevel/OSC/OSCobject.png)

# Ardour is a Slave!

Playing, recording and editing sounds in a non-destructive way has always been the foundation, but recently Ardour has been upgraded with a good Midi system.

![Ardour](http://members.home.nl/mag.knevel/OSC/Ardour.png)

Because the OSC protocol works on a one sample level resolution, one of the Clocks of Ardour can be set to "samples". This is a handy feature, because entering a certain sample position the OSC control Object of Blue and running Blue,  forces the playbackhead of Ardour to move to this sample number. Very precise at almost no network cost.

![samples](http://members.home.nl/mag.knevel/OSC/samples.png)

Ardour is [well suited](http://manual.ardour.org/using-control-surfaces/controlling-ardour-with-osc/) for OSC. Lucky for us, the Midi system works great, as in the Editor view of Ardour, the notes can be created but also midi controllers - not unlike the Automation Lines in Blue - can be drawn or recorded in a separate track under the notes. This produces a good overview of midi notes and controllers.