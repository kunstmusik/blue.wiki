Life is full of choices / How do I compose in Blue

Several options are available in the Blue program for transforming the note events in the Objects of the Score. Note Processors can transform some parameters (Pfields) of an Object, Jmask and other score generators are at your fingertips.

The option to create and use Automation Lines (ALs) is a unique feature to Blue in that respect, it is not easy to copy this behavior using Csound alone, and it reminds me of the midi Controller lines of a sequencer like Cubase or Pro Tools. 

The Blue Synth Builder (BSB) gives the Csound instrument a VST-like look, and every knob or slider produces an Automation Line (AL); an AL can be drawn, breakpoints can be set and copied/pasted or moved and deleted, just like the DAW I am used to.
It must be said: the ALs can not be midified or controlled by OSC.
I have found in my earlier composional work that it nice to be able to control the  midi Controller lines in realtime and record these changes. It was an easy and intuitive way to “play around” with the timbre of the sound. A nice way to get to know the sound and make it your friend.
But always, after having gotten acquainted with the sound, after this phase of getting familiar with the sound, I just got back to editing by hand. 
Exploring the sounds by manipulations is “just” the first phase. 

Fractional instruments versus copied instruments.

Back to Blue. And what it does to Csound.

With Csound it is possible to run the same instrument but as fractional instruments. Instrument 1 can have a lot of brothers and sisters in fractional numbers, like 1.1, 1.2, 1.3…..
This allows for the note events and parameters of the score to lead their own life. This is often used to play the instrument with tied notes (http://csoundjournal.com/2005fall/tiedNotes.html). 

But applying and changing an AL of instrument 1, modifies this parameter for all the fractional instruments 1.1, 1.2… Fractional instruments are not independent. In fact, other than the tied notes option there is no other advantage in using fractional instruments. The only way to have 2 of the same instruments but totally independent from each other is to copy it and give it a new instrument number. Also at the level of saving CPU cycles, there is no advantage.

Set your priorities.

The ALs drawn on the TimeLine precede over any settings as done in the BSB GUI of the instrument.
The list of priority is:

1. Automation Lines
2. pfield??
3. setting made in the GUI of the BSB

It happens that I try something out but am puzzled why I do not hear any change in sound. Nearly always it has to do with the fact that I have activated or deactivated something in the BSB but this switch does NOT seem to do anything...no matter how many times I switch the switch. 
5 minutes later I see in the Score that for this particular switch I have, at some point, created the according AL. And that AL in the score is responsible for overriding the switch in the BSB…

If you want to be able to switch between ALs and the pfields from the score in Blue, here is a UDO (k_Pfield.udo) that should do the trick.

ipfield, kvalue  xin
if (p(ipfield) == -1) then
    kfield    =   kvalue
else
    kfield =  p(ipfield)
endif
   xout    kfield

What it does: 
- with the first input you decide what Pfield from the score you want to assign to AL or score event value. This is, of course, in i-rate
- the second input is variable (k-rate). Setting this in the score to -1 bypasses it. In that case it will follow the created AL
- any other value bypasses the AL and uses the Pfield value instead

Here you can find an example blue file. It shows how it switches between the AL or the score, on a per note event basis. Here I have chosen the value -1 as a pfield value in the score to be the switch value, but if you prefer another number, please change that to what you need.

Note: an Automation Line that replaces the Pfield (switch to -1) influences all values for that Pfield. The AL allows for variations inside the Object, while the Pfield are constant values.

When to use ALs and when pfields.

If you want to make use of the JmaskObject or the nGen score Generator, perhaps in combination with some Note Processors, it is wise to give these score generators some pfield material to work on. The ALs are a nice way to lay down a visual presentation of what will happen with some of the parameters of the instrument, it also limits the Score to 1 event. 
All score events will follow the value of the AL, thus “forcing” to Object to obtain just one event.

The Sound SoundObject is an Object where this idea of “one-shot” is well presented. Making a Sound SoundObject that ATS analyzes (the ATS Creator) with certain fixed parameters only has to be a “one-shot” action. Another Sound SoundObject, the ATS Player, can play back the ATS 
analyzed sound but can only be in one way, in one event. If you want to hear more events simultaneously, you have to create/convert a “normal” ATS Player instrument.
- AL works on all Objects of that instrument
 
Presets.

Where do you start once you have created an instrument? What is the zero measurement?
In Blue there is a way to save presets of the instrument. However, it is not possible to switch between these presets like the program change of of a midi instrument, nor is it likely that such a feature will be implemeted.

What I do, after the instrument is (more or less) ready to be used in the composition, is  to set values in the BSB of the instrument so that I like what I hear with just running one note. This instrument state can be saved as a preset and be giving a name and/or number. 
Then, with a few ALs it is possible to mold some parameters of the note, but not more than 4 or 5 ALs on the instrument. More ALs than and I loose control as there would be too many options. Also, with too many ALs the SoundLayer would become too colorful to distinguish the separate ALs thus loosing their information and overview. 

Samples in Partikkulary play nicely – how to play several notes at different heights to create a full texture? How to create a zero measurement?


