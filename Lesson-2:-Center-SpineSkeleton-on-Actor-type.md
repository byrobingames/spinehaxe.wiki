Now that we have Spineboy in the scene, let it center the Actor Type so we can use the Actors Blocks from palette.

1- Add a drawing event on the Actor and fill the actor, like this:<br/>
![drawactor](https://byrobingames.github.io/img/spinehaxe/wiki/drawactor.png)

> Note: Use this only for debug, you can delete this when you ready to publish.

2- Now Test scene and you will see that Spineboy is not in the center of the Actor Type.<br/>
![actorspinenotcenter](https://byrobingames.github.io/img/spinehaxe/wiki/actorspinenotcenter-150x150.png)

3- To center it, we have to know what the root Bone of the Spine is, in this case the root bone is at the bottom, between his feet. You can check this in Skeletonviewer or in Spine, see red x, the x is the root bone.<br/>
![spineboyviewer.png](https://byrobingames.github.io/img/spinehaxe/wiki/spineboyviewer.png)<br/>
![rootboneexample](https://byrobingames.github.io/img/spinehaxe/wiki/rootboneexample-150x150.png)

4- So in this example we have to set rootBone x for the Spineboy atribute like this.<br/>
![setrootbone](https://byrobingames.github.io/img/spinehaxe/wiki/setrootbone.png)

5- If you test the scene, you will see that SpineBoy is in center of the Actor Type.<br/>
![spinecenter](https://byrobingames.github.io/img/spinehaxe/wiki/spinecenter-125x150.png)

[Next -> Lesson 3: Set animation mix.](https://github.com/byrobingames/spinehaxe/wiki/Lesson-3:-Set-animation-mix)