_Author: Menno Knevel_

_**There is also a tutorial video on the subject, called [Movements in Blue](https://www.youtube.com/watch?v=ODaL3N24_Dk&feature=youtu.be). Parts of this article are moved over to the manual**_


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

_This part has been moved to the manual_



![SM](http://www.geluidsmanvanhetnoorden.nl/BlueWiki/Moves%20in%20Blue/SingleMode.jpg)

_the marquee selects AL Points of the active AL_


**Pasting**

Here an image of a nicely pasted skyline, made by pasting several times at several spots!
![pasting](http://www.geluidsmanvanhetnoorden.nl/BlueWiki/Moves%20in%20Blue/pasting!!.png)

***


## **Moving Automation Lines (and Objects) in Multi Mode**

Activating the Multi Line mode can also be done with a shortcut: 3. The movements of AL points and Objects can only be done on the same Layer.

_This part has been moved to the manual_

![MM](http://www.geluidsmanvanhetnoorden.nl/BlueWiki/Moves%20in%20Blue/MultiLineMode.png)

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