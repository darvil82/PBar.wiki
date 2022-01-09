Apply different customization options to a bar, or call a callback if the condition supplied succeeds. Text comparisons are case insensitive.

The callback function will be called with the PBar object that will use this Cond.

<br>

The condition string must be composed of three values separated by spaces:

1. Attribute key (Formatting keys for `pbar.FormatSet`)
2. Comparison operator (`==`, `!=`, `>`, `<`, `>=`, `<=`, `<-`)
3. Value

- Note: The "custom" operator `<-` stands for the attribute key containing the value.


### Examples

```py
def my_callback(bar):
	bar.text = "Done!"

condHalf = Cond("percentage >= 50", ColorSet.DARVIL)
condError = Cond("text == 'error'", ColorSet.ERROR, formatset=FormatSet.TITLE_SUBTITLE)
condWaiting = Cond("etime >= 10", callback=my_callback)
mybar = PBar(conditions=(condHalf, condError, condWaiting))
```

Only using Cond to change the style of the bar:

https://user-images.githubusercontent.com/48654552/137568056-aafa1ba1-35c2-4ecd-84f8-99ca0093cab5.mp4

Source available [here.](https://github.com/DarviL82/PBar/blob/main/resources/examples/conds.py)