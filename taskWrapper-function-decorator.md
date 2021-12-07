The `taskWrapper` decorator will automatically change the prange of the progress bar depending on the quantity of function and method calls inside the functions. Increments to the next step on every function and method call.

The returned function will have `barObj` in its signature.

Example:

```py
import time

@taskWrapper
def myTasks(pbar):
	pbar.text = "This is a progress bar"
	time.sleep(1)
	pbar.text = "Loading important assets"
	time.sleep(1)
	pbar.text = "Doing something very useful"
	time.sleep(1)
```

In this example, there are three function calls inside the decorated function. `taskWrapper` will set the `prange` of the progress bar as `(0, 3)`. Then, after each of the functions finished processing, a `PBar.step()` call will be done.

Function arguments:
- **overwriteRange**: If True, overwrites the prange of the bar.

> **Note:** Multi-line statements are not supported inside a function decorated by `taskWrapper` at the moment.