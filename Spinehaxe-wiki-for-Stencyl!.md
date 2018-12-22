Download example game here: [https://github.com/byrobingames/spinehaxe/releases](https://github.com/byrobingames/spinehaxe/releases)<br/>
Download extras folder here: [https://github.com/byrobingames/spinehaxe/releases](https://github.com/byrobingames/spinehaxe/releases)<br/>

### Documentation and Blocks:
***
**Create an new Spine Object**

![createnewspine](https://byrobingames.github.io/img/spinehaxe/spineblocks/createnewspine.png)

Create an new Anything Attribute for the Spine and enter the asset name of the spine, name should be the same as the files(Atlas,json,skel,png). Scale the spine between 0 and 3.<br/>
[Lesson 1](https://github.com/byrobingames/spinehaxe/wiki/Lesson-1:-Create-Spine-Skeleton-on-Actor-Type)

> Note: Put the files in the extras folder, if you want to put them in a separate folder, make sure you called the folder the same as the asset.

***
**Set rootBone**

![setrootbonexy](https://byrobingames.github.io/img/spinehaxe/spineblocks/setrootbonexy.png)

Set the Spines Root bone on X and Y, needs to center Spine on Actor.<br/>
See SpineViewer to get the RootBone X,Y for your Spine.<br/>
[Lesson 2](https://github.com/byrobingames/spinehaxe/wiki/Lesson-2:-Center-SpineSkeleton-on-Actor-type)
***
**Set Skin**

![setspineskin](https://byrobingames.github.io/img/spinehaxe/spineblocks/setspineskin.png)

Set Skin by name, by default the default skin is uses.
***
**Get Skin**

![getspineskin](https://byrobingames.github.io/img/spinehaxe/spineblocks/getspineskin.png)

Get Spine current Skin name<br/>
(Returns String)
***
**Set Animation Mix**

![setanimationmix](https://byrobingames.github.io/img/spinehaxe/spineblocks/setanimationmix.png)

Sets the Animation mix from animation name, to animation name, with duration, for the created Spine attribute.<br/>
Crossfade animation in next animation over time.<br/>
[Lesson 3](https://github.com/byrobingames/spinehaxe/wiki/Lesson-3:-Set-animation-mix)
***
**Set Animation**

![setanimation](https://byrobingames.github.io/img/spinehaxe/spineblocks/setanimation.png)

Set/switch to the animation in tracknr with name, with or without repeat(loop), for the created Spine attribute.<br/>
[Lesson 4](https://github.com/byrobingames/spinehaxe/wiki/Lesson-4:-Set-Add-Animation)
***
**Add Animation**

![addanimation](https://byrobingames.github.io/img/spinehaxe/spineblocks/addanimation.png)

Add Animation in tracknr with name, with or without repeat(loop), with an delay of time, for the created Spine attribute.<br/>
Add after Set Animation without of with repeat.<br/>
[Lesson 4](https://github.com/byrobingames/spinehaxe/wiki/Lesson-4:-Set-Add-Animation)
***
**Clear TrackNummer**

![cleartracknummer](https://byrobingames.github.io/img/spinehaxe/spineblocks/cleartracknummer.png)

Clears Track nummer.
***
**Clear All Tracks**

![clearalltracks](https://byrobingames.github.io/img/spinehaxe/spineblocks/clearalltracks.png)

Clear all Tracks
***
**Set Attachment on Slot**

![setattachmentonslot](https://byrobingames.github.io/img/spinehaxe/spineblocks/setattachmentonslot.png)

Set Attachment on slot. (Create in Spine Editor)
***
**Get Animation Speed**

![getanimationspeed](https://byrobingames.github.io/img/spinehaxe/spineblocks/getanimationspeed.png)

Get Animation Speed of the created Spine attribute
***
**Set Animation Speed**

![setanimationspeed](https://byrobingames.github.io/img/spinehaxe/spineblocks/setanimationspeed.png)

Set Animation Speed, for the created Spine attribute.
***
**Set Flip on X and Y**

![setflipxy](https://byrobingames.github.io/img/spinehaxe/spineblocks/setflipxy.png)

Flip the animation 180 degrees on X or Y if true, if false default look, for the created Spine attribute.<br/>
[Lesson 5](https://github.com/byrobingames/spinehaxe/wiki/Lesson-5:-Flip-Spine-animation-on-x-or-y)
***
**Boolean isFlip**

![isflipboolean](https://byrobingames.github.io/img/spinehaxe/spineblocks/isflipboolean.png)

Return True if created Spine attribute is flip on X or Y, if false Spine is not fliped.<br/>
[Lesson 5](https://github.com/byrobingames/spinehaxe/wiki/Lesson-5:-Flip-Spine-animation-on-x-or-y)
***
**When Animation Listener**

![whenanimationstartsendsisplaying](https://byrobingames.github.io/img/spinehaxe/spineblocks/whenanimationstartsendsisplaying.png)

Add animation Listeners, use it once in a when Created Event.<br/>
Get animations state: when animation start, ends or is playing.<br/>
See example game
***
**When Animation Event Listener**

![whenananimationeventstarts](https://byrobingames.github.io/img/spinehaxe/spineblocks/whenananimationeventstarts.png)

Add event Listeners when an animation event starts, use it once in a when Created Event.
Get animation event that has made in Spine editor.<br/>
See example game
***
**Remove Listeners**

![removelistener](https://byrobingames.github.io/img/spinehaxe/spineblocks/removelistener.png)

Remove all listeners from created Spine, use this when actor kills or when reload a scene.<br/>
See example game.