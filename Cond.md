Apply different customization options to a bar, or call a callback if the condition supplied succeeds.

### Function arguments

- **condition (required)**: string of the form `attrib operator value`
- **colorset**: ColorSetEntry to apply to the bar
- **charset**: CharSetEntry to apply to the bar
- **formatset**: FormatSetEntry to apply to the bar
- **contentg**: BContentGen to apply to the bar
- **callback**: The callback function that will be called with the PBar object that will use this Cond.
- **times**: The maximum number of times the condition will be checked. `-1` (or any negative number) will make the condition be checked any number of times.

#### The condition format

The condition string must be composed of three values separated by spaces:

1. Attribute key (formatting keys for a [FormatSet](https://github.com/DarviL82/PBar/wiki/PBar#formatset))
2. Comparison operator (`==`, `!=`, `>`, `<`, `>=`, `<=`, `<-`)
3. Value

- Note: The "custom" operator `<-` stands for the attribute key containing the value. If the property of the bar is a number, a range object can be specified to check for with the `{start[..end][..step]}` syntax.

> Note that the range syntax is only supported with the `<-` operator and when the attribute key is a number. If this is not the case, the range will be treated as a regular string to check against.

> All string comparisons are case insensitive.

### Examples

```py
def my_callback(bar):
	bar.text = "Taking some time!"

cond_half = Cond("percentage <- {50..56}", colorset=ColorSet.DARVIL, times=1) # only check once if the percentage is between 50 and 56
cond_error = Cond("text == 'error'", colorset=ColorSet.ERROR, formatset=FormatSet.TITLE_SUBTITLE)
cond_waiting = Cond("etime >= 10", callback=my_callback)
mybar = PBar(conditions=(cond_half, cond_error, cond_waiting))
```

Only using Cond to change the style of the bar:

https://user-images.githubusercontent.com/48654552/137568056-aafa1ba1-35c2-4ecd-84f8-99ca0093cab5.mp4

Source available [here.](https://github.com/DarviL82/PBar/blob/main/resources/examples/conds.py)
