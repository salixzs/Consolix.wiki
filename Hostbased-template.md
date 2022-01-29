**NOTE:** If you intend to use only colored output helpers, input helpers and spinner/progress bar, you can do that in any type of console application right from standard Visual Studio Console application template code, just add reference to Consolix and use its extensions methods,

however, if you want to use commands and argument parsing,\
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
                
                // For having logging in Output window of Visual Studio uncomment lines below
                // logging.AddDebug();
                // logging.SetMinimumLevel(LogLevel.Debug);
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

## Bonus: CSPROJ settings
New CsProj file structure allows to set a bit more in addition to tiny properties in Visual Studio template. Here are something you might find usable to add to your console application.\
Some of these may become default settings or obsolete over time.

**NOTE:** They are NOT MANDATORY to have for Consolix package use. Just here for reference (to myself :-) ).

```xml
<Project Sdk="Microsoft.NET.Sdk">

    <PropertyGroup>
        <TargetFramework>netstandard2.0</TargetFramework>
        <EnableNETAnalyzers>true</EnableNETAnalyzers> <!-- Enable .Net code analyzers -->
        <RootNamespace>Consolix</RootNamespace>
        <LangVersion>latest</LangVersion> <!-- Use latest C# language available -->
        <NeutralLanguage>en</NeutralLanguage>
        <Nullable>enable</Nullable> <!-- Nullability checks for code -->
        <ImplicitUsings>true</ImplicitUsings> <!-- reduce usings for common namespaces in files -->
        <NoWarn>1701;1702</NoWarn> <!-- List code analysis warnings, which are OK for you to have -->
    </PropertyGroup>

    <!-- Assembly properties. Visible when right-click on EXE and view properties -> details. -->
    <PropertyGroup>
        <Company>My Company</Company>
        <Product>ConsoleTool</Product>
        <Description>My coolest console application to do some work for me.</Description>
        <!-- Calculating version number x.y.z.m (x and y are harcoded below) -->
        <VersionMajor Condition="'$(VersionMajor)' == ''">1</VersionMajor>
        <VersionMinor Condition="'$(VersionMinor)' == ''">0</VersionMinor>
        <!-- Here note hardcoded project/version start date in inline code -->
        <VersionPatch Condition="'$(VersionPatch)' == ''">$([System.DateTime]::UtcNow.Subtract($([System.DateTime]::new(2022,02,21,9,0,0))).TotalDays.ToString("0"))</VersionPatch>
        <VersionRevision Condition="'$(VersionRevision)' == ''">$([System.DateTime]::UtcNow.TimeOfDay.TotalMinutes.ToString("0"))</VersionRevision>
        <CalculatedVersion>$(VersionMajor).$(VersionMinor).$(VersionPatch).$(VersionRevision)</CalculatedVersion>
        <AssemblyVersion Condition=" '$(CalculatedVersion)' == '' ">1.0.0.0</AssemblyVersion>
        <AssemblyVersion Condition=" '$(CalculatedVersion)' != '' ">$(CalculatedVersion)</AssemblyVersion>
        <Version Condition=" '$(CalculatedVersion)' == '' ">1.0.0.0</Version>
        <Version Condition=" '$(CalculatedVersion)' != '' ">$(CalculatedVersion)</Version>
    </PropertyGroup>
</Project>
```

## BONUS: Publish profile

*Also not something you must have. Here for reference.*

As end-result of your console application you might want it to have as single EXE file. In this case you must do "Publish" from Visual Studio, which will launch some simple settings create for publishing in `pubxml` file.\
These are settings that will create single EXE file and will expect .Net being installed on system where it is executed.

```xml
<?xml version="1.0" encoding="utf-8"?>
<!--
https://go.microsoft.com/fwlink/?LinkID=208121.
-->
<Project>
  <PropertyGroup>
    <Configuration>Release</Configuration>
    <Platform>Any CPU</Platform>
    <PublishDir>bin\Release\publish\</PublishDir>
    <PublishProtocol>FileSystem</PublishProtocol>
    <TargetFramework>net6.0</TargetFramework>
    <RuntimeIdentifier>win-x64</RuntimeIdentifier>
    <SelfContained>false</SelfContained>
    <PublishSingleFile>true</PublishSingleFile>
    <PublishReadyToRun>false</PublishReadyToRun>
  </PropertyGroup>
</Project>
```