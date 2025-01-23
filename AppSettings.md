## Overview

Current settings manager is separated into multiple services that share the same json context object is configured in DI container.
We rather should have a static class that can be initialized whenever we want and get/set settings values from/to a centralized static manager 

## Definition

```c#
public sealed partial class AppSettings {}
```

## Usage

### Initialize

```c#
// AppLifecycleHelper.InitializeAsync()
AppSettings.InitializeAsync(new WindowsStorable("The path of the json file."));
```

```c#
public bool InitializeAsync(IFile settingsFile)
{
    // 1. Deserialize and validate the json

    // 2. Set up the file watcher for the json file

    return true;
}
```

### Uninitialize

```c#
// AppLifecycleHelper.UninitializeAsync()
AppSettings.UninitializeAsync(); // Calls DisposeAsync
```

```c#

```

### Get or set a setting

```c#
if (AppSettings.SaveLastOpenedSessions)
    AppSettings.SaveLastOpenedSessions = false;
```

### Create a setting

```c#
// AppSettings.Layout.cs
public sealed partial class AppSettings
{
    [GeneratedAppSettingsProperty(DefaultValue = false)]
    public partial bool SyncFolderPreferencesAcrossDirectories { get; set; }

    [GeneratedAppSettingsProperty(DefaultValue = FolderLayoutModes.Adaptive)]
    public partial FolderLayoutModes DefaultLayoutMode { get; set; }
}

// AppSettings.Appearance.cs
public sealed partial class AppSettings
{
    [GeneratedAppSettingsProperty(DefaultValue = Math.Min(Math.Max(Get(255d), Constants.UI.MinimumSidebarWidth), 500d))]
    public partial double SidebarWidth { get; set; }

    [GeneratedAppSettingsProperty(DefaultValue = true)]
    public partial bool IsSidebarOpen { get; set; }
}
```

### Import or export the JSON file

```c#
AppSettings.Import(new WindowsStorable(...));

AppSettings.Export(new WindowsStorable(...));
```

## Source generator

```c#
[AttributeUsage(AttributeTargets.Property, AllowMultiple = false, Inherited = false)]
public sealed class GeneratedAppSettingsPropertyAttribute : Attribute {}
```

```c#
// AppSettings.General.g.cs
public partial bool SaveLastOpenedSessions
{
    get => Get(true);
    set => Set(value);
}
```

## JSON validation

We would use this event when we try to get a setting for the first time after the cold launch and it'd possibly be before the UI is fully initialized; therefore, we have to wait until the all UI elements in MainPage then display an error dialog that tells user that the settings json file has been reset.

```c#
public event EventHandler<JsonSerializationException> JsonDeserializationFailed;
```