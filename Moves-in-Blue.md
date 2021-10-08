_Author: Menno Knevel_

_**There is also a tutorial video on the subject, called [Movements in Blue](https://www.youtube.com/watch?v=ODaL3N24_Dk&feature=youtu.be). Parts of this article will be moved to the manual**_


With blue version 2.8.0, several important features concerning moving, copying, pasting and deleting the Automation Lines (ALs) have been implemented. **Also a Undo (Ctrl+Z) and a Redo (Shift+Ctrl+Z) system for Objects and/or ALs is now in place**- both important features for the composition side of things!

***



## **Moving the Objects in Score Mode**

Activating the Score mode can also be done with a shortcut: 1. The movements of Objects can be done on the same AND different Layers.

 <table style="width:100%">
  <tr>
    <th>what first...</th>
    <th>...and then...</th>
  </tr>
  <tr>
    <td>Copy&Paste: LeftClick on Object, then Ctrl+C</td>
    <td>Ctrl+leftClick on spot where you want to paste the Object</td>
  </tr>
  <tr>
    <td>Delete Object</td>
    <td>leftClick on an Object and press Delete key on keyboard</td>
  </tr>
  <tr>
    <td>Move Object</td>
    <td>leftClick on an Object and drag Object to the right spot</td>
  </tr>
  <tr>
    <td>Resize Object</td>
    <td>leftClick to select the Object and mouse point over left or right side of Object, then drag to re-scale</td>
  </tr>
</table> 

***

## **Moving the Automation Line Points in Single Mode**

Activating the Single Line mode can also be done with a shortcut: 2. The movements of AL Points can only be done on the same Layer.

_AL = Automation Line, AL Point = the point on the Automation Line_

 <table style="width:100%">
  <tr>
    <th>what first...</th>
    <th>...and then...</th>
  </tr>
  <tr>
    <td>LeftClick on AL</td>
    <td>On active AL, create AL point at mouse pointer</td>
  </tr>
  <tr>
    <td>RightClick on AL point</td>
    <td>Delete specific AL point</td>
  </tr>
  <tr>
    <td>RightClick in Layer</td>
    <td>Show submenu of active AL: Select Parameter, Edit Points, Import BPF, Export BPF</td>
  </tr>
  <tr>
    <td>Alt+LeftClick on AL</td>
    <td>Create new AL point but without disturbing the Y axis. AL does not move</td>
  </tr>
  <tr>
    <td>Ctrl+LeftClick on AL Point</td>
    <td>Move AL point up and down on same X-axis position OR Move AL point to left of right on same Y-axis position</td>
  </tr>
  <tr>
    <td>To create marquee (= selection window), SHIFT+drag with mouse</td>
    <td>Marquee selects one or more adjacent AL points. All AL points in it can be moved to left or right</td>
  </tr>
  <tr>
    <td>To change position of AL points inside marquee</td>
    <td>Marquee selects one or more adjacent AL points. Inside marquee, by pressing Ctrl the selected AL points can be moved to up/down (y values)</td>
  </tr>
  <tr>
    <td>To copy AL points inside marquee</td>
    <td>Ctrl+C to copy, then click with mouse pointer somewhere to deselect, then Ctrl+ (on the same Layer!) use mouse pointer where you want to paste the marquee AL points and click on that spot to paste</td>
  </tr>
  <tr>
    <td>To delete AL points inside marquee</td>
    <td>press Delete key on keyboard</td>
  </tr>
  <tr>
    <td>Resize AL</td>
    <td>leftClick and drag to select the AL Points. Hover mouse pointer over left or right side of Marquee, the cursor changes, then drag to re-scale</td>
  </tr>
</table> 



![SM](http://www.geluidsmanvanhetnoorden.nl/BlueWiki/Moves%20in%20Blue/SingleMode.jpg)

_the marquee selects AL Points of the active AL_


**Pasting**

Here an image of a nicely pasted skyline, made by pasting several times at several spots!
![pasting](http://www.geluidsmanvanhetnoorden.nl/BlueWiki/Moves%20in%20Blue/pasting!!.png)

***


## **Moving Automation Lines (and Objects) in Multi Mode**

Activating the Multi Line mode can also be done with a shortcut: 3. The movements of AL points and Objects can only be done on the same Layer.

_AL = Automation Line, AL Point = the point on the Automation Line_

 <table style="width:100%">
  <tr>
    <th>what first...</th>
    <th>and then...</th>
  </tr>
  <tr>
    <td>LeftClick+drag with mouse</td>
    <td>The marquee selects all the ALs and AL points inside Marquee</td>
  </tr>
  <tr>
    <td>LeftClick+drag with mouse</td>
    <td>The marquee selects everything that is inside: all ALs and AL Points</td>
  </tr>
  <tr>
    <td>LeftClick+SHIFT+drag with mouse</td>
    <td>The marquee selects everything that is inside: AL points + Objects</td>
  </tr>
  <tr>
    <td>Move Marquee</td>
    <td>LeftClick and move to the left or right</td>
  </tr>
  <tr>
    <td>Copy all inside Marquee (Ctr+c)</td>
    <td>To paste, deselect, then Ctrl+click to paste at mouse pointer</td>
  </tr>
  <tr>
    <td>Delete everything inside Marquee</td>
    <td>press Delete key on keyboard</td>
  </tr>
</table> 

![MM](http://members.home.nl/mag.knevel/Moves%20in%20Blue/MultiLineMode.png)

_everything in the marquee is selected: all ALs and their points as well as the SoundObject_

## **How to Zoom**

With the DAWs I am used to, zooming in and out works relative to a Time Pointer. That makes sense, because that is the region you are working on. But it works a bit differently in Blue and there is a reason for it. There is a Time Pointer in Blue, but that Time Pointer (the moving orange line) exists **only** when Csound and thus Blue is rendering. So, here, the zooming starts more or less relative to the time you see at the left side of the Score window. You can jump to the Start Render line by pressing G.
 
There are 3 ways to zoom:

1. In the Score window below, on the right, you find + and - for zooming in and out
 
2. Faster method: together with the mouse, do ALT+scroll

3. Press ctrl-left/ctrl-minus or ctrl-right/ctrl-equals (or use cmd- when on OSX)

Combined with the Navigation Window that you get when pushing the magnifying glass next to + and - ( below + right in the Score window), you'll scroll quickly and efficiently through your composition. 

![http://www.geluidsmanvanhetnoorden.nl/BlueWiki/Moves%20in%20Blue/navigation%20window.jpg](http://www.geluidsmanvanhetnoorden.nl/BlueWiki/Moves%20in%20Blue/navigation%20window.jpg)

***



_date: october 2021, Blue version: 2.8.0_