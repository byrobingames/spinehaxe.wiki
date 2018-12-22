The Set and Add Animation blocks switches the Spine’s animation to the one you specify.

For example:<br/>
If we want to “walk” we Set the animation “walk” with repetition in Track 0.<br/>
If we do it without repetition, the animation will stop walking when animation ends.<br/>
After we release the key we want to start the “idle” animation with repeat so the “idle” animation will not stop. Set “idle” animation in the same Track 0, so the “walk” animation will stop. (if you set it to another track both “walk” and “idle” animation is playing, this called mixing)<br/>
![addsetanimationexample](https://byrobingames.github.io/img/spinehaxe/wiki/addsetanimationexample.png)

If we want to start a new animation when the fist has stops (without repetition), we add an Animation with or without repetition and with a delay. (Delay: start new animation after a few seconds when first stops.<br/>
For example when Spineboy jumps.<br/>
We set the animation to “jump” without repetition when up is pressed, after “jump” animation ends it will go to the “idle” animation with repetition after 0.5 seconds, because we add the “idle “animation after the “jump” animation. (this way you can make an hole movie, without pressing any key’s)

You can use different tracknummer when you want to play more animation at the same time.<br/>
For example you want to shoot when Spineboy is walking, because “walk” animation is in Track 0 just set “shoot” animation in Track 1.

> Note: If you have an Spine animation that’s jump’s in the air, like Spineboy, make sure the actor jumps with it, that’s why we set the y-speed.

[Next -> Lesson 5: Flip Spine animation on x or y](https://github.com/byrobingames/spinehaxe/wiki/Lesson-5:-Flip-Spine-animation-on-x-or-y)