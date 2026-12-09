All my brainstorming in [[Css Animations.canvas|Css Animations]].

---
# Introduction:
In [[Css]] it's possible to make animations by using [[@Keyframes]] in [[Html Elements]] (most used in [[Block Level Elements]]) by controlling the steps in an animation sequence by defining [[Css]] [[Style]]s for points along the animation sequence. 

# How to:
To create an animation, you need to set all [[@Keyframes]] settings first, so than you need to link than to your [[Html Elements]] in using [[Style]] or a [[Css]] page. To link than you need to follow this structure:
```
#Element{
	animation: duration name timing function delay interaction-count direction;
}
```

Ex:
```
#Element{
	animation: 3s spin ease-in-out 1s infinite alternate;
}
```
