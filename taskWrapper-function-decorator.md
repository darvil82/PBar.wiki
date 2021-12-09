### EXPERIMENTAL*

The `taskWrapper` decorator will automatically change the prange of the progress bar depending on the quantity of function and method calls inside the function. Increments to the next step of the prange of the bar on every function and method call.

The returned function will have `barObj` in its signature.

Example:


```py
import time

@taskWrapper
def myTasks(myBar: PBar):
	myBar.text = "This is a progress bar"
	time.sleep(1)
	myBar.text = "Loading important assets"
	time.sleep(1)
	myBar.text = "Doing something very useful"
	time.sleep(1)
```

In this example, there are three function calls inside the decorated function. `taskWrapper` will set the `prange` of the progress bar as `(0, 3)`. Then, after each of the functions finished processing, a `PBar.step()` call will be done.

Function arguments:
- **overwriteRange**: If False, the decorator will not overwrite the prange of the bar, instead, it will just step over the range.

> **\*:** This function modifies the bytecode of the decorated function. Complex expressions may cause unexpected behaviour and errors.