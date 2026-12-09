---
tags:
  - MarkupLanguage
  - Code
---
All my brainstorming in [[Css.canvas|Css]] 

--- 
# Introduction:
Short for Cascading [[Style]] Sheet, this markup language set everything related to style on web pages ([[Study/IT/Software/Kernel/Linux/File System/FHS/usr/share/color]], [[Css Animations]], [[Area size atributes]], [[Formatting]], [[Geometry]], etc...).

# Page Structure:
There's no "correct way" to structure a Css document, but you really need an organization method, there's some tricks to help you:
1. Page explanation:
	- You should add a comment on the head of the document, telling the propose of this document.
2. Comment to organize boxes and elements:
	- You should use comments to group boxes and elements that have the same propose.
	- You also should add a short description for this group.
	- 
3. [[root]] element first:
	- If you put [[Css]] [[Variables]] as the second (the first is the page explanation) thing of the document, it should be easier to find them.
4. Follow Html structure:
	- If you follow Html structure, it would be easier to find elements.

# Syntax:
A [[Css]] rule consists of a selector and a declaration block:

<p>Selector: Declaration(Property:value;) Declaration(Property:value)</p>
# [[Css Selectors]]:
CSS selectors are used to "find" (or select) the [[Html]] elements you want to [[Style]].

## Identification Selector:
Know as [[id]], this selector is used to identify a single element in the document, so don't try to use a single [[id]] to different elements.
As in [[Html]], 

## [[Class]] selector:
This one is used to identify a group of elements, so differently to [[id]] you should use this to different elements.
## [[Name]] selector:
This one is used to facilitate when you want to sort, acting as tags.
## [[Box models]] selectors:
You can use [[Box Model]]s as selectors to make [[Style]] changes as you need in[[Css]]
- "#" = for everything (include the boddy).
- body = changes in [[Body]].
- [[div]] = changes in all [[div]]s in the document or parent boxes (as specified).
...
## [[Text elements]] Selector:
You can also use html elements as [[Css]] selectors.

## vendor-prefixed:
![[vendor-prefixed]]



##  Css Filter:
![[Css Filter]]

[[Css Animations]]
[[Box Model]]
[[Study/IT/Software/Kernel/Linux/File System/FHS/usr/share/color]]
[[Geometry]]
[[Css Positions]] 
[[Border]]
[[Corner]]

