When you use host-based console application approach, it has possibility to use external configuration file to load some settings you might need or even command default parameters so you do not have to pass them via command-line arguments.

`Microsoft.Extensions.Configuration` NuGet provides use of `JSON` configuration files for your application.

First we have to add configuration file to your application. Add to project JSON file and name it `settings.json` (you can name file as you wish).\
Do not forget to mark file in solution to copy it to build output (Properties -> Copy to Output Directory -> Copy if Newer).

```json
// Just an example of JSON settings to match its loading in code below
{
    "section": {
        "setting": "some value"
    }
}
```

Then add its loading as configuration file in `Main` method of `Program.cs` before creating Host.

```C#
if (!File.Exists("settings.json"))
{
    Log.Fatal("There is no settings.json file in application folder");
    return -1;
}

var configuration = new ConfigurationBuilder()
    .SetBasePath(Directory.GetCurrentDirectory())
    .AddJsonFile("settings.json", false, true)
    .Build();
Log.Information("Configuration loaded.");
```

Now you can use configuration in DI container setup, too:

```C#
var host = Host.CreateDefaultBuilder(args)
    .UseConsoleLifetime()
    .ConfigureServices((context, collection) => SetupContainer(context, collection, configuration))
    .Build();
    
private static void SetupContainer(
        HostBuilderContext context,
        IServiceCollection services,
        IConfigurationRoot configuration)
{
    services.AddTransient<IConsoleOperation, MyCommand>();
    services.AddTransient<ConsoleOperationHandler>();

    var settings = new MySettings();
    configuration.GetSection("section:setting").Bind(configObject);
    services.AddSingleton(settings); // Now 'settings' is available via DI to inject into any class
}
```

## Use configuration to pass command argument values

Another thing is possibility to pass `configuration` to CommandHandler, so it can try to load command arguments into properties from configuration (passing them via command-line will override ones in configuration)

```C#
consoleOperationHandler.PrepareOperation(args, configuration);
```

then in configuration file you should have a section matching command name and its argument names.

```json
{
    "commandName": {
        "argument1": "value",
        "argument2": 12
    }
}