1- Download and install spinehaxe engine-extension, [https://github.com/byrobingames/spinehaxe/releases](https://github.com/byrobingames/spinehaxe/releases)

2- Go to you game folder in stencylworks and create an extras folder. Inside the extras folder we copy the Spine files like this.<br/>
![extrasfolder](https://byrobingames.github.io/img/spinehaxe/wiki/extrasfolder-150x116.png)

Do this for every spineskeleton you have.
> Note: It is important that the folder and the files have the same name, in this case spinboy.

3- Create a new Actor Type and give it a name, in this lesson we use the Spineboy example.<br/>
![ClickNewActorType](https://byrobingames.github.io/img/spinehaxe/wiki/ClickNewActorType.png)

4- In the Appearance tab add 1 new animation. And leave it like that.<br/>
![addanimation](https://byrobingames.github.io/img/spinehaxe/wiki/addanimation.png)

5- Go to the Events tab, and create an when Creating Event.<br/>
![whencreated](https://byrobingames.github.io/img/spinehaxe/wiki/whencreated.png)

6- Now we are creating an Anything Attribute for the Spineboy<br/><br/>
![anythingattribute](https://byrobingames.github.io/img/spinehaxe/wiki/anythingattribute.png)

> Note: Create an Anything Attribute for each Spine you use.

7- Add Create spine block inside the when created event:<br/>
– Add the Anything Attribute that you created in the first field.<br/>
– Fill in the Asset Name like it is in the extras folder. Name must be exactly the same.<br/>
– Fill the scale you want to use, between 0 and 3. where 3 = max size. For this example we fill in 0.2 (20%).<br/>
![createnewspine](https://byrobingames.github.io/img/spinehaxe/wiki/createnewspine.png)

8- Add the actor to a scene.<br/>
![addtoscene](https://byrobingames.github.io/img/spinehaxe/wiki/addtoscene.png)

9- Test Scene and Spineboy will be there.<br/>
![spineboy](https://byrobingames.github.io/img/spinehaxe/wiki/spineboy-116x150.png)

[Next -> Lesson 2: Center Spine Skeleton on Actor Type](https://github.com/byrobingames/spinehaxe/wiki/Lesson-2:-Center-SpineSkeleton-on-Actor-type)