Apply different customization sets to a bar if the condition supplied succeeds.
Text comparisons are case insensitive.

The condition string must be composed of three values separated by spaces:

1. Attribute key (Formatting keys for `pbar.FormatSet`)
2. Comparison operator (`==`, `!=`, `>`, `<`, `>=`, `<=`, `<-`)
3. Value

- Note: The "custom" operator `<-` stands for the attribute key containing the value.


### Examples:

```py
condHalf = Cond("percentage >= 50", colorset=ColorSet.DARVIL)
condError = Cond("text == 'error'", colorset=ColorSet.ERROR, formatset=FormatSet.TITLE_SUBTITLE)
mybar = PBar(conditions=(condHalf, condError))
```

Only using Cond to change the style of the bar:

https://user-images.githubusercontent.com/48654552/137568056-aafa1ba1-35c2-4ecd-84f8-99ca0093cab5.mp4

Source available [here.](https://github.com/DarviL82/PBar/blob/main/resources/examples/conds.py)