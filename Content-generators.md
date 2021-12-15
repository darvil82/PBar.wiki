A content generator is basically a callable that returns a string, which will be the representation of the progress indicator that will be drawn inside the progress bar. Using different content generators for a PBar object is easy; set the `contentg` property to the function that you want.

The default content generators are available in the `pbar.ContentGens` class, which can be acceseed as normal properties.

New custom generators may be implemented. These can be used by just specifying the function on the `contentg` property of the PBar object directly:

```py
mybar = pbar.PBar(contentg=myGenerator)
```

Though, this might not be the best option in some cases. In case we wanted to have our generator inside the `pbar.ContengGens` class, we can use the `register` decorator of said class. This will add our function as another attribute, so then we can use it later.

This is an example of one of the default generators:

```py
@pbar.ContentGens.register
def left(bar: pbar.gen.BContentGenMgr) -> str:
	"""Generate the content of a bar from the left."""
	return bar.iterRows(
		bar.colorFull + bar.charFull*bar.segmentsFull[0]
		+ bar.colorEmpty + bar.charEmpty*bar.segmentsEmpty[0]
	)
```

The `pbar.gen.BContentGenMgr` provides the current properties of the progress bar that is using your generator:

- `prange`: The current prange of the progress bar.
- `position`: The position of the content of the bar.
	- `posX`: The X position of the content of the bar.
	- `posY`: The Y position of the content of the bar.
- `size`: The size of the content of the bar.
	- `width`: The width of the content of the bar.
	- `height`: The height of the content of the bar.
- `charFull`: The character used to fill the full part of the bar.
- `charEmpty`: The character used to fill the empty space of the bar.
- `colorFull`: The parsed color used to fill the full part of the bar.
- `colorEmpty`: The parsed color used to fill the empty space of the bar.
- `segmentsFull`: The number of segments used to fill the full part of the bar.
	- `segmentsFull[0]`: Horizontal segments.
	- `segmentsFull[1]`: Vertical segments.
- `segmentsEmpty`: The number of segments used to fill the empty space of the bar.
	- `segmentsEmpty[0]`: Horizontal segments.
	- `segmentsEmpty[1]`: Vertical segments.