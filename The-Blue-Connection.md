_Author: Menno Knevel_

This article describes how to connect 2 (or more) computers with blue/csound as a master controller.
This can be done if you use blue/csound together with Jack. Control over the time transport mechanism is done by JackTransport and some Jack utilities. All of the Jack utilities are already part of the greater Jack package, you won't have to recompile anything.
I'm working in Linux (Linux Mint + KXStudio), but nowadays Jack is available for the Mac and Windows as well.

**WHY?**

My personal motivation to find out how this works is because of a new musical collaboration, where the musical partner is used to working with sequencer programs, such as Muse, together with VST instruments. These programs and the midi protocol as such have their limitations, such as having to abide by the rules of the Twelve-Notes-in-an-Octave music notation and a resolution of only 128 steps (7 bits) for the controllers. Also, blue/Csound paves the way for algorithmic score generation and out-of-the-box thinking. Synchronization provides the bridge between these 2 worlds. 

The idea is to control Jacktransport from the main machine, where blue is guiding Jacktransport. CSound has an opcode for this purpose:

```jacktransport icommand [, ilocation]```

where "icommand" starts and stops the playback head and the optional "ilocation" puts the playback head (in seconds) where you want it to be. The latter can prove to be interesting, as you can easily move the playback head to the same position in your sequencer and repeat some sections over and over again - independent of the timeline. It allows you to "hop" to where you want to go.

![startstop](http://members.home.nl/mag.knevel/The%20Blue%20Connection/startstop.png)

_The green Object starts the jacktransport, the red Object stops it and moves the playback head to 50 seconds._

Another way to synchronize 2 machines over the network could be done using OSC. But i think in this case it would be more transparent to make some Generic Objects in blue containing the Jacktransport commands, but i have to admit i did not investigate the OSC option. If you have positive experience with this method, please keep me posted. 

So, back to Jack! The advantage of using the Jack system is obvious; it lets you connect whatever program with, well, whatever program. And with the lowest latency possible. Watching a youtube instruction film about certain functions in Audacity while Audactiy and blue are open is no problem. There is no fighting over the same audiodriver. The JackMixer can adjust the volume control of the different programs.

I run Jack2, but it should make no difference whether you run Jack1 or Jack2.
To complicate matters, there are 2 utilities that are designed to make a connection between a master computer and a slave (or slaves) via Jack utilities: NetOne and NetJack2.

NetJack2 is the newer network utility, designed to make better use of packaging and transporting the audio and midi signals over the network. The packets over the network are presented in a smarter way than with using NetOne and should provide for a better result regarding audio dropouts (Xruns).
Unfortunately, although the readme text of JackNet2 says that JackTransport is part of the jack daemon, i do not see a way to get this working. There is no tranport option where you can switch it on or off.

So i turned to the "older" Jack NetOne - with success!

**THE MASTER….**

Start Jack normally - perhaps from within Cadence (as i do) or via the terminal.
Then, from the terminal, enter this command:

```jack_netsource -H 192.168.1.129```

This command tells everyone that he is the boss and others should listen.
Of course, you should change the number to your IP address.

**AND THE SLAVE**

In the terminal you should start the Jack daemon together with Netone:

```jackd -R -S -d netone```

There are several option for Netone and it is easy to expand the number of audioout channels to for example 4 for quadrophonic playback over the network. Please look at: man jackd under the section NETONE BACKEND PARAMETERS

The output of the terminal of the slave should read something like:

![netone](http://members.home.nl/mag.knevel/The%20Blue%20Connection/netone.png)

You can see some initial Xruns hiccups but that is nothing to worry about. Also you see in the slave's terminal some settings of the soundcard of the master: Master JACK period size is 64

The Wine program is installed on the slave, so we can make use of some of the VST plugins. Not all of them work under Wine, you just have to try them out which do and which don't. LV2, DDSI and LADSPA are available as well.The image below shows our favourite sequencer –  Muse in this case – playing a LV2 instrument while it is synchronized by the Master computer.

![Muse_slave](http://members.home.nl/mag.knevel/The%20Blue%20Connection/Muse.png)

Big advantage of the sequencer and midi is that it is quite easy to draw Controller settings or use a physical Midi Controller and get visual feedback of the data.

On the master, I use Claudia (another package from the KXStudio repo) to make the necessary connections. Once you made some connections from the small window in Claudia, called “netjack”, the terminal reacts with: Connected :-)

![claudia_master2](http://members.home.nl/mag.knevel/The%20Blue%20Connection/claudia_master2.png)



_date: october 3d, 2015_



