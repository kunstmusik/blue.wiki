***under construction***
_author: Menno Knevel_

Because of some internal changes in Blue after version 0.124.3, some instruments and effects from BlueShare do not work any more.

A quote from the manual:
>In 0.124.3, a change was made that breaks backwards compatibility. Previously, if a BSBObject
>was set to have "Automation Allowed" but was not itself automated, it would compile as a
> constant in the generated CSD. As of 0.124.3, if a widget is made to allow automation, the Csound
> code that uses the widget value must accept a k-rate signal, whether the API is used or not.
>
> If you have a project that rendered fine before 0.124.3 but afterwards can not render due to
> problems with Csound complaining that "k-rate signals not allowed", then you will need to either
> set the widget to not allow automation or change the Csound code so that it will work with the
> generated k-rate signal.

This is a list of all the effects as found in BlueShare, showing if they work out-of-the-box or that they are in need of some repairs. Sometimes there are some further remarks in Italic from my side , or questions about the workings of the effect. (It would be great if someone could explain it to me :))


***
### Time Effects
* Tempo-Sync Stereo Delay: okay

_Not clear to me if BPM and Note Length are connected in the right way?_

* DDelay: okay

_This code could be changed to get an Automation Line in the Score Tab: `ibpm = i(<Tempo>), inll = i(<LDelay>),inlr = i(<RDelay>)` instead of `ibpm = <Tempo>, inll = <LDelay>, inlr = <RDelay>`_

_and `ifb = <Fdback>, delayw ado1 * ifb, delayw ado2 * ifb` can be replaced by `kfb = <Fdback>, delayw ado1 * kfb, delayw ado2 * kfb` to get it working at k-rate_

* SyncDelay: not okay

_don't know how to get it to work..._

* Sniplooper: not okay

_must be: `cggoto (kon == 1 && kwait== 0), delout` but don't know how to get it to work..._

***

### Reverb

* ReverbSC: okay

_there are 2 of the same instances uploaded to BlueShare_

* PConvExtended: okay

* Freeverbw: okay

* Advanced Reverb: okay

* Schroeder Reverb: okay

* PConvolve: okay

_does work, but distorts quickly. Solution: `awetl, awetr pconvolve    kwet*((ain1+ain2)*.5), "<impulseResponse>", ipartitionsize`_
_Also, only stereo impulses can be provided_

***
### Spectral

* crossfilt: not okay

_`error:  Unable to find opcode entry for 'pvsfilter' with matching argument types:`_
_`Found: f pvsfilter ffkk`_

_solution:_
_` setup1:`_
 _`fsig1 	pvsfilter	 ftps1, ftps3, <depth>, i(<vol>)`_
 _`fsig2 	pvsfilter	 ftps2, ftps4, <depth>, i(<vol>)`_
 _`goto end`_

_` setup2:`_
 _`fsig1 	pvsfilter	 ftps3, ftps1, <depth>, i(<vol>)`_
 _`fsig2 	pvsfilter	 ftps4, ftps2, <depth>, i(<vol>)`_

_only stereo files are supported_

_Also: `ireverse = i(<rev>)` and set AL to on_

_Unable to set Swap sources. Why??_

* spectralarp: not okay

_`error:  Unable to find opcode entry for 'oscili' with matching argument types:`_
_`Found: k oscili kkik`_

_Solution:_
_`kmod1 oscili <moddepth>, <modfreq>*kjit, <tablenum>, i(<phase1>)`_
_`kmod2 oscili <moddepth>, <modfreq>*kjit, <tablenum>, i(<phase2>)`_

* spectralfilter: okay

_Left and Right channel are reversed?_

* spectralfreeze: okay

* spectralsmooth: okay

* spectralscale_shift: okay

* voc: not okay

_crash when Swap Sources not checked_

### Spatial

* MonoToStereo: okay

* Ring-modulate: not okay

_`_error:  Unable to find opcode entry for 'oscili' with matching argument types:_`_
_`_Found: a oscili kkik_`_

_Solution: _
_`amod1 oscili <moddepth>, <modfreq>*kjit, <tablenum>, <phase1>`_
_`amod2 oscili <moddepth>, <modfreq>*kjit, <tablenum>, <phase2>`_

__must be:__
_`amod1 oscili <moddepth>, <modfreq>*kjit, <tablenum>, i(<phase1>)`_
_`amod2 oscili <moddepth>, <modfreq>*kjit, <tablenum>, i(<phase2>)`_