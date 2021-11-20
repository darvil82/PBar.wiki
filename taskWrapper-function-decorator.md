The `taskWrapper` decorator will automatically change the prange of the progress bar depending on the number of function calls inside the decorated function. This will also call the `PBar.step()` method after each function call processed. Example:
```py
@taskWrapper(PBar(), locals())
def myTasks():
	getReq()
	processReq()
	prntText()
	testMgr()
```
In this example, there are four function calls inside the decorated function. `taskWrapper` will set the `prange` of the progress bar as `(0, 4)`. Then, after each of the functions finished processing, a `PBar.step()` call will be done.

Function arguments:
- **barObj (required)**: PBar object to use.
- **scope (required)**: Dictionary containing the scope local variables.
- **titleComments**: If True, comments on a statement will be treated as titles for the progress bar.
- **overwriteRange**: If True, overwrites the prange of the bar.

When setting `titleComments` as `True`, we can use Python comments with the "bTitle:" prefix to tell the wrapper to take that as a the value `PBar.text` will have for each call. For example:
```py
@taskWrapper(PBar(), locals(), titleComments=True)
def myTasks():
	getReq()	#bTitle: Getting requests
	processReq()	#bTitle: Processing requests
	prntText()	#bTitle: Printing
	testMgr()	#bTitle: Testing
```
Each of those comments will be displayed on the progress bar.

> **Note:** Multi-line statements are not supported inside a function decorated by `taskWrapper`.

> **Note:** It is only possible to send keyword arguments to the decorated function.