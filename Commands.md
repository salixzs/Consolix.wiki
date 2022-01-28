Package contains abstractions and handlers to be able to have console application job (or multiple jobs) to be developed as separate classes with:
* dependency injection 
* automated help output generation
* wiring console `args` to command properties
  * have automated output help on `args` arguments

When only one command/job exists in application, it is considered as default and launched automatically.

```console
consoleapp.exe
```

If multiple commands/jobs exist in console application, user must specify via command line which command to execute as first argument of console application.

```console
consoleapp.exe command
```

In case there are multiple commands and user did not specified command, help is displayed to show existing commands. This screenshot is taken from Sample/Demo application available in [Repo](https://github.com/salixzs/Consolix/tree/main/Sample), displaying existing four commands in this demo console application project.

![](command-help.jpg)

When specific command is chosen, but it lacks necessary parameters (its properties set), a help for this particular command is shown to user.

![Help on command arguments](command-args-help.jpg)

Read on how to implement and add commands on its [Wiki page](Add-Command).\
Read on how to add argument passing to command properties on its own [Wiki page](Parameters).