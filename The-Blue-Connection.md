This article describes how to connect 2 (or more) computers with blue/csound as a master controller.
This can be done if you use blue/csound together with Jack. Control over the time transport mechanism is done by JackTransport and some Jack utilities. All of the Jack utilities are part of the greater Jack package.
I'm working in Linux (Linux Mint + KXStudio), but Jack is available for the Mac and Windows as well.

The advantage of using Jack is obvious; it lets you connect whatever program with, well, whatever program. Watching a youtube instruction film about certain functions in Audacity while Audactiy and blue are open is no problem. The JackMixer can adjust the volume control of the different programs.

I run Jack2, but it should make no difference whether you run Jack1 or Jack2.
To complicate matters, there are 2 utilities that are designed to make a connection between a master computer and a slave (or slaves) via Jack utilities: NetOne and NetJack2.

NetJack2 is the newer network utility, designed to make better use of packaging and transporting the audio and midi signals over the network. The packets over the network are presented in a smarter way than with using NetOne and should provide for a better result regarding audio dropouts (Xruns).
Unfortunately, although the readme text of JackNet2 says that JackTransport is part of this utility, i do not see a way to get this working.
So i turned to the "older" Jack NetOne.

* on the master, start Jack normally, perhaps from within Cadence or via the Terminal.

```jack_netsource -H 192.168.1.129```

tells everyone that he is the boss and others should listen.
Of course, you should change the number to your IP address.

![InterpolationFill](http://http://members.home.nl/mag.knevel/The%20Blue%20Connection/claudia_master.png)

* on the slave you should start Jack together with Netone:

jackd -R -S -d netone


```python /to/path/blue/examples/soundObjects/athenaPipe.py $infile```

In the piece I transformed and manipulated the name of a species of a fish, a “[sprot](https://nl.wikipedia.org/wiki/Sprot)” in Dutch, is being transformed and manipulated. I liked that word being very "stacatto" - so I used it several times in this composition.

The way to implement AthenaCL in blue:
![InterpolationFill](http://members.home.nl/mag.knevel/claudia_master.png)

under construction....