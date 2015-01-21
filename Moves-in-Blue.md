_Author: Menno Knevel_

When using blue i have come across some peculiar ways, in my opinion, on how to navigate in the program, like how to drag and copy Objects, with or without Automation Lines. Of course, it comes down to being used to certain programs (as a DAW i have used Cubase a lot). In blue it is just a bit different, so i thought i might as well write it down and get a transparent and complete overview of the manipulation of the Objects in blue, to see how the handling of Objects and Automation Lines work exactly.

**How to zoom**

With the DAWs i am used to, zooming in and out works relative to a Time Pointer. That makes sense, because that is the region you are working in. Not so in blue; there is a Time Pointer in blue, but it exists only when blue is rendering. So here, the zooming starts more or less relative to the time you see at the left side of the Score window.
 
There are 2 ways to zoom:

1. in the Score window below, on the right, you find + and - for zooming in and out
 
2. faster method: together with the mouse, do ALT+scroll

Combined with the Navigation Window that you get when pushing the magnifying glass next to + and - ( below + right in the Score window), you'll scroll fast and efficiently through your composition. 

![http://members.home.nl/mag.knevel/Moves%20in%20Blue/navigation%20window.jpg](http://members.home.nl/mag.knevel/Moves%20in%20Blue/navigation%20window.jpg)

**How to copy**

Copying SoundObjects goes with the usually Copy and Paste, but the Automation Lines on that Layer are _not_ copied. This feature is not implemented yet. You can also select an Object and Ctrl+mouseclick to paste that Object elsewhere.

**How to move**

When in "Score" mode, drag the SoundObject to where you want it. If you have some Automation Lines that you want to follow the SoundObject, be sure to give them beginning points at the very beginning of the SoundObject. They are embedded now and will follow the dragging of the Object. I prefer to move Objects with the Automation Lines inside them, because of the fact that now the Automation Lines are embedded. Stretching an Object will stretch the Automation Points with it.

![http://members.home.nl/mag.knevel/Moves%20in%20Blue/AP%20embedded.jpg](http://members.home.nl/mag.knevel/Moves%20in%20Blue/AP%20embedded.jpg)

Another option is to put the Automation Lines on a different Layer, in order to get a better overview of the composition. The visibility of Automation Lines and the Object together on one Layer can become quite messy, specially when the Layer Height is 4 or less. If you want to move an Object and its Automation Lines, choose "Multi Line" mode and drag while holding the mouse. When you did not have entered the beginning and ending points at the very start and end of the Object, you may loose the values you wanted at particular place. Also notice, that in "Multi Line" mode, you cannot stretch the Object and its Automation Lines.

On the other hand, when you want to move an Object but want a Automation Line to stay in place, create another Layer in that SoundObject Layer Group and activate that Automation Line there. In "Score" mode, this will prohibit that it will move along with the SoundObject.

_date: January 2015, blue version: 2.5.14_