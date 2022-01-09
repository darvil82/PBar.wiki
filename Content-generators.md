A content generator is basically a callable that returns a string, which will be the representation of the progress indicator that will be drawn inside the progress bar. Using different content generators for a PBar object is easy; set the `contentg` property to the function that you want.

The default content generators are available in the `pbar.ContentGens` class, which can be acceseed as normal properties.

New custom generators may be implemented. These can be used by just specifying the function on the `contentg` property of the PBar object directly:

```py
mybar = pbar.PBar(contentg=my_generator)
```

Though this might not be the best option in some cases. If we wanted to have our generator inside the `pbar.ContengGens` class, we can use the `register` decorator of said class. This will add our function as another attribute, so then we can use it later.

This is an example of one of the default generators:

```py
@pbar.ContentGens.register
def left(bar: pbar.gen.BContentGenMgr) -> str:
	"""Generate the content of a bar from the left."""
	return bar.iter_rows(
		bar.color_full + bar.char_full*bar.segments_full[0]
		+ bar.color_empty + bar.char_empty*bar.segments_empty[0]
	)
```

Which can be later be accessed throught `ContentGens.Left`.

## Implementing a new generator

A generator is basically a callable object that must have one argument, which, when called, will be populated with a `pbar.gen.BContentMgr` object, which provides the current properties of the progress bar that is using your generator. It's properties are:

- `prange`: The current prange of the progress bar.
- `position`: The position of the content of the bar.
	- `pos_x`: The X position of the content of the bar.
	- `pos_y`: The Y position of the content of the bar.
- `size`: The size of the content of the bar.
	- `width`: The width of the content of the bar.
	- `height`: The height of the content of the bar.
- `char_full`: The character used to fill the full part of the bar.
- `char_empty`: The character used to fill the empty space of the bar.
- `color_full`: The **parsed** color used to fill the full part of the bar.
- `color_empty`: The **parsed** color used to fill the empty space of the bar.
- `segments_full`: The number of segments used to fill the full part of the bar.
	- `segments_full[0]`: Horizontal segments.
	- `segments_full[1]`: Vertical segments.
- `segments_empty`: The number of segments used to fill the empty space of the bar.
	- `segments_empty[0]`: Horizontal segments.
	- `segments_empty[1]`: Vertical segments.

All of these can be useful for creating a progress indicator.

> Note that the cursor will be already positioned at the top left corner of the content of the bar, so it is not needed to add `Term.pos(bar.position)` on your returned string.

`pbar.gen.BContentMgr` also comes with two simple methods for generating redundant content:

- `iter_rows()`: Iterate throught the rows of the bar height while adding the supplied string on each. Automatically positions the cursor at the beginning of each row.
- `fill()`: Fill the bar with the given string multiplied by the width of the bar.




### Drawing something

After all, everything that will be returned is just one simple string.
For example, lets take this default function:

```py
@ContentGens.register
def right(bar: pbar.gen.BContentGenMgr) -> str:
	"""Generate the content of a bar from the right."""
	return bar.iter_rows(
		bar.color_empty + bar.char_empty*bar.segments_empty[0]
		+ bar.color_full + bar.char_full*bar.segments_full[0]
	)
```

The `iter_rows()` method iterates throught the character rows of the bar, adding the string that we supplied on each. Very simple example:

```py
@pbar.ContentGens.register
def test(bar: pbar.gen.BContentGenMgr):
	return bar.iter_rows("test")

b = pbar.PBar(size=(20, 10), contentg=pbar.ContentGens.Test)

b.draw()
```

![Screenshot_20211215_202900](https://user-images.githubusercontent.com/48654552/146252718-0c83f4cc-2334-4a77-846d-83957a98c343.png)

On the `left` example, we are concatenating the empty color to the empty character * the number of empty segments of the horizontal part of the bar. `bar.segments_empty[0]` is basically `bar.width - bar.segments_full[0]`. And `bar.segments_full[0]` is `(bar.prange[0] / bar.prange[1])*bar.width`. By using these values, we can change the content based on the current range of the bar.

This is great for showing basic progress indicators, but, this could get a bit more complex if we wanted to, for example, draw a square from the center that expands to the sides. This is what the default `Center` generator does:

```py
@ContentGens.register
def center(bar: pbar.gen.BContentGenMgr) -> str:
	"""Generate the content of a bar from the center."""
	return (
		bar.color_empty + bar.fill(bar.char_empty)	# the background
		+ pbar.gen.rect(	# the full part
			(
				bar.pos_x + bar.width/2,
				bar.pos_y + bar.height/2
			),
			bar.segments_full,
			bar.char_full,
			bar.color_full,
			True
		)
	)
```

The `bar.fill()` method basically fills the bar with the given string multiplied by the width of the bar (Basically the same as doing `bar.iter_rows("c"*bar.width)`). Example:

```py
@pbar.ContentGens.register
def test(bar: pbar.gen.BContentGenMgr):
	return bar.fill("/")

b = pbar.PBar(size=(20, 10), contentg=pbar.ContentGens.Test)

b.draw()
```

![Screenshot_20211215_204231](https://user-images.githubusercontent.com/48654552/146254127-ea77f21a-cc4e-4319-ab04-7a30348c1e56.png)

Now, what is that rect thing there? `pbar.gen.rect()` is a function that generates a simple rectangle with the specified position, size, character and color. It also has the option to select if the shape should be automatically centered (by default, the position specifies where the top left corner should be).

In the `Center` example, we can see that we set the position to be exactly on the center of the bar. And the size is just `bar.segments_full`, because it is a tuple that contains both values for the x and y axles. We then specify the character that will be used to fill the rectangle, and the color. (Yes, specifying the color is basically the same as doing `bar.color_full + pbar.gen.rect()`)

Since the argument `centered` is set to `True`, the rectangle will be automatically centered to the position specified.




### Registering it

As mentioned before, `ContentGens` provides a `register()` method, which should be used as a decorator for your generator function.

When registering your function, it will be added as an attribute to the `ContentGens` class. The name of the attribute will be the same as the function's. It is entirely possible to specify a different name with the `name` parameter of the decorator though.

Example:

```py
@pbar.ContentGens.register(name="cool_generator")
def _(bar: pbar.gen.BContentGenMgr) -> str:
	"""My custom bar content generator."""
	...

mybar = pbar.PBar(contentg=bbar.ContentGens.Cool_generator)
```

> **Note:** The first letter of the attribute names will always be uppercase.

The `ContentGens` class has a `get_gens()` method that returns a tuple with all the registered generators (including the defaults).