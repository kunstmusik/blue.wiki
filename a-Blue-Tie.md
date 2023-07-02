- looking for ways to get more subtle control over samples and oscillators
- Building upon this article https://csoundjournal.com/2005fall/tiedNotes.html Exploring Tied Notes in Csound

Looking for more subtle control over the sounds i create, trying to get _viable_ sounds, i came across a few options in The Csound Book. Like: when louder then brighter, when softer then darker. Or the opposite. One other option is: when louder amplify certain frequencies more, when softer de-emphasize those frequencies.... Yet another option: when louder the sound should get fast attack, when softer a more smooth attack. Because electronically created sounds sometimes need some randomness to be interesting, to give them depth, and other times this sound is more effective _sec_ - when repeated as a hammer for example. (The kick drum in Blue Monday from New Order)

Using tied notes, or legato, is yet another tool to sculpt sounds. In The Csound Book there is a chapter on the subject (**Designing Legato Instruments in Csound** by Richard Dobson). Steven Yi wrote an article that is building further on the subject: [Exploring Tied Notes in Csound](https://csoundjournal.com/2005fall/tiedNotes.html). And it is on the latter i am building once more.


- amplitude and pitch are taken care of in the example from Steven Yi
- now adding filter with initialization skipping
- show very subtle but audible clicks due to filter init skipping yes/no (images and sound)
- in Yi's example: the tieStatus UDO is used for decisions on ADSR only --> imitation of ADSR of non-tied notes
- in Yi's example: **pitch to newpitch and oldpitch splitting system** is used for decisions on tied pitch differences

- my example: same **pitch to newpitch and oldpitch splitting system** is chosen for decisions on tied filter frequency cutoff differences because of transeg
(sound examples)
- my example: same **pitch to newpitch and oldpitch splitting system** is chosen for decisions on amplitude as well, replacing Yi's idea- so adding more envelope control of amplitude

- tell about Blue Modules and where to get them
- show Tie Module

- not all oscillators have reinitialization system implemented yet
- which ones do, which ones don't

- downloadable blue file showing filter and Tie Module