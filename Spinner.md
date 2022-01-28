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

After `Stop()` method you can read `ElapsedTime` property of spinner if needed for some global elapsed time calculations.

# Spinner variations

There are few variations on how spinner looks, which can be specified as parameter to its constructor. Also you can set a color in which spinner is displayed.

```c#
using var spinner = new Spinner(SpinnerType.Circles, color: ConsoleColor.Magenta);
```

will output spinner this way:\
![Magenta circle spinner](simple_circles.gif)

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

# Status messages

You can provide end-user with some status messages on how far your process went during its job by adding them between your process steps:

```c#
using var spinner = new Spinner(SpinnerType.Cubes, color: ConsoleColor.Green);
spinner.Start("Process initialization"); // Set initial message output together with spinner.
// Code to initialize your long running process here
spinner.SetProgressMessage("Opening connections");
// e.g. Code to open connections to external systems
spinner.SetProgressMessage("Doing Work");
// Code of main Job payload
spinner.SetProgressMessage("Teardown/Cleanup");
// Code of after-job cleanup
spinner.Stop("Spinner work is finished.", ConsoleColor.Yellow);
```
![Spinner status messages](spinner_messages.gif)

When "growing" spinner type (dots, arrow) is used, spinner is drawn after message.

# Display elapsed time

You can add elapsed time output with spinner by adding parameter to spinner constructor:

```c#
using var spinner = new Spinner(SpinnerType.GrowingArrow, color: ConsoleColor.White, showTime: true);
```

![Elapsed time with spinner](spinner_time.gif)

# Embedded progress bar

In case you know how many steps your process will take, you can add a progress bar to spinner with special method specifying how many steps in your process there are:

```c#
using var spinner = new Spinner(showTime: true, color: ConsoleColor.Green);
spinner.AddProgressBar(4); // Draw also progress bar with total of 4 steps in process.
```

Then you increment progress step either with special method or together with status message:

```c#
var stepCounter = 0;
spinner.Start("Process initialization");
// Code of first step
spinner.SetProgressMessage("Opening connections", ++stepCounter);
// Some other code and after just increment step without changing message:
spinner.CurrentStep = ++stepCounter;
```

![](spinner_progress.gif)