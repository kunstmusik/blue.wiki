_Author: Menno Knevel_

Looking for more subtle control over the sounds i create, trying to get _viable_ sounds, i came across a few options in The Csound Book. Like: when louder then brighter, when softer then darker. Or the opposite. One other option is: when louder amplify certain frequencies more, when softer de-emphasize those frequencies.... Yet another option: when louder the sound should get fast attack, when softer a more smooth attack. Because electronically created sounds sometimes need some randomness to be interesting, to give them depth, and other times this sound is more effective _sec_ - when repeated as a hammer for example. (The kick drum in Blue Monday from New Order)

Using tied notes, or legato, is yet another tool to sculpt sound textures. In The Csound Book there is a chapter on the subject, **Designing Legato Instruments in Csound** by Richard Dobson. Steven Yi wrote an article elaborating on the subject: [Exploring Tied Notes in Csound](https://csoundjournal.com/2005fall/tiedNotes.html). Check out the example here as it is on his _Instrument 2_ i am building.

Instrument 2 is the Monosynth. When the duration (p3) is negative, the note is held and tied to the next note. It does that by taking the initialization data from that 1st note to the next note it is tied to. By creating **fractional Instruments**, for example Instrument 2.1, 2.2, 2.3 etcetera, more than one note can sound at the same time as, in a way, these fractional Instruments are independent note events. They do not get in each others hair. This makes the Monosynth a polyphic one.

In the Tied Note Monosynth example from Steven Yi, a few properties of the note are addressed: pitch, amplitude and duration

`idur	= abs(p3)`
`ipch	= cpspch(p4)`
`iamp	= ampdb(p5)`

Here, p3 can be negative (held note for ties) or positive (standalone note) while at the same time idur (duration) will always be positive; so it can be used for gliding from one value to another as idur is always a positive value. Here the pitch value that morphs into another pitch

`kpchline	linseg	ioldpch, .05, inewpch, idur - .05,  inewpch`

Also, in Yi's example the tieStatus UDO is used for decisions on the envelope generator ADSR only. Idea is that whether a note is tied or not, both the standalone note or tied-notes-group will get the same kind of ADSR; the tied note section will become one entity as does the standalone note. 

Building on the idea of getting the pitch and splitting this into the old pitch and the pitch-to-move-to, the same can be done for the amplitude of the notes and the filter cutoff frequencies. Of course, the filter must also get this signal (iskip) of **no re-initialization**. 
If this is not done, very short but audible clicks will be the result.
[click](http://www.geluidsmanvanhetnoorden.nl/BlueWiki/BlueTie/Filterclick.ogg)
![click](http://www.geluidsmanvanhetnoorden.nl/BlueWiki/BlueTie/Filterclick.png)

This same **pitch to newpitch and oldpitch splitting system** is chosen for decisions on tied filter frequency cutoff differences and amplitude for flexibilty reasons:

`kfrqline transeg   ioldfrq, i(<portamentofilter>)*idur, -(i(<filterenvelopetype>)), inewfrq, idur - i(<portamentofilter>)*idur,  i(<filterenvelopetype>), inewfrq`

and

`kamp     transeg   ioldamp, i(<portamentoamp>)*idur, -(i(<ampenvelopetype>)), inewamp, idur - i(<portamentoamp>)*idur, i(<ampenvelopetype>), inewamp`

A few sound examples that show different portamento times, portamento envelope types (concave <- linear -> convex) of the pitch, amplitude and filter cutoff frequency

(sound examples)

![FrozenTies](http://www.geluidsmanvanhetnoorden.nl/BlueWiki/BlueTie/FrozenTies.png)

- tell about Blue Modules and where to get them
- show Tie Module

- not all oscillators have reinitialization system implemented yet
- which ones do, which ones don't

- downloadable blue file showing filter and Tie Module
