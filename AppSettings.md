## Overview

Current settings manager is configured as multiple services that share the same json context object. We rather should have a static class that can be initialized whenever we want.

## Definition

```c#
public sealed partial AppSettings {}
```

## Usage

### Initialization

```c#
// Sets up the watcher to the json file and gets a handle of it with shareable access, etc.
AppSettings.Initialize();
```

### Get or set a setting

```c#
// If not initialized, this would throws an InvalidOperationException or a custom exception if necessary.
AppSettings.SaveLastOpenedSessions;
```

### Create a setting

```c#
// AppSettings.Layout.cs
public sealed partial AppSettings
{
    [GeneratedAppSettings(DefaultValue = false)]
    public partial bool SyncFolderPreferencesAcrossDirectories { get; set; }

    [GeneratedAppSettings(DefaultValue = FolderLayoutModes.Adaptive)]
    public partial FolderLayoutModes DefaultLayoutMode { get; set; }
}
```

## Architecture

```c#
[GeneratedAppSettingsProperty(
    DefaultValue = true,
    DoNotNotify = false,
    DependsOn = [ nameof(...), ... ])]
public partial bool SaveLastOpenedSessions { get; set; }

// Generated code:
public partial bool SaveLastOpenedSessions
{
    get => Get(true);
    set => Set(value);
}
```