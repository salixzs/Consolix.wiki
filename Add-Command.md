Console command is actual workhorse of console application. Consolix should have at least one command, but it can handle as many as needed.

When one command is used, there is no need to specify it in console application command line. With many commands you have to specify command name right after console application:

```
C:>ConsoleApp.exe commandName
```

Command should be implemented in its own class and derive from `IConsoleOperation` interface, which demands to specify operation name and short descriptive help text, implement IsReady property (return true, if command is ready for launch) and all necessary command work in `DoWork()` method.

The simplest possible "Hello World" command class would look like this:

```c#
public class Simplest : IConsoleOperation
{
    public string OperationName => "simple";

    public string HelpText => "Hello World command.";

    public async Task<int> DoWork()
    {
        Consolix.WriteLine("Hello {0}", "Consolix", ConsoleColor.DarkYellow, ConsoleColor.Yellow);
        return Task.FromResult(0);
    }

    public bool IsReady => true;
}
```