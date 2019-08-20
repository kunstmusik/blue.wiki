_Author: Menno Knevel_

At first, I wasn’t very impressed with the idea of using Soundfonts. Why Soundfonts that were just a poor imitation for the real instruments – they sound clumsy, just not good enough. But I have changed my mind; now i see the Soundfont as raw material, timbres that can be extended with effects like Amplitude Modulation, Distortion etc.. The 2 Blue instruments Sfplayer and Sflooper for example allow the usage of microtuning scales; not only different kinds of musical scales can be set in Blue, but microtuning sparks ideas like clouds of sounds around a center frequency. And, when using the bigger Soundfonts, bigger than 10 Mb, there is enough variation in the sound to always provide this acoustic feeling. Just the feeling you get with sounds created by Physical Modelling. And there are so many free and big Soundfonts to be found on the internet...

For Blue, I have created 3 Soundfont players, each with their own purpose- each one has its own strength and limitations.

A brief explanaition of the SF system is in order. Simply said, there are 3 parts that are stacked upon each other. From first fase to the last fase:
1. collection of samples – the very basis
2. tune those samples, stack them in Layers for velocity, and together they make an Instrument
3. 1 or more Instruments together  make a Preset. The Preset is the Bank number + Program number

![SF](http://members.home.nl/mag.knevel/SoundFont/SFstructure.png)

Programs like Polyphone, Swami, SynthFont or Viena are freely available and show what samples are stacked in what key and show their velocity ranges. Blue has a SoundFont Viewer built-in, but sometimes you need more detailed information when working with Soundfonts in Blue.

![SFsmall](http://members.home.nl/mag.knevel/SoundFont/SoundFontViewer_small.png)
_The Soundfont Viewer in Blue shows the name, bank and preset number_ 

In Csound, there are opcodes like sfinstr that use level 2), but the 3 SF players I present all use level 3), so the last and most complete stage. Personnaly i do not see any advantage in a special Sfinstrument player.


***

**Fluidly**

Fluidly is based on the Fluid opcodes, that in turn are based on Fluidsynth (http://www.fluidsynth.org/) from Peter Hanappé. It’s a wrapper for Fluidsynth, and the Csound approach was to cut it up into a dozen opcodes.  Making the Fluid opcodes available for Csound is done by Michael Gogins and Steven Yi.

+ plays SFs as the creator of this particular SF intended; the loop points, reverb and chorus and all modulators as they are set by the creator of the SF
+ some of the modulators can be accessed by controllers. These controllers have the structure of the official Midi Controllers system (https://github.com/FluidSynth/fluidsynth/wiki/UserManual) as found in all hardware and software synthesizers. But the Fluidsynth list of available controllers is somewhat limited; for example, controllers for the cutoff filter and its resonance (CC74 and CC71) are not implemented.  In Fluidly, these options have been added ‘the Csound way’...
+ artistcal intention of the Fluid opcodes is a musical approach is the Western chromatic scale (12TET). So Fluidly expects midi note numbers and velocity values (0 - 127)
+ so using the PianoRoll with scale 12TET seems logical. Choose the MIDI option in Properties → Pch Generation.
+ other Score Objects like Jmask or Generic Score can of course be used instead; a generated note with midi key number 60.386451 will automatically be rounded to the whole note. Same goes for the velocity.
+ Fluidly has filter options on a per note basis. This allows for rapid filter movements inside each note
+ Vibrato, Pitch Bend and other paramaters can be set
+ the expression can be used but is global
+ an optional ADSR, can be used for setting Attack, Decay, Sustain and Release with Automation Lines

![SFtest1](http://members.home.nl/mag.knevel/SoundFont/FluidlyTEST.png)

***

**Sfplayer**

Sfplayer is also based on de presets van de SF systeem, but there is no access to the reverb, chorus or any other modulator that are embedded in the SF. 

+ microtuning, using the scales that can be set in the PianoRoll. The Pitch Generation in Properties must be set to Frequency.
+ the whole note is the basis of the sample that is played. Frequncies generated that are not part of the ‘normal’ 12 notes in an octave system (12TET) are derived from this whole note + pitching by multiplication. An example is the Scala scale for a 24 notes in an octave and anohter for 48 notes in an octave, but you can use or design your own Scala scales (http://www.huygens-fokker.org/scala/)
+ Sfplayer uses the looping points as programmed by the creator of the SF, but reverb or whatever effect must be added in the Mixer of Blue
+ pitch bend envelope, amplitude envelope and filter envelope are on a per note basis

![SFtest2](http://members.home.nl/mag.knevel/SoundFont/SFplayerTEST.png)

A (low quality) piano does not sound like a [piano](http://members.home.nl/mag.knevel/SoundFont/SFplayer.mp3) anymore….

***
**Sflooper**

Sflooper is a cross between the opcodes sfplay and flooper2. The loop system is like that of the flooper2 opcode. Loop start and loop end can be adjusted and changed freely, as can be the crossfade time. This Blue instrument is the abstract one based on SF. The loop points can be changed at k rate, and suddenly the piano does not sound like a [piano](http://members.home.nl/mag.knevel/SoundFont/SFplayer.mp3) anymore….

+ Sflooper uses nothing of the options as layed down in the SF preset.  Looping points must be set manually. Reverb, AM or whatever effect can be added in the Mixer of Blue 
+ the user can and must set the looping points and the crossfade time. A good crossfade is one where it is impossible to hear a click when the end of the loop jumps bak to the start of the loop. But, if you happen to think of the click as a nice artistic addition, go ahead…
+ pitch bend envelope, amplitude envelope and filter envelope are on a per note basis

![SFtest3](http://members.home.nl/mag.knevel/SoundFont/SF_XlooperTEST.png)

