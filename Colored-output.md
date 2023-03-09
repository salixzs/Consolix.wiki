Colored output of package static methods follows the same approach as with `System.Console` methods:
* `Consolix.Write()` will output text from current cursor position without line break at the end
* `Consolix.WriteLine()` will output text from current cursor position and will break line after it.

Provided methods has additional parameter of specifying the color of output:

```C#
Consolix.WriteLine("Some text", ConsoleColor.Red);
```

Ability to set also background color:
```C#
Consolix.WriteLine("Some text", ConsoleColor.Yellow, ConsoleColor.DarkRed);
```

Consolix provides an extension methods to output `String.Format` style strings with placeholders, where main string is in one color, but placeholders in another:

![string.format bi-coloring](string_format.jpg)

Also useful with Prompt:Value style, like
```c#
Consolix.WriteLine("Total: {0}", ConsoleColor.Gray, ConsoleColor.Yellow, 935.23)
```

Color gets reset to previously used after method usage.

## Position

Consolix has CursorPosition Class to store and set cursor position in console for absolute output needs.

```c#
var currentPosition = CursorPosition.Current();
Consolix.WriteLine("Moving to next line.");
currentPosition.MoveTo(); // Return back to saved position

Consolix.Write("Output in saved position", ConsoleColor.Green, currentPosition);
``` 