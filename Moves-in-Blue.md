_Author: Menno Knevel_

When using Blue I have come across some peculiar ways, in my opinion, on how to navigate the program, like how to drag and copy Objects, with or without Automation Lines. Of course, it comes down to being used to certain programs (as a DAW I have used Cubase a lot). In Blue it is just a bit different, so I thought I might as well write it down and get a transparent and complete overview of the manipulation of the Objects in Blue, to see how the handling of Objects and Automation Lines work exactly.

**How to Zoom**

With the DAWs I am used to, zooming in and out works relative to a Time Pointer. That makes sense, because that is the region you are working in. Not so in Blue; there is a Time Pointer in Blue, but it exists only when blue is rendering. So here, the zooming starts more or less relative to the time you see at the left side of the Score window.
 
There are 3 ways to zoom:

1. In the Score window below, on the right, you find + and - for zooming in and out
 
2. Faster method: together with the mouse, do ALT+scroll

3. Press ctrl-left/ctrl-minus or ctrl-right/ctrl-equals (or use cmd- when on OSX)

Combined with the Navigation Window that you get when pushing the magnifying glass next to + and - ( below + right in the Score window), you'll scroll quickly and efficiently through your composition. 

![http://members.home.nl/mag.knevel/Moves%20in%20Blue/navigation%20window.jpg](http://members.home.nl/mag.knevel/Moves%20in%20Blue/navigation%20window.jpg)

**How to CopyPaste in Single Mode**

Copying SoundObjects goes with the usual Copy and Paste, but the Automation Lines on that Layer are _not_ copied. This feature is not implemented yet. You can also select an Object, press ctrl-c, and then Ctrl+mouseclick to paste that Object elsewhere.

**How to Move**

Single Line mode:
* _LeftClick on AL_ - create AL point
* _RightClick on AL_- delete that AL point OR Show submenu: select parameter, edit points, import/export BPF
* _Ctr+LeftClick_   - Move AL point up and down on same X-axis position OR Move AL point to left of right on same Y-axis position
* _Shift+drag_      - a white rectangle selects one or more adjacent AL points. This rectangle and the AL points in it can be moved to left or right only on same Y axis position
* _Ctr+Shift+drag_  - Rectangle selection for one or more adjacent AL points. While Ctrl+Shift, selected AL points can be moved up and down only on same X axis position

**How to move or copypaste in Multi Mode**
 <table style="width:100%">
  <tr>
    <th>action</th>
    <th>result</th>
  </tr>
  <tr>
    <td>LeftClick+drag with mouse</td>
    <td>The marquee selects everything that is inside: AL points + Objects</td>
  </tr>
  <tr>
    <td>Move marquee</td>
    <td>to the left or right on the same Layer</td>
  </tr>
  <tr>
    <td>Copy marquee (Ctr+c)</td>
    <td>use mouse pointer and click to paste at that spot</td>
  </tr>
</table> 

When in "Score" mode, drag the SoundObject to where you want it. If you have some Automation Lines that you want to follow the SoundObject, be sure to give them beginning points at the very beginning and end of the SoundObject. They are - as one could say - "captured, embedded" now and will follow the dragging of the Object. Personally I prefer to move Objects with these Automation Lines inside, because of the fact that now Automation Lines and Object have become as one. For example, an advantage is when stretching an Object, the Automation Lines and Points will stretch with it, keeping their relative position.

![http://members.home.nl/mag.knevel/Moves%20in%20Blue/AP%20embedded.jpg](http://members.home.nl/mag.knevel/Moves%20in%20Blue/AP%20embedded.jpg)

Another option is to put the Automation Lines on a different Layer. Advantage here is a better overview of the composition, to see more transparently what is happening in one blink of the eye. The visibility of Automation Lines and the Object together on one Layer can become quite messy, especially when the Layer Height is 4 or less. If you use more Automation Lines it becomes more difficult to see what an Automation Line does and when. If you want to move an Object and its Automation Lines, choose "Multi Line" mode and a rectangular shape will show what Objects and Automation Lines and Points are captured. To move the selection, drag while holding the mouse. 

When you have not entered the beginning and ending points at the very start and end of the Object,  values around these places can vary. A disadvantage of working in "Multi Line" mode: you cannot stretch the Object and its Automation Lines, only move.
This disadvantage becomes an advantage if you want to move an Object but want a Automation Line to stay in place. Just create another Layer in that SoundObject Layer Group and activate that Automation Line there. Choose "Score" mode, this will prohibit that it will move along with the SoundObject.

_date: February 2015, Blue version: 2.5.14_