Mostly shorthand methods to get specific or filtered input from user.

# Read (WaitFor...)

```C#

// Will wait until user press "Enter" key ignoring all other key presses
Consolix.ReadEnter();

// Will wait until used press "Esc" key ignoring all other key presses
Consolix.ReadEscape();

// Will wait until user press either "Y" or "N" keys (case insensitive) ignoring all other key presses
// Return TRUE for `y` and FALSE for `n`
bool isAccepted = Consolix.ReadYesNo();

// Will wait until user press some normal key
ConsoleKeyInfo pressedKey = Consolix.ReadKey();

// Will wait until user press predefined keys - here only accepts a, b, and c
ConsoleKeyInfo pressedKey = Consolix.ReadKeys('a', 'b', 'c');

// Will wait until user press predefined keys ignoring case - here only accepts a, A, b, B and c, C
ConsoleKeyInfo pressedKey = Consolix.ReadKeys(ignoreCase:true, 'a', 'b', 'c');

// Will wait until user press predefined system keys - here accepts only Esc and End
ConsoleKey pressedKey = Consolix.ReadKeys(ConsoleKey.End, ConsoleKey.Escape);
```

# Password/Secret read
Allows user to input data without directly displaying it on the screen with `ReadLineSecret()` method.

```C#
Consolix.Write("Enter password: ");
var psw = Consolix.ReadLineSecret();
Consolix.WriteLine($"Password: {psw}");
```

```console
Enter password: **********
Password: notshowing
```

# Menu
Although not very common, still its possible to have simple menu on screen with predefined items, which allows user to select some of given options. Normal up/down key select an item and Enter key makes the choice of selected item.

Method returns integer - index of selected item (zero-based).

```C#
var menuItems = new HashSet<string>
{
    "Menu item one",
    "Menu item two",
    "Menu item three",
    "Menu item four",
    "Menu item five"
};

int selectedItem = Consolix.MenuSelectSingle(menuItems);
```

![Simple menu](menu.gif)

Apart from defining menu items, you can provide menu options as additional parameter for `MenuSelectSingle()` method. Parameter is of predefined data contract, containing setup of prompts, and colors for menu if you want it to be a bit different.

```C#
var menuSettings = new SelectSingleSettings
{
    Caption = "Choose work to be done",
    SelectedBackgroundColor = ConsoleColor.DarkYellow
};
int selectedItem = Consolix.MenuSelectSingle(items, menuSettings);

```

Menu options are described in source file [HERE](https://github.com/salixzs/Consolix/blob/main/Source/SelectSingleSettings.cs).

