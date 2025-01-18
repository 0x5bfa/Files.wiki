## Overview

## Usage

### Initialization

```c#
CommandManager.Initialize(CommandExecutionContext.Browser);

CommandManager.Initialize(CommandExecutionContext.Sidebar);

CommandManager.Initialize(CommandExecutionContext.Home); // Temporary

CommandManager.Initialize(CommandExecutionContext.Tabs);
```

### Execute a command

```c#
if (CommandManager.NavigateBack.CanExecute)
    CommandManager.NavigateBack.Execute();
```

### Cresting a new command

```c#
[RichCommand]
internal class NavigateBackAction : IAction
{
    public static CommandExecutionContext ExecutableContexts = CommandExecutionContext.Browser;
}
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