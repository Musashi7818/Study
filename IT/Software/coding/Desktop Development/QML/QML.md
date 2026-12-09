---
tags:
  - MarkupLanguage
  - Code
---
 Short for **Meta-Object Language**.
- A declarative and Imperative markup language 
- Used to design and create visually rich and interactive applications.
- First development new in 2009
- Stable release in 2024
- Works together with some application or library (normally [[QtQuick]] or [[Quickshell]]).

# Syntax:
- Tree block elements build the structure of the code.
- Ex:
```qml
Winwow{
	Rectangle{
		Text{
			MouseArea{
				
			}
		}
	}
}
```

# QtQuick:
## Window:
A [[QtQuick]] type for creating windows easily.
Ex: 
```qml
import QtQuick

Window{
	color: "black"
	width: 1000
	height: 1000
	visible: true
}
```

## Rectangle:
A [[QtQuick]] type just to create visual objects.
Ex: 
```qml
import QtQuick

Rectangle{
	color: "black"
	width: 1000
	height: 1000
}
```

## Text: 
A [[QtQuick]] concept to layout items based on a imaginary position.
Ex:
```qml
import QtQuick

Window{
	color: black
	width: 1000; height: 1000;
	visible: true
	
	Text{
		text: "Hello World"
		color: "white"
		pixelSize: 15
		anchors{
		centerIn: parent
		}
	}
}
```

## MouseArea:
A invisible item that's typically used with a visible one to provide a mouse handling for that last item.

## State:

## Properties:
Useful to create variables:
```qml
property color bg: "white"

property var cat: 3
```

## Anchors:

A [[QtQuick]] concept to layout items based on a imaginary position.
Ex: 
```qml
import QtQuick

Rectangle{
	anchors.left: parent.left
}
```
- A item can't anchors itself, so it need a "place" to be "anchored" to.
- There are 7 positions:
	- left
	- right
	- top
	- bottom
	- verticalCenter
	- horizontalCenter
	- centerIn

### Anchors margin:
```qml
anchors.leftMargin: 5
```

### Anchors changes:
Specify anchors state
```qml
AnchorsChanges{
	target: rect2
	anchors.right: parent.right
	anshors.left: undefined
}
```

### Anchors Animation:
```qml
transition: Transition{
	AnchorAnimation{
		duration: 100
		easing.type: Easing.InOutQuad
		target: myRect
	}
}
```


## Component:
A [[QtQuick]] concept that creates a "blueprint" inside it, so we don't need to print the same piece of code much times.

Ex:
```qml
import QtQuick

Window{
	width: 1000; height: 1000;
	component{
		id: redSquare
		
		Rectangle {
			color: "red"
			width: 10
			height: 10
		}
	}
	
	Loader {sourceComponent: redSquare}
	Loader {sourceComponent: redsquare; x: 20}
}
```

## Required:
A feature that obligate something to exist to the code to run:

Useful to make sure that there's no bug caused by something's missing.

```qml
required property string title
```

## Alias:

## Signals and Events:
- Provide a notification system to respond user interactions:
```qml
MouseArea{
	onClicked: {
		helloText.text = "Hello World"
	}
}
```

# Quickshell:

## PanelWindow:
Decorationless window attached to screen edges by anchors.

```qml
import Quickshell

PanelWindow{
	color: "black"
	anchors{
		left: true
		top: true
		right: true
	}
	Text{
		anchors.centerIn: parent
		text: "Hello!"
	}
}
```

