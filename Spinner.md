Spinner (busy indicator) is there for some long processing tasks to show user that something actually happens.\
Spinner is using separate thread to draw itself, leaving main thread to do actual tasks for which it does the spinning.

# API
Spinner is created, activated and stopped using these commands:

```c#
using var spinner = new Spinner();
spinner.Start();
// DO YOUR JOB here!
spinner.Stop();
```

And on screen default spinner is used (on current line, clearing line beforehand):\
![Simple spinner](simple_slashes.gif)

# Spinner variations

There are few variations on how spinner looks, which can be specified as parameter to its constructor. Also you can set a color in which spinner is displayed.

```c#
using var spinner = new Spinner(SpinnerType.Circles, color: ConsoleColor.Magenta);
```

will output spinner this way:\
![Magenta circle spinner](simple_Circles.gif)

There are types of spinner, where last two are of "growing" type - may take 1-4 places in line, so their drawing approach is slightly different when used with status messages and timing (read below).

```c#
public enum SpinnerType
{
    /// <summary>
    /// Uses cycling symbols of \ | / -
    /// </summary>
    Lines,

    /// <summary>
    /// Pulsating .oOo.
    /// </summary>
    Circles,

    /// <summary>
    /// Interchanging + x
    /// </summary>
    Cross,

    /// <summary>
    /// Swapping between symbols ▄ and ▀
    /// </summary>
    Cubes,

    /// <summary>
    /// Growing dots (from 1 to 4).
    /// </summary>
    GrowingDots,

    /// <summary>
    /// Growing =====> arrow.
    /// </summary>
    GrowingArrow
}
```