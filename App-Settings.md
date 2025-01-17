## Overview

Current settings manager is configured as multiple services that share the same json context object. We rather should have a static class that can be initialized whenever we want.

## Definition

```c#
public sealed partial AppSettings {}
```

## Initialization

```c#
AppSettings.Initialize();

public bool Initialize()
{
    // Set up the watcher to the json file, get a handle of it with shareable access.
}
```

## Architecture

```c#
[GeneratedAppSettingsProperty(DefaultValue = true)] // There's DoNotNotify prop too.
public partial bool SaveLastOpenedSessions { get; set; }

// Generated code:
public partial bool SaveLastOpenedSessions
{
    get => Get(true);
    set => Set(value);
}
```