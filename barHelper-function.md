Draw a bar helper on screen indefinitely until the user exits.
Returns the computed position and size of the bar helper. Example:
```py
barHelper(("center", -1), (20, 10))
```

![image](https://user-images.githubusercontent.com/48654552/138014678-a3b16994-eb78-4c4a-9aa6-d74c92bcda0b.png)

Function arguments:
- **position**: Position of the helper on the terminal.
- **size**: Size of the helper.

The only purpose of `barHelper` is bring a way to preview the position of the bar quickly.