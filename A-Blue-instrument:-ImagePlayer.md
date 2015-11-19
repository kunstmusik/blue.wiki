_Author: Menno Knevel_

Blue has some excellent ways to generate scores by the incorporation of scripts (python, Clojure, Lisp) and Jmask, nGen, NoteProcessors and AthenaCL. More information on this subject can be found [here](https://github.com/kunstmusik/blue/wiki/CAACs-in-Blue). Using some of these scripts permit to give it a seed value, so that the user can give some direction in his/her choice as to the score pattern generated; setting the seed to a certain number assures that every time the events are generated, the pattern will sound the same way. The seed gives the user the Power Of Choice – it is not dependent on the moods of the machine...

There is yet another way to generate scores, that seems random, but in fact is not: scan an image and convert it to sound. The sounding result will depend on the image and thus is a stable entity, but the user still has ways to influence the final outcome by changing some of the parameters of the sound. You could in fact see the image as a seed: you don't know yet how an image is going to sound, but it will sound that way every time unless you change something in the image or tweak the parameters of the sound generators. 
 
I have uploaded in BlueShare an instrument called ImagePlayer. It uses the image opcodes created by Cesare Marilungo. In the manual, have a look at http://csound.github.io/docs/manual/ImageopcodesTop.html. It took me some time to “tame” the image opcodes, so I thought I'd share my findings with the world. Of course, the way the instrument ImagePlayer is devised is – as is always the case with the Csound opcodes – just one way to use the image opcodes.

# What can it do? And...how?

Good questions. I'll tell you:
* it scans an image – PNG format only
* scans it from left to right (X- axis) and from top to bottom (Y- axis)
* it looks for the RGB pixels in the image. That means Red, Green, Blue.
* the intensity of the red, green or blue pixel is converted to a value between 0 and 1
* the color white, consisting of all the 3 basic colors, will produce 1 + 1 + 1 respectively
* the sound generator uses 'adsynt2', which, according to the manual, 'performs additive synthesis with an arbitrary number of partials -not necessarily harmonic- with interpolation.'
* low values for the base frequency of adsynt2 will prohibit the overtones to be higher than the Nyquist frequency –  and this causes distortion - unless you like that…


![imageplayer](http://members.home.nl/mag.knevel/ImagePlayer/imageplayer2.png)


The ImagePlayer has sliders that can narrow down the width of the image and plays only a part of it. Or, when the start and end time is reversed, it will screen the image from right to left instead of from left to right. The XY controllers have influence on the amount of overtones created. Further, the amount of each of the 3 colors of the RGB's amplitude can be regulated at k-time. But, unlike more familiar instruments that have VCO, VCF and VCA etc., this is an instrument to experiment with in order to understand what is happening.

# Paint!

Instead of using existing images you can design your future sound with a third party program. GIMP is well-known, but perhaps for this purpose too complicated. Something lighter and easier to use for drawing and painting is (on Linux!) XPaint, Pinta or Gnome Paint. My personal choice is Xpaint; it has a tool called 'paintbrush' that allows to spray clouds of colors that will later, when scanned by the ImagePlayer, become clusters of tiny sounds. The paintbrush of XPaint has features like Radius and Density and it is fun to experiment with these settings. Xpaint is an old program – some 20 years old – and it looks and feels antique, but the features of the program largely compensate for this :)

![Xpaint](http://members.home.nl/mag.knevel/ImagePlayer/XPaint.png)

The painted PNG above can sound like this:
[imagesound_mono.ogg](http://members.home.nl/mag.knevel/ImagePlayer/imagesound_mono.ogg) and in stereo that would be [imagesound_stereo.ogg](http://members.home.nl/mag.knevel/ImagePlayer/imagesound_stereo.ogg), depending on some settings and adsynt's base frequency.Perhaps not the prettiest sound you have ever heard, but it shows the sounds of different paint brushes.

If you want to start from scratch and need an empty canvas it is good to know that you must start on a BLACK canvas. When I say black, I mean really black, so that there are no traces left of any of the RGB colors. Any residue of color will produce a drone sound or unwanted noise. It is not enough to just use the color black and fill the canvas with it. 

Creating this profoundly black image can be done  in GIMP. 
* start GIMP
* File → New File
* choose image size. This will be the resolution of your “sound palette”
* Advanced Options → Color Space → Greyscale
* Fill With → Background Color → OK
* Right Click on the white Canvas → Tools → Paint Tools → Bucket Fill
* Choose the color black to fill the canvas
* Export As → Export Image As PNG
* set compression level to 0 (compression might lead to pixel distortion and that would that some unwanted sound will be heard in the ImagePlayer)

Or you can just download a prefabricated black image [here](http://members.home.nl/mag.knevel/ImagePlayer/1000black.png). This image has a resolution of 1000 x 1000 pixels and if you would like it to be smaller, you can cut it. The resolution you choose will have an impact on the resolution – or room – there is for the different frequencies. In an image of 1000 pixels there is room for 1000 different frequencies, while an image with the resolution of 32 there can only be, well, 32 different frequencies.

This is a good thing: it allows you to force some kind of grid, some quantization on the events to be created.

To end this chapter of the article, some words from Bob Ross: “Happy painting!”

**Future plans for ImagePlayer**

1. it seems feasible that, at some point, jpeg and tiff images can be imported and scanned. On most computers these libraries are already there but it takes an enthusiast developer to implement the code.
2. the image that is being scanned could be shown in the ImagePlayer instrument once all the JavaFX are implemented in Blue.
3. it might be better to calculate and fill the tables BEFORE the instrument is actually generating the sound. It would free up CPU cycles and would allow to be able to run other instruments in parallel in Blue.

_Blue version 2.6.0 test5, november 2015_