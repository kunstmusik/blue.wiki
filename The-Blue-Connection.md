_Author: Menno Knevel_

This article describes how to connect 2 (or more) computers with blue/csound as a master controller.
This can be done if you use blue/csound together with Jack. Control over the time transport mechanism is done by JackTransport and some Jack utilities. All of the Jack utilities are already part of the greater Jack package, you won't have to build anything.
I'm working in Linux (Linux Mint + KXStudio) on both computers, but nowadays Jack is available for the Mac and Windows as well so this system should work there too. Some patchbay programs from KXStudio are used for making all the connections.

**WHY?**

My personal motivation is a new musical collaboration, where the musical partner is used to working with sequencer programs, such as Cubase, together with VST instruments. These programs and the midi protocol as such have their limitations, such as having to abide by the rules of the Twelve-Notes-in-an-Octave music notation and a resolution of only 128 steps (7 bits) for the controllers. Having to deal with limitations can force you to follow a predetermined direction. This can be a good thing - and this can be bad for the creative process. So blue/Csound should pave the way for algorithmic score generation and out-of-the-box thinking. We would like to create new pieces, each working with his own system, and synchronization should provide the bridge between these 2 worlds. 

What we want:
- run blue on the Master, so syncing is done from within blue
- run a sequencer program on the slave – being synced from the Master
- on the Slave, find a way to cut the sync when needed, run on his own in order to get some independent work done
- on the Slave, click on a button to get synced again with the Master

The idea is to control the timeline withJacktransport from the main machine, notorious for its great syncing resolution and timing. CSound has an opcode for this purpose:

```jacktransport icommand [, ilocation]```

where "icommand" starts and stops the playback head and the optional "ilocation" puts the playback head (in seconds) where you want it to be. The latter can prove to be interesting, as you can easily move the playback head to the same position in your sequencer and repeat some sections over and over again - independent of the timeline. It allows you to "hop" to where you want to go.

![startstop](http://members.home.nl/mag.knevel/The%20Blue%20Connection/startstop.png)

_in this example of blue, the green Object starts the jacktransport, the red Object stops it and moves the playback head to 50 seconds._

Another way to synchronize 2 machines over the network could be done using OSC or Midiclock. But i think in this case it would be more transparent to make some Generic Objects in blue containing the Jacktransport commands, but i have to admit i did not investigate the OSC option nor Midiclock yet. If you have positive experience with this method, please keep me posted. 

So, back to Jack! The advantage of using the Jack system is obvious; it lets you connect whatever program with, well, whatever program. And with the lowest latency possible. Watching a youtube instruction film about certain functions in Audacity while Audactiy and blue are open is no problem; there is no fighting over the same audiodriver and can live happily along side each other. If you want, there is a mixer, called JackMixer, that can adjust the volume control of the running programs.

I run Jack2, but it should make no difference whether you run Jack1 or Jack2.
To complicate matters, there are 2 utilities that are designed to make a connection between a master computer and a slave (or slaves) via Jack utilities: NetOne and NetJack2.

NetJack2 is the newer network utility, designed to make better use of packaging and transporting the audio and midi signals over the network. The packets over the network are presented in a smarter way than with using NetOne and should provide for a better result regarding audio dropouts (Xruns).
Unfortunately, although the readme text of JackNet2 says that JackTransport is part of the jack daemon, i do not see a way to get this working. There is no tranport option where you can switch it on or off. This issue is known to the developpers.

So i turned to the "older" Jack NetOne - with success!

# The Master….

Start Jack normally - perhaps from within Cadence (as i do) or via the terminal.
Then, from the terminal, enter this command:

```jack_netsource -H 192.168.1.129```

This command says he is the Boss and the Slave (192.168.1.129) should listen.
Of course, you should change this number to your Slave's IP address.

Some options are used to meet my needs:

![command](http://members.home.nl/mag.knevel/The%20Blue%20Connection/command.png)

The netjack module creates 4 playback and capture audio ports, 4 midi playback and 2 midi capture ports.

![master_claudia](http://members.home.nl/mag.knevel/The%20Blue%20Connection/master_claudia.png)

A lot is going on here:
* Claudia is used to show and make the connections in the system
* gjacktransport and gjackclock can be used for control over Jacktransport if blue is not doing that
* GMIDImonitor shows midi data messages from the midi keyboard and midi controller that I have attached

note: the midi data you want to use on the Slave must come from the Master that redirects these data to the Slave.

# ...and the Slave

In the terminal you should start the Jack daemon together with Netone:

```jackd -R -S -d netone```

The output of the terminal of the slave should read something like:

![netone2](http://members.home.nl/mag.knevel/The%20Blue%20Connection/netone2.png)

You can see some initial Xruns hiccups but that is nothing to worry about. Also you see in the slave's terminal some settings of the soundcard of the master: Master JACK period size is 64. If you notice Xruns you can increase this to 128, 256, 512 etc.. The higher the number, the higher the latency will be. Notice that in the image all the ins and outs are overridden by the Power Of The Almighty Master.

Because, on the Slave, the Jack daemon is started by the command line, we cannot use Claudia anymore to make the connections. But we have yet another patchbay program called Catia that allows making connections:

![slave_catia](http://members.home.nl/mag.knevel/The%20Blue%20Connection/slave_catia.png)

or use the patchbay from within Carla.
* capture 5 of the System is connected to the capture port of another DAW, this one's called Muse (like QTractor), but also to GMIDImonitor. The latter shows and confirms the midi data coming in from the Master. As you see, the midi keyboard messages are perfectly transferred over the network to the Slave and GMIDImonitor on the Master ánd the Slave show the same midi data
* the 2 outs of Muse are connected to the playback of the system and audio is transferred back to the Master via the network

….and we have sound….

The Wine program is installed on the slave, so we can make use of some of the VST plugins. Not all of them work under Wine, you just have to try them out which do work and which don't. LV2, DDSI and LADSPA are available as well of course.The image below shows our sequencer –  QTractor in this case – playing a VST instrument while it is synchronized by the Master computer. A condition for the sequencer is that it shows a midi in port. This port is used to be able to record the midi messages into the sequencer.

![QTractor_slave2](http://members.home.nl/mag.knevel/The%20Blue%20Connection/QTractor.png)

Big advantage of a sequencer and midi is that it is quite easy to draw Controller settings or use a physical Midi Controller and get visual feedback of the data. 

With F12 in QTractor you get access to the option whether to sync to JackTransport or not. It is this button that lets you connect or disconnect to the Master. This means you can do your edits freely without being synced and bothered by the Master and - when done - tune back in to synchronization of the Master.

Some words on the setup of the midi controller/keyboards. They must be routed via the Master computer - they must be connected to the IN-bus of the NetJack midi connector. This is because on the Slave, no audio or midi connections can be made anymore! These options are completely taken over by the Master. 

# XRun troubles!?

The NetJack system can produce some X-networkruns. This can happen when you open or close a new VST. Don't worry about this, as they do not produce an interrupted kind of sound as you perhaps know from "real" XRuns. As long as the JackTransport system does not collapse, just keep on going and you'll be fine!

On the Slave side -->
* Use Carla to mount the VST and assign with Carla the midi controllers for sound modification
* link the midi controller input to a capture port of Muse/QTractor
* you can record the CC's.
* Muse/QTractor spits out the midi data to Carla, that has a VST (or LV2, DDSI) synthesizer running
* this system works fine but i had to increase the latency of the soundcard of the Master from 64 samples to 512. This causes a latency of 10.7ms - not perfect, but still very usable! 
* save your VSTs settings with Carla.

# Epilogue...

This whole computer setup with Blue on one machine as a Master and Muse or QTractor on a secondary machine (Slave) will be the starting point for new compositions for the time to come. We wanted it so that both persons could work together in sync by the JackTransport system, but also the possibility to do work individually; this can be achieved by pressing the Jack button in Muse on the Slave/setting JackTransport to None in Options from QTractor - this way it is disconnected from Blue on the Master. When the individual work in Muse/QTractor is done, just click Muse's Jack button again and the computers will be linked again!


_date: version blue 2.6.1, November 7th, 2016

