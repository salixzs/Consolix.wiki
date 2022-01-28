Windows console by default has a limited ability to display any color you may wish. It has limitation to some main set of 16 colors, which usually is enough for console applications.

Provided color schemes are here to override these 16 colors with slight variations of default ones to visually differentiate your console application from normal console screens.

Setting color scheme should happen as the first step of you application (if used at all):

```c#
public static async Task<int> Main(string[] args)
{
    // Set Console application default color scheme (clears console)
    Consolix.SetColorScheme(ConsoleColorScheme.Campbell);
    
    // All the rest of code...
}
```

**NOTE:** Setting color scheme will clear out console to be able to apply new color scheme to entire screen.

Here are schemes for you to use:

## Raspberry

Mimics Ubuntu color scheme :-)

![Raspberry color scheme](raspberry.jpg)

## HalfDark

Slightly lighter background.

![HalfDark scheme](half-dark.jpg)

## Campbell

![Campbell theme](campbell.jpg)

## Vintage

![Vintage scheme](Vintage.jpg)