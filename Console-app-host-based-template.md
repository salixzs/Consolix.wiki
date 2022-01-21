Consolix expects Console application to use `Microsoft.Extensions.Hosting` approach to utilize dependency injection and logging possibilities within.
When you create new Console application from standard Visual Studio Console template, first add reference to latest `Microsoft.Extensions.Hosting` NuGet package.

Then replace contents of `Program.cs` class with this code:

```c#
using Microsoft.Extensions.Hosting;

public class Program
{
    public static async Task<int> Main(string[] args)
    {
        var host = Host.CreateDefaultBuilder(args)
            .ConfigureLogging(logging =>
            {
                // This supressess Logging output to console screen or anywhere
                logging.ClearProviders();
            })
            .Build();
        try
        {
            Console.WriteLine("Host based template");
            return 0;
        }
        catch (Exception ex)
        {
            return -1;
        }
    }
}
```

This is the starting point to use everything new .Net has to offer and Consolix package as well.


