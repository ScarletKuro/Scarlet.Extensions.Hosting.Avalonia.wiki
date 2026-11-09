Welcome to the **Scarlet.Extensions.Hosting.Avalonia** wiki!

An unofficial implementation of `Microsoft.Extensions.Hosting` for [Avalonia](https://avaloniaui.net/) desktop applications on Windows, Linux and macOS. This library brings the power of the .NET Generic Host to Avalonia, enabling dependency injection, configuration, logging, and hosted services in your desktop applications, **Native AOT compatible** end to end.

> Coming from WPF or DirectN? See [Migrating from Extensions.Hosting.Wpf and DirectN](14.-Migrating-from-Extensions.Hosting.Wpf-and-DirectN-🔄).

## Key Features

- **Generic Host integration** for Avalonia applications, with `Host.CreateApplicationBuilder` (`IHostApplicationBuilder`) or `Host.CreateDefaultBuilder` (`IHostBuilder`)
- **Cross-platform**: Windows, Linux and macOS, with the UI on the main thread (`host.RunAvalonia()`, required on macOS) or on a dedicated thread (`host.Run()`)
- **Native AOT**: every package is `IsAotCompatible`, and CI publishes the samples and the test suite with `PublishAot` on all three platforms
- **Your `Application` class created with constructor injection**, configured with the same `AppBuilder` calls as Avalonia's `BuildAvaloniaApp()`
- **Components** created, initialized and disposed on the UI thread, with constructor injection
- **Predictable lifecycle**: the UI starts after every hosted service has started and stops before them, and startup failures surface from `host.Run()` / `host.RunAvalonia()`
- **Work queued for the UI before it runs** runs once it does, in the caller's `ExecutionContext`; work that can never run is aborted, not left pending
- **Thread switching** between UI and background threads with `JoinableTaskFactory` and `AsyncLazy<T>` (optional extension)
- **Tray icons** with Avalonia's own `TrayIcon`, no extra package

## Table of Contents

1. [Introduction](1.-Introduction-📖)
2. [NuGet Packages](2.-NuGet-packages-📦)
3. [Getting Started](3.-Getting-started-🚀)
4. [Components](4.-Components-🧩)
5. [Application Options](5.-Application-options-⚙️)
6. [Avalonia Lifetime](6.-Avalonia-Lifetime-⏱️)
7. [Thread Models](7.-Thread-models-🧵)
8. [Threading Extension](8.-Threading-extension-🔀)
9. [Tray Icons](9.-Tray-icons-🔔)
10. [Architecture & How It Works](10.-Architecture-&-How-it-works-📐)
11. [API Reference](11.-API-Reference-📚)
12. [Samples Overview](12.-Samples-overview-🧪)
13. [FAQ & Troubleshooting](13.-FAQ-&-Troubleshooting-❓)
14. [Migrating from Extensions.Hosting.Wpf and DirectN](14.-Migrating-from-Extensions.Hosting.Wpf-and-DirectN-🔄)

## Quick Links

- [GitHub Repository](https://github.com/ScarletKuro/Scarlet.Extensions.Hosting.Avalonia)
- [NuGet Package](https://www.nuget.org/packages/Scarlet.Extensions.Hosting.Avalonia/)
- [Changelog](https://github.com/ScarletKuro/Scarlet.Extensions.Hosting.Avalonia/blob/master/CHANGELOG.md)
- [Samples](https://github.com/ScarletKuro/Scarlet.Extensions.Hosting.Avalonia/tree/master/samples)
