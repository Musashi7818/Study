
---
# Introduction:
We can also modify [[Corner]] [[Style]] to make than looking better using some [[Css]] properties.
# How to:
In the [[Block Level Elements]], you can modify the [[corner]] by using [[corner-shape]] and some values:
```
corner-shape: scoop;
corner-shape: bevel;
corner-shape: notch;
corner-shape: square; (default value)
corner-shape: round;
corner-shape: squircle;
corner-shape: superellipse(#); (Create smooth, Matematically controlled corners between squere & circle)
```
## The [[scoop]]:
This one make the [[corner]] look like this:
![[Pasted image 20251226223125.png]]
## The [[bevel]]:
This one make the [[corner]] look like this:
![[Pasted image 20251226223226.png]]
## The [[notch]]:
This one make the [[Corner]] look like this:
![[Pasted image 20251226223329.png]]
## The [[square]]:
This one make the corner look like this:
![[Pasted image 20251226223415.png]]
## The [[round]]:
This one make the corner look like this:
![[Pasted image 20251226223513.png]]
## The [[squircle]]:
This one is the middle between the [[square]] and the [[round]]:
![[Pasted image 20251226223626.png]]
## The [[superellipse]]:
This one allow you to modify using numbers or specific values:
- -5 = [[notch]]
- -1 = [[scoop]]
- 0 = [[bevel]]
- 1 = [[round]]
- 2 = [[squircle]]
- 5 = [[square]]
- infinity = [[square]]
- -infinity = [[notch]]
# Limitations:
There are some limitations:
## Browser support limited:
That's not all browsers that support this feature:
![[Pasted image 20251226194254.png]]
# Useful things:
## Code:
```
div{
	background: linear-gradient(150deg,
		#fde047,
		#eab308);
	width: 50%;
	height: 250px;
	top: 50%;
	left: 50%;
	position: absolute;
	translate: -50% -50%;
	border: 2px solid #fff;
	border-radius: 50%;
	corner-shape: scoop;
}
```
## Visual:
![[Pasted image 20251226204742.png]]
