In order to display all the simple graphics that you see on the terminal, this library uses the `Term` class, which provides methods and constants that may help when formatting text, or changing some aspects of the terminal, such as setting the color of the cursor, enable/disable blink mode, change the position, etc...

## Constants

Strings which are basically the terminal escape sequences.
For more information, please check the documentation available. [Microsoft documentation.](https://docs.microsoft.com/windows/console/console-virtual-terminal-sequences)


## Methods

Functions to provide an easier way to generate sequences.

- `Term.getSize()`: Returns the size of the terminal as a tuple (X, Y). Returns `False` if couldn't get the size.
- `Term.getPos()`: Get the cursor position on the terminal as a tuple (X, Y). Returns `(-1, -1)` if not supported.
- `Term.setPos()`: Set the position of the cursor on the terminal. This coordinates are relative to `Term.CURSOR_HOME`, which is the top left corner `(0, 0)`. An offset can be supplied too.
- `Term.setPosRel()`: Move the cursor to a relative position. (Shortcut for `Term.moveHoriz` and `Term.moveVert`) Negative values are supported.
- `Term.color()`: Set the color of the cursor (The text that the cursor will draw) by specifying a tuple with RGB values, a HTML color name, or a hex string. It is possible to specify whether the color should appear on the background or foreground.
- `Term.moveHoriz()`: Move the cursor on the horizontal axis of the terminal. Supports negative numbers.
- `Term.moveVert()`: Move the cursor on the vertical axis of the terminal. Supports negative numbers. If the `cr` arg is `True`, a carriage return will be done too.
- `Term.clear()`: Shortcut for `Term.CLEAR_ALL`, `Term.CLEAR_SCROLL` and `Term.CURSOR_HOME`. (Functionally the same as the `clear` command.)
- `Term.margin()`: Sets the top and bottom margins of the terminal. Use `None` for default margins. The content inside this areas will never change, even after scrolling the buffer.
- `Term.scroll()`: Scroll the terminal buffer. Supports negative numbers.
- `Term.fill()`: Fill the terminal screen with the character specified.
- `Term.SeqMgr()`: Context manager for alternating different terminal sequences. By default, it changes to a new buffer, moves to the home position, and saves the cursor position.
- `Term.SetScrollLimit()`: Context manager for setting the vertical scroll limit of the terminal. When the cursor reaches this limit, it will scroll the screen buffer up.
- `Term.formatString()`: Add format to the string supplied by wrapping text with special characters and sequences:

	- Text formatting:
		- `*`: Bold.
		- `_`: Italic.
		- `~`: Strikethrough.
		- `-`: Underline.
		- `´`: Blink.
		- `|`: Invert.
		- `#`: Dim.
		- `@`: Invisible.

	- Text coloring:
		- Specify a color by using the `<[mode=]color>` syntax.
		- `mode` should be `fg` (foreground) or `bg` (background). Use this to decide where to apply the color.
		- `color` can be be specified by typing a HTML color name, comma separated RGB values, or a hex string (including `#`).
		- Use `<reset>` to reset the text formatting.

	> **Note:** Some of this sequences might not work properly on some terminal emulators.

	> **Note:** When disabling `Dim`, bold will also be disabled.
- `Term.flash()`: Flashes the terminal screen. The number of screen flashes and the delay between them can be specified.