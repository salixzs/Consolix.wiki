To be able to pass additional data to command ([described here](Add-Command)), you can add additional properties to command class. 

These properties should have special attribute describing how to find it within given arguments to console application and also its help text.

```C#
[ConsoleOption(
    "number",
    "Optional argument to specify some integer",
    "n")]
public int? NumberArg { get; set; }
```

# `ConsoleOption`

has 3 parameters:
### Full argument name
Can be used to specify argument in command line. Prepend it with two dashes and after space give its value, like (for example property above)

```console
C:>consoleapp.exe command --number 54
```

### Help text
Simply give short description of argument to show for command help to user.

### Short argument name variant
To avoid long argument name use, specify this as short variant of it. Consolix will accept either of them, so this is equal to example above:
```console
C:>consoleapp.exe command --n 54
```

# Types and assignment
CommandHandler will try its best to map given console command-line arguments to command properties.

There are some guidelines on special types used with command properties

### bool

Argument can be specified without value
```console
C:>consoleapp.exe command --shouldDo
```
when given and matched to bool property (by attribute) - it will set it to `true`. If not given - property value will be `false`.

### string
Space is treated as argument separator, so if you pass string containing whitespace, enclose it in quotes.
```console
C:>consoleapp.exe command --t "Consolix is great"
```


### DateTime / DateTime?
Use ISO date format.
```console
C:>consoleapp.exe command --start 2022-01-21
```

### enum
Specify either its name or value
```console
C:>consoleapp.exe command --dance Tango
C:>consoleapp.exe command --dance 2
```
For `[Flag]` enums you can specify values, separated with comma (no spaces!)
