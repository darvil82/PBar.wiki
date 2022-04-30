The main part of this library, the PBar object, which will let us manage and customize the progress bars however we want. In order to create a new progress bar, create a new instance of the object.

```py
import pbar
mybar = pbar.PBar()
```

## Arguments

Note that the object constructor provides many arguments (all optional) for configuring the bar when constructing it:

### **prange**

This tuple will specify the range of two values to display in the progress bar.

### **text**

String to show in the progress bar.

### **size**

Tuple that specifies the width and height of the bar. Negative values will set the size to the space between the bar and the terminal edge (`-1` will stick to the edge).

> **Example:** `(20, -1)` will set the width to 20 characters and the height to the terminal height.

### **position**

Tuple containing the position (X and Y axles of the center) of the progress bar on the terminal.

- The position can be an integer (which will specify an absolute position) or a string, which may specify special positions:

  - Usage: `type[number]`. The number will specify the relative position from the point specified by the type.
  - Types:
    - `c`: Center of the terminal.
    - `r`: Position of the cursor.

- Using integer negative values will position the bar at the other side of the terminal.
- `pbar.bar_helper()` can be useful for deciding the position.

> **Example:** `("r", 0)` will set the bar at the top, but positioned like the cursor on the X axis.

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
    - `<percentage>`: Percentage of the bar.
    - `<prange1>`: First value of the prange.
    - `<prange2>`: Second value of the prange.
    - `<etime>`: Elapsed time since the bar created.
    - `<etimef>`: Same, formatted as `%M:%S`.
    - `<rtime>`: Remaining time until the bar reaches 100%.
    - `<rtimef>`: Same, formatted as `%M:%S`.
    - `<text>`: Text selected in the `text` property/arg.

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

### **contentg**

Content generator used for drawing the progress indicator. You may access these throught the `pbar.ContentGens` class. These are the generators available by default:

- `auto`: Select between Left or Bottom depending on the size of the bar.
- `left`
- `right`
- `center_x`: Generate the content of a bar from the center on the X axis.
- `bottom`
- `top`
- `center_y`: Generate the content of a bar from the center on the Y axis.
- `top_left`
- `top_right`
- `bottom_left`
- `bottom_right`
- `center`: Generate the content of a bar from the center.

Note that it is possible to specify your own generators. If you want to, check out
the [Content generators](https://github.com/DarviL82/PBar/wiki/Content-generators) page.

```py
mybar = pbar.PBar(contentg=pbar.ContentGens.center)
```

### **inverted**

If `True`, the bar will be drawn from the end to the beginning.

### **centered**

If `True`, the bar will be centered around the position specified by `position`.

## Methods

In order to control the way the bar behaves on the screen, use the next methods:

- `PBar.draw()`: Prints the progress bar on screen.
- `PBar.step()`: Add a specified step number to the first value in prange of the bar, then draw the bar.
- `PBar.clear()`: Clears the progress bar from the screen.

### Other methods

- `PBar.done()`: Set the progress bar to 100% and draw it.
- `PBar.computed_values()`: Returns the computed position and size.

### Elapsed Time

The PBar object also counts the time that passed since the object constructed. This elapsed time can be displayed on the bar itself (by using FormatSets that use it), and can be obtained with the `PBar.etime` property, which returns a float.

This elapsed time counter can be resetted by calling the `PBar.reset_etime()` method.

It is also possible to get the aproximated remaining time until the bar reaches 100%, with the `PBar.rtime` property, which returns a float too.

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
  - `PBar.contentg`
  - `PBar.inverted`
  - `PBar.centered`
- Read only
  - `PBar.etime`
  - `PBar.rtime`

### enabled

Boolean which enables/disables bar output to the terminal.

### etime

The elapsed time since the bar created. This can be reset by using the `PBar.reset_etime()` method.

## Additional Information

### Stdout replacement

If text is being sent to the terminal while drawing, the progress bar will still show correctly, even if the screen is scrolling. This is done thanks to the stdout controller that pbar replaces from the default one. This behavior can be disabled by setting the `enabled` property of `pbar.utils.Stdout` to `False`.

> Note that the original stdout object is still stored in `sys.stdout.original`.

### Set scrolling limit

Sometimes you may want to display the progress bar relative to the cursor, while preventing the text getting to the edge of the screen. [Like in this example](https://user-images.githubusercontent.com/48654552/148692560-87e005f7-076a-48cc-9ae9-4c168ee040bc.mp4).

You can see how pbar leaves a small space at the bottom, allowing the bar to stay there.

In order to do this, you can use the `pbar.Term.set_scroll_limit()` function to specify the number of lines to keep from the bottom of the screen.
The `pbar.Term.terminal_manager` context manager can also set this limit.

### Redrawing on buffer scrolling

By default, all the progress bars are redrawn when the terminal buffer is scrolled. As mentioned above, this is done to make the progress bar show correctly without leaving any traces. However, if you want to disable this behavior on specific bars, you can set the `PBar._redraw_on_scroll` property to `False`. This may be useful when using terminal margins (which can be modified easily with `Term.margin()`).
