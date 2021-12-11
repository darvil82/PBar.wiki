On the inside (well, and on the surface), this library is very simple. It esentially generates strings that contains some *'magic'* characters that are then printed to stdout (your beautiful terminal). So yeah, this is just a thing that generates text, and shows it, nice! Improved *Hello World*? Perhaps!

Lets start of by explaining how the bar is generated, from the top to bottom.

For instance, lets take this simple example in mind:
```py
import pbar

b = pbar.PBar(
	prange=(23, 70),
	formatset=pbar.FormatSet.TITLE_SUBTITLE
)

b.draw()
```
With the result:
![image](https://user-images.githubusercontent.com/48654552/145660683-6162d4ee-7609-4a12-b3bc-2bb274eb37f3.png)

This is the default bar with its formatset changed (so it displays text at the top and bottom), and a different prange.

In order to generate this element on the terminal, special terminal sequences were used, which tell the terminal to execute specific instructions like move the cursor position (used for positioning the bar), change the color (used for the colors that you see), and many more options. In order to look at this string printed to string in its raw form, we can call the `b._genBar()` method, which is the one that returns the main bar string that you see rendered by the terminal. This is it:

<!-- I use the c++ lang just for better highlighting of the numbers -->
```c++
\x1b[6;40f\x1b[38;2;255;255;255m┌\x1b[38;2;255;255;255m────────────────────\x1b[38;2;255;255;255m┐\x1b[7;40f\x1b[38;2;255;255;255m│                    \x1b[38;2;255;255;255m│\x1b[8;40f\x1b[38;2;255;255;255m└\x1b[38;2;255;255;255m────────────────────\x1b[38;2;255;255;255m┘\x1b[7;42f\x1b[38;2;21;242;141m█████\x1b[38;2;255;77;77m░░░░░░░░░░░░░\x1b[6;41f\x1b[38;2;255;255;255m(23/70)\x1b[8;50f\x1b[38;2;255;255;255m32%, (0.0s)\x1b[7;51f\x1b[38;2;255;255;255m
```

Yeah... It might not be clear what is what at a first glance, let me also show it with each sequence on a line (@'s are spaces to make them visible):


```c++
[6;40f		// move cursor to position X40 Y6, which is the top left corner of the bar
[38;2;255;255;255m┌		// Change text color to fff and show top left corner
[38;2;255;255;255m────────────────────		// Show top of bar
[38;2;255;255;255m┐		// Show top right corner
[7;40f		// move the cursor to the same X position, but one line down
[38;2;255;255;255m│@@@@@@@@@@@@@@@@@@@@		// Show center of bar, including vertical left bar
[38;2;255;255;255m│		// Show vertical right bar
[8;40f
[38;2;255;255;255m└		// Show bottom left corner
[38;2;255;255;255m────────────────────		// Show bottom of bar
[38;2;255;255;255m┘		// Show bottom right corner
[7;42f		// move the cursor to the center
[38;2;21;242;141m█████		// Change text color to RGB 21, 242, 141 (cyan) and show completed part
[38;2;255;77;77m░░░░░░░░░░░░░		// Change text color to RGB 255, 77, 77 (red) and show empty part
[6;41f		// Move the cursor back again to the top left corner + 1 char
[38;2;255;255;255m(23/70)	// Show the "(23/70)" text on the title of the bar, and show "(23/70)"
[8;50f		// Move the cursor to the bottom right of the bar
[38;2;255;255;255m32%, (0.0s)		// Show the "32%, (0.0s)" text
```

> Note that each terminal sequence goes after the `\x1b` character (ESC).

### Customization sets

Each customization set that is provided (colorsets, charsets and formatsets) are converted into strings that can be represented on the terminal. For example, this is the default colorset:

```py
DEFAULT: ColorSetEntry = {
	"full":		"#15F28D",
	"empty":	"#FF4D4D",
	"horiz":	"white",
	"vert":		"white",
	"corner":	"white",
	"text":		"white"
}
```

Which, when generating the bar, gets converted into:

```py
{
    "empty": "\x1b[48;2;255;77;77m",
    "full": "\x1b[48;2;21;242;141m",
    "vert": {
		"left": "\x1b[48;2;255;255;255m",
		"right": "\x1b[48;2;255;255;255m"
	},
    "horiz": {
		"top": "\x1b[48;2;255;255;255m",
		"bottom": "\x1b[48;2;255;255;255m"
	},
    "corner": {
        "tleft": "\x1b[48;2;255;255;255m",
        "tright": "\x1b[48;2;255;255;255m",
        "bleft": "\x1b[48;2;255;255;255m",
        "bright": "\x1b[48;2;255;255;255m"
    },
    "text": {
        "inside": "\x1b[48;2;255;255;255m",
        "right": "\x1b[48;2;255;255;255m",
        "left": "\x1b[48;2;255;255;255m",
        "title": "\x1b[48;2;255;255;255m",
        "subtitle": "\x1b[48;2;255;255;255m"
    }
}
```

Colorsets are the only ones that need to be parsed into terminal sequences. The rest are are just text that is placed arround the bar. Though, formatsets are also parsed for converting the possible bar attributes that could be displayed. Example of the DESCRIPTIVE formatset:

```py
DESCRIPTIVE: FormatSetEntry = {
	"right":	"E. Time: <etime>s.",
	"title":	"<text>",
	"subtitle":	"<prange1> of <prange2>",
	"inside":	"<percentage>%"
}
```

Which, gets converted into:

```py
{
	'inside': '32%',
	'right': 'E. Time: 0.0s.',
	'left': '',
	'title': '',	# the bar had no text specified, this is why it is empty
	'subtitle': '23 of 70'
}
```

This sets are generated by using the `.parsedValues()` method of the sets.

All the termimal sequences used are generated with the `pbar.Term` class, which contains many methods and properties that can be useful for this kind of stuff.

### Generation process

The progress bar is composed of three elements that are generated separately, but then merged into one single string. This elements are:

#### Basic shape

This is the outer part of the bar, the rectangle which will contain everything.

![image](https://user-images.githubusercontent.com/48654552/145680529-c21e79a2-96f6-4219-9356-763ef0e2d92a.png)

This is generated by `pbar.gen.shape()`:

```py
pbar.gen.shape(
	(30, 5),	# the position of the bar
	(20, 3),	# the size
	b.charset,
	b.colorset.parsedValues()
)
```

Returned string:

```c++
[11;40f
[38;2;255;255;255m┌
[38;2;255;255;255m──────────────────
[38;2;255;255;255m┐
[12;40f
[38;2;255;255;255m│
[38;2;255;255;255m│
[13;40f
[38;2;255;255;255m└
[38;2;255;255;255m──────────────────
[38;2;255;255;255m┘
```

#### Progress indicator (content)

This is basically the indicator of the progress. It can be inverted, and have a different Gfrom value (place from where the bar grows).

![image](https://user-images.githubusercontent.com/48654552/145680893-9c391d9c-7d64-40a1-95db-65e6ea553c17.png)

This is generated by `pbar.gen.BarContent`:

```py
pbar.gen.BarContent()(
	(30, 5),
	(20, 1),
	b.charset,
	b.colorset.parsedValues(),
	b.prange
)
```

Returned string:

```c++
[11;40f
[38;2;21;242;141m██████
[38;2;255;77;77m░░░░░░░░░░░░░░
```

Do note that, since there are multiple ways of generating the bar, the output can be different. For example, this is a bar with a different size and Gfrom:

![image](https://user-images.githubusercontent.com/48654552/145681143-ee7b691c-fc93-41a6-af2b-deb5c789e21d.png)

The code and returned string:

```py
pbar.gen.BarContent(pbar.Gfrom.CENTER_Y)(
	(30, 5),
	(5, 11),
	b.charset,
	b.colorset.parsedValues(),
	b.prange
)
```

```c++
[5;30f
[38;2;255;77;77m░░░░░
[5D		// move the cursor 5 columns to the left
[1B░░░░░		// move the cursor 1 line down, and draw chars
[5D		// repeat...
[1B░░░░░
[5D
[1B░░░░░
[5D
[1B░░░░░
[5D
[1B░░░░░
[5D
[1B░░░░░
[5D
[1B░░░░░
[5D
[1B░░░░░
[5D
[1B░░░░░
[5D
[1B░░░░░
[5D
[1B
[7A		// move the cursor up 7 lines (this moves it exactly to the center)
[38;2;21;242;141m█████		// start drawing center
[5D		// move the cursor 5 columns to the left
[1B█████		// move the cursor 1 line down, and draw chars
[5D		// repeat...
[1B█████
[5D
[1B
```

#### The text

Lastly, we have the text that needs to be displayed arround the bar. Most of it is just positioning it correctly, and cutting it to not get out of the bar.

![image](https://user-images.githubusercontent.com/48654552/145681416-61f64f45-7f9f-4eab-88f0-e7b305ac694f.png)

This is generated by `pbar.gen.bText()`:

```py
pbar.gen.bText(
	(30, 5),
	(20, 3),
	b.colorset.parsedValues(),
	b.formatset.parsedValues(b)
)
```

The returned string:

```c++
[7;43f
[38;2;255;255;255m23 of 70
[6;53f
[38;2;255;255;255mE. Time: 0.0s.
[6;38f
[38;2;255;255;255m32%
```

### Clearing the bar

When clearing the bar, we esentially redraw it, but instead we use empty sets. We maintain the same lenght of the text strings, the same position and size. This generates a new bar that overwrites the original perfectly, leaving the space blank.

`b._genClearedBar()` is the method that generates the cleared bar (remember that @'s are spaces):

```py
b._genClearedBar(*b._oldValues)		# _oldValues contains the old position, size, and formatset
```
This returns:

```c++
[18;63f@@@@@@@@@@@@@@
[18;49f@@@
[17;40f@@@@@@@@@@@@@@@@@@@@@@
[18;40f@@@@@@@@@@@@@@@@@@@@@@
[19;40f@@@@@@@@@@@@@@@@@@@@@@
```

Hey, that was easy!

> Note that the cleared bar will only generate if the boolean `b._isOnScreen` is `True`.

As an important note, the bar is cleared at its old position (even if it is the same) each time the bar needs to draw. This allows the bar to move to any position without leaving its trace on screen.


### Positioning and size

Both the position and size values need to be computed each time the bar draws, because the size of the terminal can change at any moment.

For example, my bar has a position set to `("center", "center")`, which will move it exactly to the center of the terminal. It's also got a size of `(20, 1)`, so, 20 characters wide, and 1 character high. (Remember that these values represent the size of the *content* of the bar, not the total shape)

When drawing the bar, these values are computed into this:

|   Value  |      User value      | Computed value |
|:--------:|:--------------------:|:--------------:|
| Position | ("center", "center") | (47, 12)       |
| Size     | (20, 1)              | (20, 1)        |

You can see how the size remains unchanged. This is because the size doesn't need to be modified at all, because the bar can fit the current terminal size.

The position is basically where the top left corner of the bar should appear.

You can see this in a more visual way with the `pbar.barHelper()` function:

![image](https://user-images.githubusercontent.com/48654552/145685305-0733aa53-f9ba-4dd6-aecc-cd8734ab29c8.png)

> Note how the position axles indicators (the orange lines) meet up at the top left corner.

We need to make sure the offset of the size of the bar is applied to the position, otherwise the bar would appear like this:

![image](https://user-images.githubusercontent.com/48654552/145685399-833ec9d3-6ab3-4762-b2d1-fa518b101955.png)

We also need to make sure the bar is *always* inside the terminal, this means that, if the position supplied exceeds the size of the terminal, we need to account with that and make sure the bar is inside.

Checking the size is important too, because, if the size of the bar is larger than the terminal, we need to limit the maximum size of the bar.

This last check didn't exist before the version 1.15. The bar would break entirely if it couldn't fit.

Lets now try with these values:

![image](https://user-images.githubusercontent.com/48654552/145685580-91e2d84a-92ea-4195-83cf-8bb66895d53c.png)

|   Value  |      User value      | Computed value |
|:--------:|:--------------------:|:--------------:|
| Position | ("center", "center") | (47, 12)       |
| Size     | (-1, -1)             | (112, 21)      |

Remember that negative size values will set the size to the space between the edge of the terminal, and the bar. `-1` will basically set it's size to the maximum possible (The size of the terminal).