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

This is a list of all the effects as found in BlueShare, showing if they work out-of-the-box or that they are in need of some repairs.


***
### Time Effects
* Tempo-Sync Stereo Delay: okay
hoe werkt de BPM samen met Note Length? 
idel = ( 1/(ibpm/60) * inl ) dus ze wekrn op elkaar. Moet Note Length dan op 1 staan?!
Kan waarde van BPM en Note Length ook rechtstreeks ingegeven worden?

BlueShare: werkt