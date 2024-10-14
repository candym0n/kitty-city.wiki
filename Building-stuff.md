# Different Methods of Building
There are in total three different methods of building (currently)
1. Drag and Drop
2. Click twice
3. Both
You can change which one you are using in the settings modal.
There are two different types of things that you can build; roads and buildings.
This page will give a in depth explanation as to how building works in Kitty City.

# Drag and Drop
Drag and drop involves a `mousedown` event on the button within the build menu corresponding to the building you want to build, followed by a `mouseup` event on your city where you want to build the building. The building on the dashboard will disappear 

Written in pseudo-code:
```
variable toBuild
on event mousedown {
  If the mouse is touching one of the buttons {
    set toBuild to the corresponding building to build
  }
}

on event mouseup {
  If we are building something {
    build the building stored in toBuild on your city at the cursor's position
  }
}
```

# Click and Click
Click and click involves a `mousedown` event on the button within the build menu corresponding to the building you want to build, followed by a `mouseup` event which will be ignored. The next `mouseup` event will build the building on your city. During a `mouseup` event, a variable will decide whether it is the first or second `mouseup` fired since the `mousedown` on a building button.

Written in psudeo-code:

```
variable toBuild
variable secondMouseUp
on event mousedown {
  If the mouse is touching one of the buttons {
    set toBuild to the corresponding building to build
  }
}

on event mouseup {
  If this is the second mouseup {
    Build the building stored in toBuild at your cursor
  } else {
    set secondMouseUp to the second mouse up
  }
}
```

# Both
Both involves a `mousedown` event on the button within the build menu corresponding to the building you want to build. The next `mouseup` will determine whether you are going to proceed with Drag and Drop or Click and Click. If the mouse is within the same button during this `mouseup`, then the `mouseup` will be ignored and execution will follow as a Click and Click. However, if the mouse is outside the button within this `mouseup`, a building will automatically be placed at the cursor, as if you did a Drag and Drop.

Written in psudeo-code:
```
variable methodType
variable toBuild
on event mousedown {
  If the mouse is touching one of the buttons {
    set toBuild to the corresponding building to build
  }
}

on event mouseup {
  If the mouse is still in the same button {
    Proceed like Click Click
  } else {
    Proceed like Drag Drop
  }
}
```

# Building roads
Building roads is quite similar. A `mousedown` on the road button will trigger building a road. To build from one building to another, you also have one of the three same methods:
1. Drag drop
2. Click twice
3. Both
Building a road from one building to another is analogous to building some type of building somewhere. If that does not make sense, think of it like this:

When you build a building, you have to select what you want to build, and then where you want to build it
When you build a road, you have to select the first building and then the second

If that STILL does not make sense, here it is in pseudo-code:

```
variable firstBuilding
on event mousedown {
  If we are building a road {
    Set firstBuilding to any selected building
  }
  Toggle road building status if the mouse is in the road button in the building area
}

on event mouseup {
  If we selected our first building {
    If the mouse is still in the first building {
      Wait until next mouseup and build a road from firstBuilding to a selected building then
    } else {
      Build a road from a selected building to firstBuilding
    }
  }
}
```
Note that whenever there are no selected buildings, or you have completed building a road, Kitty City will cancel building roads, unless the "Maintain Roads" settings is checked within the settings modal.
