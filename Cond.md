# **Cond Object**
Apply different customization sets to a bar if the condition supplied succeeds.
The condition string must be composed of three values separated by spaces:

1. Attribute key (Formatting keys for `pbar.FormatSet`)
2. Comparison operator (`==`, `!=`, `>`, `<`, `>=`, `<=`)
3. Value

#### Example:
```py
condHalf = Cond("percentage >= 50", colorset=ColorSet.DARVIL)
condError = Cond("text == 'error'", colorset=ColorSet.ERROR, formatset=FormatSet.TITLE_SUBTITLE)
mybar = PBar(conditions=(condHalf, condError))
```