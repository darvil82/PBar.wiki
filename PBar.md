The main part of this library, the PBar object, which will let us manage and customize the progress bars however we want. In order to create a new progress bar, create a new instance of the object.

```py
import pbar
mybar = pbar.PBar()
```


## Arguments
Note that the object constructor provides many arguments (all optional) for configuring the bar when constructing it:

### **prange**

This tuple will specify the range of two values to display in the progress bar.

- `PBar.prangeFromFile()` will get the range from the number of lines of a file.


### **text**

String to show in the progress bar.


### **size**

Tuple that specifies the width and height of the bar. Negative values will set the size to the space between the bar and the terminal edge (`-1` will stick to the edge).


### **position**

Tuple containing the position (X and Y axles of the center) of the progress bar on the terminal.

- If an axis value is `center`, the bar will be positioned at the center of the terminal on that axis.
- Negative values will position the bar at the other side of the terminal.
- `pbar.barHelper()` can be useful for deciding the position.


### **colorset**

Set of colors to use when drawing the progress bar.

- To use one of the included sets, use any of the constant values in `pbar.ColorSet`.

- Since this value is just a dictionary, it is possible to use custom sets, which should specify the custom colors.
- Custom color set dictionary:

	```py
	ColorSetEntry = {
		"empty":	None,
		"full":		None,
		"vert":	{
			"left":		None,
			"right":	None
		},
		"horiz": {
			"top":		None,
			"bottom":	None
		},
		"corner": {
			"tleft":	None,
			"tright":	None,
			"bleft":	None,
			"bright":	None
		},
		"text":	{
			"inside":	None,
			"right":	None,
			"left":		None,
			"title":	None,
			"subtitle":	None
		}
	}
	```

	> It is not needed to specify all the keys and values.

	> The colors can be specified as RGB tuples (`(255, 255, 255)`), a string with a HEX value (`#1af` | `#a0b1c2`), or an HTML color name (`red`, `yellow`, `turquoise`, etc...).


### **charset**

Set of characters to use when drawing the progress bar.

- To use one of the included sets, use any of the constant values in `pbar.CharSet`. Keep in mind that some fonts might not have
the characters used in some charsets.

- Since this value is just a dictionary, it is possible to use custom sets, which should specify the custom characters.
- Custom character set dictionary:

	```py
	CharSetEntry = {
		"empty":	" ",
		"full":		" ",
		"vert": {
			"right":	" ",
			"left":		" "
		},
		"horiz": {
			"top":		" ",
			"bottom":	" "
		},
		"corner": {
			"tleft":	" ",
			"tright":	" ",
			"bleft":	" ",
			"bright":	" "
		}
	}
	```

	> It is not needed to specify all the keys and values.


### **formatset**

Formatting used when displaying the strings in different places around the bar.

- To use one of the included sets, use any of the constant values in `pbar.FormatSet`.

- Since this value is just a dictionary, it is possible to use custom sets, which should specify the custom formatting.
- Custom formatset dictionary:

	```py
	FormatSetEntry = {
		"inside":	"",
		"right":	"",
		"left":		"",
		"title":	"",
		"subtitle":	""
	}
	```

	> It is not needed to specify all the keys and values.

	- Available formatting keys:
		- `<percentage>`:	Percentage of the bar.
		- `<range1>`:		First value of the prange.
		- `<range2>`:		Second value of the prange.
		- `<text>`:			Text selected in the `text` property/arg.
		- `<etime>`:		Elapsed time since the bar created.

Do note that this arguments are also available as object properties:
```py
mybar = pbar.PBar(prange=(0, 10), formatset=pbar.FormatSet.TITLE_SUBTITLE)
mybar.colorset = pbar.ColorSet.DARVIL
mybar.text = "Doing stuff!"
```


### **conditions**

One or more conditions to check before each time the bar draws.
If one succeeds, the specified customization sets will be applied to the bar.

To create a condition, use `pbar.Cond`.


### **gfrom**

Place from where the full part of the bar will grow:

- `pbar.Gfrom.AUTO`:		Will automatically select between `pbar.Gfrom.LEFT` and `pbar.Gfrom.BOTTOM` depending on the size of the bar.
- `pbar.Gfrom.LEFT`:		Grow from the left side.
- `pbar.Gfrom.RIGHT`:		Grow from the right side.
- `pbar.Gfrom.TOP`:			Grow from the top.
- `pbar.Gfrom.BOTTOM`:		Grow from the bottom.
- `pbar.Gfrom.CENTER_X`:	Grow from the center horizontally.
- `pbar.Gfrom.CENTER_Y`:	Grow from the center vertically.


### **inverted**

If `True`, the bar will be drawn from the end to the beginning.



## Methods

In order to control the way the bar behaves on the screen, use the next methods:

- `PBar.draw()`:	Prints the progress bar on screen.
- `PBar.step()`:	Add a specified step number to the first value in prange of the bar, then draw the bar.
- `PBar.clear()`:	Clears the progress bar from the screen.
- `PBar.done()`:	Set the progress bar to 100% and draw it.
- `PBar.computedValues()`:	Returns the computed position and size.


### Elapsed Time
The PBar object also counts the time that passed since the object constructed. This elapsed time can be displayed on the bar itself (by using FormatSets that use it), and can be obtained with the `PBar.etime` property, which returns a float.

This elapsed time counter can be resetted by calling the `PBar.resetETime()` method.

### Classmethods
There's a **classmethod** available:
- `PBar.fromConfig()`:	Return a PBar object created with the configuration of the PBar/dict object given.



## Properties

It is also possible to configure the bar from it's properties:

- Writable
	- `PBar.prange`
	- `PBar.percentage`
	- `PBar.text`
	- `PBar.colorset`
	- `PBar.charset`
	- `PBar.formatset`
	- `PBar.size`
	- `PBar.position`
	- `PBar.conditions`
	- `PBar.enabled`
	- `PBar.gfrom`
	- `PBar.inverted`
	- `PBar.config`
- Read only
	- `PBar.etime`


### enabled

Boolean which enables/disables bar output to the terminal.


### config

A dictionary which contains all important properties of the bar, which can be shared to another PBar object by using `PBar.fromConfig()`, or by just using `PBar.config`. This is how the config of a default bar looks like (in version 1.15):
```py
{
    "prange": (0, 1),
    "text": "",
    "size": (20, 1),
    "position": ("center", "center"),
    "colorset": ColorSet(
        {
            "empty": "#FF4D4D",
            "full": "#15F28D",
            "vert": {"left": "white", "right": "white"},
            "horiz": {"top": "white", "bottom": "white"},
            "corner": {
                "tleft": "white",
                "tright": "white",
                "bleft": "white",
                "bright": "white",
            },
            "text": {
                "inside": "white",
                "right": "white",
                "left": "white",
                "title": "white",
                "subtitle": "white",
            },
        }
    ),
    "charset": CharSet(
        {
            "empty": "░",
            "full": "█",
            "vert": {"right": "│", "left": "│"},
            "horiz": {"top": "─", "bottom": "─"},
            "corner": {"tleft": "┌", "tright": "┐", "bleft": "└", "bright": "┘"},
        }
    ),
    "formatset": FormatSet(
        {
            "inside": "<percentage>%",
            "right": "",
            "left": "",
            "title": "<text>",
            "subtitle": "",
        }
    ),
    "conditions": (),
	"gfrom": <Gfrom.AUTO: 1>,
    "inverted": False,
    "enabled": True,
}
```


### etime

The elapsed time since the bar created. This can be reset by using the `PBar.resetETime()` method.