## Overview

## Usage

### Cresting a new command

```c#
[RichCommand]
internal class NavigateBackAction : IAction {}
```

## Source generator

### RichCommandAttribute

```c#
[AttributeUsage(AttributeTargets.Class, AllowMultiple = false, Inherited = false)]
public sealed class RichCommandAttribute : Attribute {}
```

```c#
// CommandManager.g.cs
namespace global::Files.App.Data
{
    internal partial class CommandManager
    {
        public IRichCommand NavigateBack { get; } = new ActionCommand(CommandCodes.NavigateBack, new NavigateBackAction());
...
    }

    internal enum CommandCodes
    {
        NavigateBack,
...
    }
}
```