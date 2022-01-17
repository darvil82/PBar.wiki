Yield all the values of the given iterable, while stepping the progress bar.

```py
for x in pbar.iter(range(100)):
	# do something
```

`pbar.iter()` will automatically create a `PBar` object, but it is possible to pass a custom one.
The progress of the bar will be modified after each value yielded. Then, when finishing, the bar will be cleared.


### Function arguments:
- **iterable (required)**: Iterable object to iterate over.
- **bar**: PBar object to use.
- **length**: Length of the object to iterate over. (Use this if you don't know the length of the iterable.)
- **clear**: Clear the progress bar after finishing the iteration.
- **set_title**: Set the title of the progress bar to the string representation of each yielded value.