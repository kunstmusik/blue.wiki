- looking for ways to get more subtle control over samples and oscillators
- Building upon this article https://csoundjournal.com/2005fall/tiedNotes.html Exploring Tied Notes in Csound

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